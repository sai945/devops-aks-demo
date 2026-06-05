# Azure AKS DevOps Project - Step by Step Journey

## Project Objective

Build a complete DevOps CI/CD pipeline using:

* Python Flask
* Docker
* GitHub
* GitHub Actions
* Azure Container Registry (ACR)
* Azure Kubernetes Service (AKS)
* Kubernetes

---

# Phase 1: Project Planning

## Architecture

GitHub
↓
GitHub Actions
↓
Docker Image
↓
Azure Container Registry (ACR)
↓
Azure Kubernetes Service (AKS)
↓
Kubernetes Deployment
↓
Public Application

---

# Phase 2: Create Project Structure

Created project folder:

```bash
mkdir devops-aks-demo
cd devops-aks-demo

mkdir pythonapp
mkdir k8s
mkdir terraform
mkdir -p .github/workflows
```

Project structure:

```text
devops-aks-demo/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── pythonapp/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
│
├── terraform/
│
├── AZURE_AKS_PROJECT_DOCUMENTATION.md
│
└── README.md
```

Result:

Project structure created successfully.

---

# Phase 3: Build Python Flask Application

Created:

```text
pythonapp/app.py
```

Purpose:

* Build a simple web application.
* Verify deployment on Kubernetes.

Application response:

```text
DevOps Portfolio Project Running Successfully
```

Created:

```text
pythonapp/requirements.txt
```

Dependencies:

```text
Flask
Gunicorn
```

Result:

Application source code created successfully.

---

# Phase 4: Dockerize the Application

Created:

```text
pythonapp/Dockerfile
```

Objectives:

* Package application with dependencies.
* Run application consistently across environments.

Build image:

```bash
docker build -t flask-app ./pythonapp
```

Verify image:

```bash
docker images
```

Run locally:

```bash
docker run -p 5000:5000 flask-app
```

Test:

```text
http://localhost:5000
```

Expected Result:

```text
DevOps Portfolio Project Running Successfully
```

Result:

Application successfully running in Docker container.

---

# Phase 5: Create GitHub Repository

Initialize repository:

```bash
git init
```

Add files:

```bash
git add .
```

Commit:

```bash
git commit -m "Initial project setup"
```

Connect remote:

```bash
git remote add origin <repository-url>
```

Push code:

```bash
git push -u origin main
```

Result:

Code successfully pushed to GitHub repository.

---

# Phase 6: GitHub Actions CI Pipeline

Created:

```text
.github/workflows/deploy.yml
```

Workflow Steps:

1. Trigger on push to main branch
2. Checkout repository
3. Verify workflow execution
4. Build Docker image
5. Display Docker images

Purpose:

Automate application build process.

Verification:

GitHub Repository → Actions

Expected Result:

```text
Workflow completed successfully
```

Result:

CI pipeline working successfully.

---

# Phase 7: Create Azure Resources

Login:

```bash
az login
```

Verify:

```bash
az account show
```

Create Resource Group:

```bash
az group create \
--name rg-devops-demo \
--location uksouth
```

Purpose:

Store all Azure resources under one logical group.

Result:

Resource Group created successfully.

---

# Phase 8: Create Azure Container Registry (ACR)

Create registry:

```bash
az acr create \
--resource-group rg-devops-demo \
--name <acr-name> \
--sku Basic
```

Login:

```bash
az acr login --name <acr-name>
```

Verify:

```bash
az acr list --output table
```

Purpose:

Store Docker images securely.

Result:

Azure Container Registry created successfully.

---

# Phase 9: Push Docker Image to ACR

Tag image:

```bash
docker tag flask-app <acr-name>.azurecr.io/flask-app:v1
```

Push image:

```bash
docker push <acr-name>.azurecr.io/flask-app:v1
```

Verification:

```bash
az acr repository list \
--name <acr-name>
```

Expected Result:

```text
flask-app
```

Result:

Docker image available in Azure Container Registry.

---

# Phase 10: Create AKS Cluster

Create cluster:

```bash
az aks create \
--resource-group rg-devops-demo \
--name aks-devops-demo \
--node-count 1 \
--enable-managed-identity \
--generate-ssh-keys
```

Connect:

```bash
az aks get-credentials \
--resource-group rg-devops-demo \
--name aks-devops-demo
```

Verify:

```bash
kubectl get nodes
```

Expected Result:

```text
STATUS = Ready
```

Result:

AKS cluster running successfully.

---

# Phase 11: Connect ACR and AKS

Attach ACR:

```bash
az aks update \
--name aks-devops-demo \
--resource-group rg-devops-demo \
--attach-acr <acr-name>
```

Purpose:

Allow AKS to pull container images automatically.

Result:

AKS successfully connected to ACR.

---

# Phase 12: Kubernetes Deployment

