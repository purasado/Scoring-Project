# Scoring Service — FastAPI + Docker + Kubernetes + Terraform + Jenkins CI/CD

A lightweight scoring microservice built using **FastAPI**, containerized with **Docker**, deployed on **Amazon EKS**, and delivered through a full **CI/CD pipeline using Jenkins**. Infrastructure components such as **ECR, CloudWatch, and SNS alerts** are provisioned using **Terraform**.

## 🚀 Features
- `/health` → Returns service status
- `/predict` → Returns a static score JSON response
- Fully containerized using a production-grade Dockerfile
- Automated deployment pipeline (build → test → push → deploy)
- Kubernetes manifests for Deployment, Service, ServiceAccount
- Monitoring via CloudWatch & alerting via SNS
- Secure AWS ECR integration

## 🏗 Architecture Diagram
```
Developer → GitHub Repo
        ↓ (Webhook/Polling)
      Jenkins CI/CD
  ┌───────────────────────────────┐
  │ 1. Checkout                   │
  │ 2. Run Tests (pytest)         │
  │ 3. Build Docker Image         │
  │ 4. Push to ECR                │
  │ 5. Deploy to EKS (kubectl)    │
  └───────────────────────────────┘
                ↓
       Amazon ECR Repository
                ↓
         Amazon EKS Cluster
      ┌───────────────────────┐
      │ Deployment + Service  │
      │ LoadBalancer exposes  │
      │ /health /predict      │
      └───────────────────────┘
                ↓
        User / Client Access
```

## 🔄 CI/CD Workflow (Jenkins)
1. Checkout  
2. Run Tests  
3. Docker Build  
4. ECR Login  
5. Push Image  
6. Deploy to EKS  

## 🚀 Deployment Steps
### Local Dev
```
pip install -r requirements.txt
uvicorn app:app --reload
```

### Docker
```
docker build -t scoring-service .
docker run -p 8000:8000 scoring-service
```

### Terraform
```
terraform init
terraform apply
```

### Kubernetes
```
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f serviceaccount.yaml
```

## 📈 Monitoring & Alerts
CloudWatch + SNS

## 🔐 Security
- Non‑root Docker user
- RBAC in Kubernetes
- IAM least privilege
