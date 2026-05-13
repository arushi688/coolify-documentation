# Devtron Setup Guide — Local Kubernetes (Mac & Windows)

---

## Prerequisites

| Tool | Mac | Windows |
|---|---|---|
| Docker Desktop | [docker.com](https://www.docker.com/products/docker-desktop) | [docker.com](https://www.docker.com/products/docker-desktop) |
| kubectl | `brew install kubectl` | `choco install kubernetes-cli` |
| Minikube | `brew install minikube` | `choco install minikube` |
| Helm | `brew install helm` | `choco install kubernetes-helm` |

> **Windows:** Install [Chocolatey](https://chocolatey.org/install) first, or use `winget`.

---

## Part 1 — Cluster Setup

### Step 1 — Start Minikube

```bash
minikube start --driver=docker
kubectl get nodes   # Should show minikube as Ready
```

---

## Part 2 — Install Devtron

### Step 2 — Install via Helm

```bash
helm repo add devtron https://helm.devtron.ai
helm repo update
kubectl create namespace devtroncd
helm install devtron devtron/devtron-operator --namespace devtroncd
```

### Step 3 — Wait for Pods

```bash
kubectl get pods -n devtroncd -w
```

Wait until `devtron`, `postgresql`, and `argocd-server` pods are all `Running` (5–10 min). Initial `CrashLoopBackOff` is normal — it self-heals.

### Step 4 — Access Dashboard

```bash
kubectl port-forward svc/devtron-service -n devtroncd 9090:80
```

Open: **http://localhost:9090**

**Get admin password:**

- **Mac/Linux:** `kubectl -n devtroncd get secret devtron-secret -o jsonpath='{.data.ADMIN_PASSWORD}' | base64 --decode`
- **Windows (PowerShell):**
  ```powershell
  $s = kubectl -n devtroncd get secret devtron-secret -o jsonpath='{.data.ADMIN_PASSWORD}'
  [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($s))
  ```

Login: `admin` / decoded password.

---

## Part 3 — CI/CD Pipeline Setup

### Step 5 — Prepare DockerHub

1. Create account at [hub.docker.com](https://hub.docker.com)
2. Create a repository (e.g., `devtron-demo`)
3. Generate an Access Token: Account Settings → Security → New Access Token

### Step 6 — Add OCI Registry in Devtron

**Global Configurations → OCI Registry → Add Registry**

| Field | Value |
|---|---|
| Registry Provider | Docker |
| Registry Type | Private Registry |
| Registry URL | `docker.io` |
| Username | `<your-dockerhub-username>` |
| Password / Token | `<your-dockerhub-access-token>` |
| Repository | `<your-repo-name>` |

### Step 7 — Ensure Dockerfile Exists

Your repo needs a `Dockerfile` at the root. Example:

```dockerfile
FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

### Step 8 — Create Application & Connect Repo

1. **Applications → Create App** — set App Name and Project (`default`)
2. **Configurations → Git Repository → Add** — enter your GitHub repo URL
3. **Configurations → Build Configuration** — select registry from Step 6, set container repository

### Step 9 — Create Workflow & Trigger Build

1. **Configurations → Workflow Editor → New Workflow** — select "Build and Deploy from Source Code", set branch to `main`, environment to `devtron-demo`
2. **Build & Deploy → Select Material** — pick latest commit → **Trigger Pipeline**

### Step 10 — Verify Deployment

```bash
kubectl get pods                                    # Should show your app Running
kubectl port-forward svc/<service-name> 3000:80     # Access at http://localhost:3000
```

> Once configured, every push to `main` auto-triggers the full pipeline.

---

## Part 4 — Configure Ingress for External Access

### Step 11 — Enable Ingress Controller

```bash
minikube addons enable ingress
kubectl get pods -n ingress-nginx   # Wait for controller to be Running
```

### Step 12 — Create Ingress Resource

Create `nodejs-ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nodejs-demo-ingress
  namespace: devtron-demo
spec:
  ingressClassName: nginx
  rules:
  - host: nodejs-demo.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nodejs-demo-devtron-demo-service
            port:
              number: 80
```

> Replace service name with output of: `kubectl get svc -n devtron-demo`

```bash
kubectl apply -f nodejs-ingress.yaml
```

### Step 13 — Configure DNS & Tunnel

**Add to hosts file** (use `minikube ip` to get the IP):

- **Mac/Linux:** `sudo nano /etc/hosts`
- **Windows:** Open `C:\Windows\System32\drivers\etc\hosts` as Administrator

Add:
```
127.0.0.1       nodejs-demo.local
192.168.49.2    nodejs-demo.local
```

**Start tunnel** (keep running in a separate terminal):
```bash
minikube tunnel
```

Open: **http://nodejs-demo.local**

---

## Part 5 — Devtron Jobs

### Step 14 — Create a Job

1. **Jobs → Create Job → Create from Scratch**

| Field | Value |
|---|---|
| Project | `devtron-demo` |
| Job Name | `hi-devtron` |
| Description | `Run a container that prints hello` |

2. **Configurations → Source Code** — add your GitHub repo → **Save → Next**

### Step 15 — Create Job Pipeline

**Workflow Editor → + Job Pipeline**

| Field | Value |
|---|---|
| Pipeline Name | `hello-pipeline` |
| Source Type | Branch Fixed |
| Branch Name | `main` |

### Step 16 — Configure & Run Task

1. **Tasks to be executed → Execute custom task**

| Field | Value |
|---|---|
| Task Name | `hello-task` |
| Container Image | `alpine:latest` |
| Command | `/bin/sh` |
| Args | `-c 'echo "Hello from Devtron Job"'` |

2. Click **Update Pipeline**
3. **Trigger Job** — select latest commit → **Trigger Job**

### Step 17 — Verify

**Run History** → open latest execution log.

Expected output:
```
Hello from Devtron Job
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `CrashLoopBackOff` on Devtron pods | Wait — self-heals once PostgreSQL is ready |
| Build fails — no Dockerfile | Add `Dockerfile` to repo root |
| Image push fails | Re-check DockerHub token in OCI Registry config |
| Dashboard not loading | Re-run: `kubectl port-forward svc/devtron-service -n devtroncd 9090:80` |
| Pods not starting | Increase Docker Desktop memory to ≥ 4GB |
| Ingress not working | Ensure `minikube tunnel` is running and `/etc/hosts` entry is correct |
