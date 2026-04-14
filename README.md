# Coolify Self-Hosted Deployment Guide

> **Coolify** is an open-source, self-hosted Platform-as-a-Service (PaaS) that lets you deploy applications, databases, and services on your own infrastructure — without relying on cloud platforms like Heroku, Vercel, or Railway.
>
> **Team Platform URL:** https://coolify.qualix.ai/ | **Version:** v4.0.0-beta

---

## 📋 Quick Summary

**Login → Select Team → Project → Production Apps → + → GitHub → Select Repo → Configure → Add Env → Deploy**

---

## Table of Contents

1. [What is Coolify?](#1-what-is-coolify)
2. [Access and Navigation](#2-access-and-navigation)
3. [Dashboard Overview](#3-dashboard-overview)
4. [Deployment Options](#4-deployment-options)
5. [Deployment Walkthrough (GitHub Private Repository)](#5-deployment-walkthrough-github-private-repository)
6. [Updating an Existing Deployment](#6-updating-an-existing-deployment)
7. [Supported Resources](#7-supported-resources)
8. [Troubleshooting & Common Challenges](#8-troubleshooting--common-challenges)
9. [Pre-Deployment Checklist](#9-pre-deployment-checklist)

---

## 1. What is Coolify?

Coolify is a self-hosted Platform-as-a-Service (PaaS) that runs on your own VPS or server. It provides a clean web UI to:

- Deploy **Git-based** or **Docker-based** applications
- Spin up managed **databases** (PostgreSQL, MySQL, Redis, MongoDB, etc.)
- Manage multiple **projects**, **environments**, and **teams**
- Store backups in **S3-compatible storage**
- Receive **notifications** and manage **shared variables** across services
- Automatic **SSL certificate** provisioning
- **Zero-downtime deployments** with rolling updates

---

## 2. Access and Navigation

### Login
1. Open [https://coolify.qualix.ai/](https://coolify.qualix.ai/)
2. Login using credentials shared by the team

### Select Team
After login, **switch to Main Team** from the top-left dropdown

### Navigate to Project
```
Dashboard → Projects → Production Apps
```

### Create New Application
Click the **+** icon next to **Resources**

---

## 3. Dashboard Overview

When you log in, you land on the **Dashboard** — the central control panel.

```
Dashboard
├── Projects
│   ├── Production Apps     ← All applications on production
│   └── Under Dev Apps      ← All applications under development
└── Servers
    └── localhost           ← The server where Coolify itself is running
                               ⚠️ Do NOT delete this server
```

### Sidebar Navigation

| Menu Item         | Purpose                                      |
|-------------------|----------------------------------------------|
| Dashboard         | Overview of all projects and servers         |
| Projects          | Create and manage project groups             |
| Servers           | Add and manage deployment servers            |
| Sources           | Connect Git providers (GitHub, GitLab, etc.) |
| Destinations      | Configure Docker network destinations        |
| S3 Storages       | Set up S3-compatible backup storage          |
| Shared Variables  | Environment variables shared across apps     |
| Notifications     | Configure alerts (email, Slack, etc.)        |
| Keys & Tokens     | SSH keys and API tokens                      |
| Tags              | Organize resources with labels               |
| Terminal          | SSH terminal into your server via browser    |

---

## 4. Deployment Options

Coolify supports multiple deployment methods:

#### Git-Based Applications

| Method                              | Description                                                  | Use Case                    |
|-------------------------------------|--------------------------------------------------------------|-----------------------------|
| Public Repository                   | Deploy any public Git repo from GitHub, GitLab, Bitbucket   | Open source projects        |
| Private Repository (GitHub App)     | Deploy private repos via GitHub App integration             | **Most common** (recommended) |
| Private Repository (Deploy Key)     | Deploy private repos using an SSH deploy key                | Alternative auth method     |

#### Docker-Based Applications

| Method               | Description                                          | Use Case                    |
|----------------------|------------------------------------------------------|-----------------------------|
| Dockerfile           | Deploy using a Dockerfile — no Git required          | Custom Docker builds        |
| Docker Compose       | Deploy multi-container apps using a compose file     | Complex microservices       |
| Docker Image         | Pull and deploy any image from a container registry  | Pre-built images            |

#### Additional Options

| Method               | Description                                          |
|----------------------|------------------------------------------------------|
| 🚀 Prebuilt Apps     | One-click deploy popular applications (WordPress, Ghost, etc.) |

> **For most use cases, we deploy using Private Repository (GitHub App).**

---

## 5. Deployment Walkthrough (GitHub Private Repository)

This is the most common deployment method for team projects.

### Step 1: Select Source
Navigate to:
```
Git Repository → GitHub App
```

### Step 2: Select Deployment Type
Choose:
```
Standalone Docker (Coolify)
```

### Step 3: Select Repository

1. Click **+ Add GitHub App** if you haven't connected GitHub yet
2. A repository search dropdown appears listing all repos your GitHub App has access to
3. Search for your repository
4. Select the correct **private repository**
   - Access will be provided by admin
   - If repo is not visible, request access from team admin

> **Tip:** Use "Change Repositories on GitHub" to grant or revoke access to additional repos directly from the GitHub settings page

### Step 4: Configure Build

After selecting your repository, click **Load Repository**. Coolify will detect the project structure and present configuration options.

#### Auto-Detection

Coolify auto-detects your project configuration:

| Configuration         | Auto-Detection                                    |
|-----------------------|---------------------------------------------------|
| **Dockerfile**        | Automatically detected if present in root        |
| **Docker Compose**    | Auto-detected if `docker-compose.yml` exists     |
| **Build Pack**        | Nixpacks, Docker, Static, or custom based on repo        |

**No additional configuration is usually required unless the project has custom needs.**

#### Configuration Fields

| Field                  | Purpose                                    | Default      |
|------------------------|--------------------------------------------|--------------|
| Base Directory         | Root directory for build                   | `/`          |
| Build Pack             | Nixpacks, Docker, Docker Compose, Static   | Auto-detect  |
| Dockerfile Location    | Path to Dockerfile (if not in root)        | `/Dockerfile`|
| Compose File Location  | Path to docker-compose.yml                 | `/docker-compose.yml` |

### Step 5: Select Branch
- Select the branch to deploy (usually `main` or `master`)
- Can be changed later in application settings

### Step 6: Add Environment Variables

**This is the most critical step!**

1. Navigate to the **Environment** tab
2. Add all required environment variables
3. Never hardcode sensitive values

**Example:**
```env
NODE_ENV=production
DATABASE_URL=postgresql://user:pass@host:5432/db
API_KEY=your-secret-api-key
PORT=3000
REDIS_URL=redis://localhost:6379
```

> ⚠️ **Missing environment variables is the most common reason for deployment failure.**

### Step 7: Deploy
1. Click **Deploy**
2. Monitor the **build logs** in real-time
3. Wait for deployment success message

**Typical deployment time:** 2-5 minutes (depending on project size)

### Step 8: Access Application
After successful deployment, Coolify generates a URL:

```
https://<app-name>.qualix.ai
```

The URL will be displayed in the application dashboard.

---

## 6. Updating an Existing Deployment

### Method 1: Manual Deployment
1. Push changes to your repository:
   ```bash
   git push origin main
   ```
2. Go to your application in Coolify
3. Click **Deploy** button

### Method 2: Auto-Deploy (Recommended)
If auto-deploy is enabled:

1. Push changes to the configured branch
   ```bash
   git commit -m "Your changes"
   git push origin main
   ```
2. Coolify automatically:
   - Pulls the latest code
   - Rebuilds the container
   - Redeploys the application

**Enable auto-deploy:** Application Settings → Auto Deploy → Enable

---

## 7. Supported Resources

### One-Click Databases

| Database     | Description                                               | Port   |
|--------------|-----------------------------------------------------------|--------|
| PostgreSQL   | Object-relational DB, known for robustness & standards   | 5432   |
| MySQL        | Popular open-source relational DB                        | 3306   |
| MariaDB      | Community-developed MySQL fork                           | 3306   |
| Redis        | In-memory key-value store, cache and message broker      | 6379   |
| KeyDB        | High-performance Redis alternative                       | 6379   |
| Dragonfly    | Drop-in Redis replacement, 25x more throughput           | 6379   |
| MongoDB      | Cross-platform document-oriented NoSQL DB                | 27017  |
| ClickHouse   | Column-oriented DB for real-time analytics               | 8123   |

### Prebuilt Applications
- WordPress
- Ghost (Blogging platform)
- Plausible Analytics
- Umami (Analytics)
- And many more...

---

## 8. Troubleshooting & Common Challenges

### Quick Troubleshooting Guide

| Issue                        | Resolution                                                   |
|------------------------------|--------------------------------------------------------------|
| **Build failure**            | Check build logs for errors (syntax, dependencies, etc.)    |
| **Application not accessible**| Verify exposed port in Dockerfile/compose file             |
| **Missing configuration**    | Check environment variables are set correctly               |
| **Runtime crash**            | Check application logs under Logs tab                       |
| **Repository not found**     | Request GitHub App access from admin                        |
| **Wrong build pack detected**| Manually change Build Pack in settings                      |
| **Port binding issues**      | Ensure PORT env variable matches exposed port               |
| **Database connection fails**| Verify DATABASE_URL and database is running                 |

### How to Access Logs
```
Application Dashboard → Logs → Select Container → View Real-time Logs
```

### Common Challenges & Solutions

#### 1. GitHub App Repository Access
The GitHub App only sees repositories it has been explicitly granted access to. If a repo is missing from the list, you must go to GitHub → Settings → GitHub Apps and add the repository manually.

**Fix:** Use the **Change Repositories on GitHub** button in Coolify to open the correct GitHub settings page directly.

---

#### 2. Auto-Detection of Build Pack
Coolify attempts to auto-detect the build pack (e.g., `Docker Compose`, `Nixpacks`, `Static`). If your project structure is non-standard, it may detect incorrectly.

**Fix:** Manually change the **Build Pack** dropdown after loading the repository.

---

#### 3. Docker Compose File Location
If your `docker-compose.yaml` is not in the root of the repository, Coolify won't find it automatically.

**Fix:** Update the **Docker Compose Location** field to the correct relative path (e.g., `/infra/docker-compose.yaml`).

---

#### 4. Environment Variables
Secrets and environment variables are not pulled from your local `.env` files automatically.

**Fix:** After clicking Continue, add all required environment variables manually in the Coolify UI under the **Environment Variables** section before deploying.

---

#### 5. localhost Server Limitations
The `localhost` server is the machine Coolify itself runs on. Deploying resource-heavy applications here can cause performance issues.

**Fix:** Add a dedicated remote server under **Servers → + Add Server** and deploy applications there.

---

#### 6. Deployment Failures on First Run
First-time deployments often fail due to missing env vars, wrong port bindings, or missing Docker network configurations.

**Fix:** Check the **Deployment Logs** immediately after a failed deploy. Coolify provides full build and container logs in the UI.

---

## 9. Pre-Deployment Checklist

Before deploying, ensure:

- [ ] **Dockerfile** or **docker-compose.yml** file is present in repository
- [ ] Correct **branch** is selected (`main`, `develop`, etc.)
- [ ] All **environment variables** are configured and tested
- [ ] Application **port** is correctly exposed (e.g., `EXPOSE 3000` in Dockerfile)
- [ ] No **sensitive values** are hardcoded in source code
- [ ] **Dependencies** are properly listed (package.json, requirements.txt, etc.)
- [ ] **Build scripts** work locally with Docker
- [ ] **Health check endpoint** is configured (optional but recommended)
- [ ] **Database migrations** are handled (if applicable)
- [ ] **GitHub App** has access to the repository


---