Created:

```text
k8s/deployment.yaml
```

Purpose:

* Deploy application pods
* Maintain desired replicas

Deploy:

```bash
kubectl apply -f k8s/deployment.yaml
```

Verify:

```bash
kubectl get pods
```

Expected Result:

```text
Pods status = Running
```

Result:

Application pods running successfully.

---

# Phase 13: Kubernetes Service

Created:

```text
k8s/service.yaml
```

Purpose:

Expose application externally.

Deploy:

```bash
kubectl apply -f k8s/service.yaml
```

Verify:

```bash
kubectl get svc
```

Expected Result:

```text
External IP assigned
```

Result:

Azure Load Balancer created successfully.

---

# Phase 14: Application Validation

Open browser:

```text
http://<external-ip>
```

Expected Result:

```text
DevOps Portfolio Project Running Successfully
```

Result:

Application deployed successfully on AKS.

---

# Skills Demonstrated

* Git
* GitHub
* GitHub Actions
* Python Flask
* Docker
* Azure
* Azure Container Registry
* Azure Kubernetes Service
* Kubernetes
* CI/CD
* Cloud Infrastructure

---

# Future Enhancements

* Terraform Automation
* Helm Charts
* Prometheus Monitoring
* Grafana Dashboards
* Ingress Controller
* HTTPS Certificates
* Blue-Green Deployment
* GitOps with ArgoCD

---

# Final Outcome

Successfully built and deployed a containerized Python Flask application using Docker, Azure Container Registry, Azure Kubernetes Service, GitHub, and GitHub Actions while implementing DevOps and CI/CD best practices.


--------------------------------------------------------------------------------------------------------------------
Overall Project Flow
-------------------------------------------------------------------------------------------------------------------

Architecture 1: Overall Project Flow

┌─────────────┐
│ Developer   │
└──────┬──────┘
       │ git push
       ▼
┌─────────────┐
│ GitHub      │
└──────┬──────┘
       │ Trigger
       ▼
┌─────────────┐
│ GitHub      │
│ Actions     │
└──────┬──────┘
       │ Build Docker Image
       ▼
┌─────────────┐
│ Docker      │
│ Image       │
└──────┬──────┘
       │ Push
       ▼
┌─────────────┐
│ Azure       │
│ ACR         │
└──────┬──────┘
       │ Pull
       ▼
┌─────────────┐
│ AKS         │
│ Kubernetes  │
└──────┬──────┘
       │ Expose
       ▼
┌─────────────┐
│ Public URL  │
└─────────────┘


Architecture 2: Docker Journey

Python Application
       │
       ▼
┌─────────────────┐
│ app.py          │
│ requirements.txt│
│ Dockerfile      │
└────────┬────────┘
         │
         ▼
docker build
         │
         ▼
┌─────────────────┐
│ Docker Image    │
│ flask-app:v1    │
└────────┬────────┘
         │
         ▼
docker run
         │
         ▼
Application Running

Architecture 3: ACR Flow

Local Machine
      │
      ▼
Docker Image
      │
      ▼
docker tag
      │
      ▼
docker push
      │
      ▼
┌─────────────────┐
│ Azure Container │
│ Registry (ACR)  │
└─────────────────┘

Architecture 4: AKS Deployment

Azure Container Registry
          │
          ▼
┌─────────────────────┐
│ AKS Cluster         │
│                     │
│  ┌──────────────┐   │
│  │ Pod 1        │   │
│  │ Flask App    │   │
│  └──────────────┘   │
│                     │
│  ┌──────────────┐   │
│  │ Pod 2        │   │
│  │ Flask App    │   │
│  └──────────────┘   │
└──────────┬──────────┘
           │
           ▼
     Load Balancer
           │
           ▼
      Public User

      Architecture 5: Kubernetes Objects

      deployment.yaml
       │
       ▼
Deployment
       │
       ▼
ReplicaSet
       │
       ▼
Pods
       │
       ▼
Container
       │
       ▼
Flask Application
-------------------------------------------
Architecture 6: Service Flow
-------------------------------------------
User
 │
 ▼
Browser
 │
 ▼
Public IP
 │
 ▼
Service.yaml
 │
 ▼
Kubernetes Service
 │
 ▼
Pod 1
Pod 2
Pod 3
-----------------------------------------------
Architecture 7: Complete CI/CD Pipeline
--
Developer
    │
    ▼
Git Push
    │
    ▼
GitHub Repository
    │
    ▼
GitHub Actions
    │
    ├── Build Docker Image
    │
    ├── Run Tests
    │
    └── Push to ACR
    │
    ▼
Azure Container Registry
    │
    ▼
AKS Cluster
    │
    ▼
Kubernetes Deployment
    │
    ▼
Service
    │
    ▼
Application Live
