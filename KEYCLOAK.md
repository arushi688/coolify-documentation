# Keycloak Setup & Integration Guide

> **Keycloak** is an open-source Identity and Access Management (IAM) solution providing authentication, authorization, SSO, and user management.
>
> **Admin Console (Local):** http://localhost:8080/admin

---

## 📋 Quick Summary

**Docker Setup → Create Realm → Configure Client → Add Users → Frontend Integration → Gateway API Calls**

---

## Table of Contents

1. [What is Keycloak?](#1-what-is-keycloak)
2. [Docker Setup](#2-docker-setup)
3. [Initial Configuration](#3-initial-configuration)
4. [Client Configuration](#4-client-configuration)
5. [Frontend Integration](#5-frontend-integration)
6. [Backend Integration via Gateway](#6-backend-integration-via-gateway)
7. [Token Management](#7-token-management)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. What is Keycloak?

Open-source IAM server that handles authentication, JWT tokens, user management, and SSO. It eliminates the need to build auth from scratch using standard protocols (OpenID Connect, OAuth 2.0).

**Authentication Flow:**
```
User → Frontend → Keycloak (Login) → Token → Backend (via Gateway)
```

**Key Features:** SSO, social login, LDAP integration, MFA, role-based access control, token refresh

---

## 2. Docker Setup

### Prerequisites
- Docker Desktop running
- Ports available: `8080`, `5432`

### docker-compose.yml

```yaml
version: "3.8"

services:
  postgres:
    image: postgres:15
    container_name: keycloak_postgres
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: keycloak_password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U keycloak"]
      interval: 10s
      timeout: 5s
      retries: 5

  keycloak:
    image: quay.io/keycloak/keycloak:24.0.1
    container_name: keycloak
    environment:
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: keycloak_password
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
      KC_HOSTNAME_STRICT: "false"
      KC_HTTP_ENABLED: "true"
    command: start-dev
    ports:
      - "8080:8080"
    depends_on:
      postgres:
        condition: service_healthy

volumes:
  postgres_data:
```

### Commands

```bash
docker compose up -d              # Start
docker compose ps                 # Verify
docker compose logs -f keycloak   # View logs
docker compose down               # Stop
docker compose down -v            # Stop and remove data
```

**Access:** http://localhost:8080/admin (admin / admin)

> ⚠️ Change default password in production

---

## 3. Initial Configuration

### Core Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| **Realm** | Isolated namespace for apps (never use `master`) | `my-app`, `production` |
| **Client** | Your application using Keycloak | `frontend-app`, `backend-service` |
| **User** | Account that can authenticate | john.doe |
| **Role** | Permission label | `admin`, `viewer`, `user` |
| **Token** | JWT for authorization (access, refresh, ID) | Bearer token in API calls |

### Client Types

| Type | Secret? | Use Case |
|------|---------|----------|
| **Public** | No (PKCE required) | Frontend apps (React, Vue) |
| **Confidential** | Yes | Backend services |
| **Bearer-only** | N/A | REST APIs (validate only) |

### Setup Steps

#### 1. Create Realm
1. Click realm dropdown (top-left) → **Create Realm**
2. Name: `my-app` → **Create**

#### 2. Configure Token Lifespan
**Realm Settings** → **Tokens** tab:
- Access Token Lifespan: `5 minutes`
- SSO Session Idle: `30 minutes`
- SSO Session Max: `10 hours`

#### 3. Create User
1. **Users** → **Create new user**
2. Fill username, email (optional)
3. **Create** → **Credentials** tab
4. **Set password** → Toggle **Temporary** OFF → **Save**

#### 4. Create Roles (Optional)
1. **Realm roles** → **Create role**
2. Name: `admin`, `user`, etc.
3. Assign to users: **Users** → Select user → **Role mapping** → **Assign role**

---

## 4. Client Configuration

### Frontend Client (Public)

1. **Clients** → **Create client**
2. **Client ID:** `frontend-app`, **Type:** OpenID Connect → **Next**

**Capability Config:**
- Client authentication: **OFF** (public, no secret)
- Standard flow: **ON** (Authorization Code + PKCE)
- Direct access grants: **OFF** (enable for testing only)
- **Next**

**Login Settings:**
| Field | Value |
|-------|-------|
| Root URL | `http://localhost:3000` |
| Valid redirect URIs | `http://localhost:3000/*` |
| Valid post logout redirect URIs | `http://localhost:3000` |
| Web origins | `http://localhost:3000` |

**Save**

### Backend Client (Confidential)

For backend-to-backend auth:
1. **Clients** → **Create client**
2. **Client ID:** `backend-service`
3. **Client authentication:** ON
4. **Service accounts roles:** ON
5. After creation: **Credentials** tab → Copy **Client secret**

---

## 5. Frontend Integration

### Installation

```bash
npm install keycloak-js
```

### Setup

**src/keycloak.js:**
```javascript
import Keycloak from 'keycloak-js';

const keycloak = new Keycloak({
  url: 'http://localhost:8080',
  realm: 'my-app',
  clientId: 'frontend-app',
});

export default keycloak;
```

**Initialize (main.js):**
```javascript
import keycloak from './keycloak';

keycloak
  .init({
    onLoad: 'login-required',  // Redirect if not authenticated
    pkceMethod: 'S256',        // Required for security (PKCE)
  })
  .then((authenticated) => {
    if (authenticated) {
      console.log('Token:', keycloak.token);
      console.log('User:', keycloak.tokenParsed);
      startApp();
    }
  })
  .catch((error) => console.error('Init failed:', error));
```

### Key Methods

```javascript
// Authentication
keycloak.authenticated               // true/false
keycloak.login()                     // Redirect to login
keycloak.logout({ redirectUri })     // Logout
keycloak.register()                  // Register new user

// Tokens
keycloak.token                       // Access token
keycloak.refreshToken                // Refresh token
keycloak.idToken                     // ID token
keycloak.tokenParsed                 // Decoded payload
keycloak.updateToken(30)             // Refresh if expires in <30s
keycloak.isTokenExpired(30)          // Check expiration

// Roles
keycloak.hasRealmRole('admin')       // Check realm role
keycloak.realmAccess.roles           // Array of realm roles
```

### Auto Token Refresh

```javascript
setInterval(() => {
  keycloak.updateToken(60).catch(() => keycloak.logout());
}, 60000);
```

### React Example

```javascript
import React, { useEffect, useState } from 'react';
import keycloak from './keycloak';

function App() {
  const [auth, setAuth] = useState(false);

  useEffect(() => {
    keycloak.init({ onLoad: 'login-required', pkceMethod: 'S256' })
      .then(setAuth);
    
    // Auto refresh
    setInterval(() => {
      keycloak.updateToken(60).catch(() => keycloak.logout());
    }, 60000);
  }, []);

  if (!auth) return <div>Loading...</div>;

  return (
    <div>
      <h1>Welcome, {keycloak.tokenParsed.preferred_username}!</h1>
      <button onClick={() => keycloak.logout()}>Logout</button>
    </div>
  );
}
```

### PKCE Security

**PKCE (Proof Key for Code Exchange)** prevents authorization code interception:

1. App generates random `code_verifier`
2. Creates `code_challenge = SHA256(code_verifier)`
3. Sends challenge (not verifier) to Keycloak
4. Receives authorization code after login
5. Exchanges code + original verifier for tokens
6. Keycloak validates: `SHA256(verifier) == challenge`

> ✅ Always use `pkceMethod: 'S256'` for public clients

---

## 6. Backend Integration via Gateway

### URL Pattern

```
{gateway_url}/{service_name}/{endpoint}
```

Example: `http://gateway.local/turmeric_be/api/v1/products`

### Simple Fetch

```javascript
async function callAPI(endpoint) {
  await keycloak.updateToken(30);
  
  const res = await fetch(`http://gateway.local/turmeric_be${endpoint}`, {
    headers: {
      'Authorization': `Bearer ${keycloak.token}`,
      'Content-Type': 'application/json',
    },
  });
  
  if (res.status === 401) keycloak.logout();
  return res.json();
}
```

### Axios Client (Recommended)

**apiClient.js:**
```javascript
import axios from 'axios';
import keycloak from './keycloak';

const apiClient = axios.create({
  baseURL: 'http://gateway.local/turmeric_be',
});

// Attach token
apiClient.interceptors.request.use(async (config) => {
  await keycloak.updateToken(30);
  config.headers.Authorization = `Bearer ${keycloak.token}`;
  return config;
});

// Handle 401
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) keycloak.logout();
    return Promise.reject(error);
  }
);

export default apiClient;
```

**Usage:**
```javascript
import apiClient from './apiClient';

const { data } = await apiClient.get('/api/v1/products');
await apiClient.post('/api/v1/products', { name: 'Item', price: 29.99 });
```

### Gateway Validation

```
1. Frontend sends: Authorization: Bearer <token>
2. Gateway validates token (signature, expiration, issuer)
3. If valid → forwards to backend
4. If invalid → returns 401
```

---

## 7. Token Management

### Token Types

| Token | Purpose | Lifespan | Storage |
|-------|---------|----------|---------|
| **Access Token** | API authorization | 5-15 min | Memory |
| **Refresh Token** | Get new access tokens | Hours/days | Memory |
| **ID Token** | User identity | Same as access | Memory |

### Get Tokens

**From Keycloak Object:**
```javascript
const access = keycloak.token;
const refresh = keycloak.refreshToken;
const id = keycloak.idToken;
const user = keycloak.tokenParsed;
```

**Token Payload Example:**
```json
{
  "sub": "user-id",
  "email": "john@example.com",
  "preferred_username": "john.doe",
  "realm_access": { "roles": ["admin", "user"] },
  "exp": 1714298400,
  "iss": "http://localhost:8080/realms/my-app"
}
```

### Via curl (Testing Only)

Enable **Direct access grants** in client first:

```bash
curl -X POST http://localhost:8080/realms/my-app/protocol/openid-connect/token \
  -d "client_id=frontend-app" \
  -d "username=john.doe" \
  -d "password=password" \
  -d "grant_type=password"
```

### Token Refresh

```javascript
// Refresh if expiring soon
keycloak.updateToken(30)
  .then((refreshed) => {
    if (refreshed) console.log('New token:', keycloak.token);
  })
  .catch(() => keycloak.logout());

// Check expiration
if (keycloak.isTokenExpired(30)) {
  await keycloak.updateToken(30);
}
```

### Configure Lifespan

**Realm Settings** → **Tokens**:
- Access Token Lifespan: `5 min` (short for security)
- SSO Session Idle: `30 min`
- SSO Session Max: `10 hours`

---

## 8. Troubleshooting

### Quick Fixes

| Issue | Solution |
|-------|----------|
| **Keycloak won't start** | `docker compose logs keycloak`<br>Check port 8080 not in use |
| **Port conflict** | Change to `8081:8080` in docker-compose.yml |
| **CORS error** | Add `http://localhost:3000` to **Web origins** |
| **redirect_uri mismatch** | Add exact URI to **Valid redirect URIs** |
| **Token expires fast** | Increase lifespan in **Realm Settings** → **Tokens** |
| **401 from gateway** | Call `updateToken(30)` before requests<br>Verify token `iss` claim |
| **User can't login** | Check password set, **Temporary** OFF |
| **Roles missing** | Assign roles in **Role mapping** tab |

### Common Mistakes

| Mistake | Fix |
|---------|-----|
| Using `master` realm | Create dedicated realm |
| Client auth ON for frontend | Set to OFF |
| No PKCE | Add `pkceMethod: 'S256'` |
| Wildcard `*` in redirect URIs | Use specific domains |
| Long token lifespan | Keep short (5-15 min) |

### Debug Commands

```bash
# View logs
docker compose logs -f keycloak

# Check services
docker compose ps

# Restart
docker compose restart keycloak

# Full reset
docker compose down -v && docker compose up -d
```

### Decode Tokens

Use https://jwt.io or:

```javascript
function parseJwt(token) {
  return JSON.parse(atob(token.split('.')[1]));
}
```

---

## Quick Reference

| Item | Value |
|------|-------|
| **Admin Console** | http://localhost:8080/admin |
| **Default Credentials** | admin / admin |
| **Token Endpoint** | http://localhost:8080/realms/{realm}/protocol/openid-connect/token |
| **Discovery** | http://localhost:8080/realms/{realm}/.well-known/openid-configuration |
| **Gateway Pattern** | `{gateway_url}/{service}/{endpoint}` |

---

