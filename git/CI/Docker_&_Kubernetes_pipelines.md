Excellent — this completes a **production-grade DevOps Git playbook**.
Below is a **clean, real-world Docker + Kubernetes CI/CD pipeline** that teams actually use.

You can **plug this directly** into your existing GitHub Actions setup.

---

# 🐳 Docker & ☸️ Kubernetes CI/CD Pipelines (Team Standard)

---

## 🎯 Objectives

* Build Docker images automatically
* Push images to a registry
* Deploy to Kubernetes safely
* Support rollback & zero-downtime deploys

---

# 🐳 PART 1: Docker Pipeline

## 📁 Project Structure

```
.
├─ Dockerfile
├─ .dockerignore
├─ k8s/
│   ├─ deployment.yaml
│   ├─ service.yaml
│   └─ ingress.yaml
└─ .github/workflows/
   ├─ ci.yml
   ├─ docker.yml
   └─ deploy.yml
```

---

## 🧱 Dockerfile (Production Ready)

```dockerfile
FROM node:20-alpine AS build

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=build /app .
EXPOSE 3000
CMD ["npm", "start"]
```

---

## 🚀 Docker Build & Push Workflow

📁 `.github/workflows/docker.yml`

```yaml
name: Docker Build & Push

on:
  push:
    branches: [main]

jobs:
  docker:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build Docker image
        run: |
          docker build -t myorg/myapp:${{ github.sha }} .
          docker tag myorg/myapp:${{ github.sha }} myorg/myapp:latest

      - name: Push Docker image
        run: |
          docker push myorg/myapp:${{ github.sha }}
          docker push myorg/myapp:latest
```

---

## 🔐 Required Secrets

GitHub → Settings → Secrets → Actions

* `DOCKER_USERNAME`
* `DOCKER_PASSWORD`

---

# ☸️ PART 2: Kubernetes Deployment

## 📦 Kubernetes Deployment Manifest

📁 `k8s/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp
          image: myorg/myapp:latest
          ports:
            - containerPort: 3000
```

---

## 🌐 Service

📁 `k8s/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  type: ClusterIP
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 3000
```

---

## 🚀 PART 3: Kubernetes Deploy Workflow

📁 `.github/workflows/deploy.yml`

```yaml
name: Deploy to Kubernetes

on:
  push:
    tags:
      - "v*.*.*"

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up kubectl
        uses: azure/setup-kubectl@v4
        with:
          version: v1.29.0

      - name: Configure kubeconfig
        run: |
          mkdir -p ~/.kube
          echo "${{ secrets.KUBE_CONFIG }}" > ~/.kube/config

      - name: Deploy to cluster
        run: |
          kubectl apply -f k8s/
          kubectl rollout status deployment/myapp
```

---

## 🔐 Kubernetes Secrets

Add your **base64 kubeconfig** as:

* `KUBE_CONFIG`

```bash
cat ~/.kube/config | base64
```

---

# 🔄 Rollback Strategy (CRITICAL)

## 🔙 Rollback to Previous Version

```bash
kubectl rollout undo deployment/myapp
```

## 🎯 Pin Image Version (Safer)

Instead of `latest`:

```yaml
image: myorg/myapp:v1.2.0
```

---

# 🧠 Best Practices (Team Rules)

✔ Use **immutable image tags**
✔ Deploy only on **tags**
✔ Never deploy from feature branches
✔ Always use rolling updates
✔ Monitor rollout status

---

# 🔥 Full CI/CD Flow (Final)

```text
PR → CI (tests, lint)
↓
Merge to main
↓
Docker build & push
↓
Tag release (v1.2.0)
↓
Kubernetes deploy
↓
Rolling update
```

---

# 🛡️ Failure Protocol

If deployment fails:

```bash
kubectl rollout undo deployment/myapp
```

CI remains green, prod restored.

---

# 🏁 Final Principle

> **If Docker builds it and Kubernetes runs it, humans should not touch it.**

---

## 🚀 Want Next?

I can:

* Add **Helm charts**
* Add **staging vs production clusters**
* Add **blue-green / canary deployments**
* Create a **DevOps incident runbook**

Tell me what level you want next 🔥
