# 🚀 BankApp – Kubernetes Deployment with MySQL, Ingress, HPA, and TLS (Capstone-CD-Project)

This project deploys a complete Banking Application and MySQL database on Kubernetes (EKS) using:
- MySQL (Stateful workload)
- Persistent EBS Storage (EBS CSI)
- Bank Spring Boot App
- Kubernetes Services
- Ingress (NGINX)
- Cert-Manager & Let's Encrypt TLS
- HorizontalPodAutoscaler (HPA)
- Proper folder structure (infra + app)


### 📁 Folder Structure
```cpp
kubernetes/
├── infra/
│    ├── 01-namespace.yaml
│    ├── 02-cluster-issuer.yaml
│    ├── 03-ingress.yaml
├── app/
     ├── mysql.yaml          # secret, configmap, svc & deployment
     ├── storage.yaml        # storage class & pvc
     ├── bankapp.yaml        # app svc & deployment
     └── hpa.yaml            # scale bankapp deployment
```
- infra/ → Cluster-level resources (rarely changed)
- app/ → Application resources (frequently deployed in CI/CD)


### 🔧 Prerequisites

Before deploying this project, ensure:
**1. Cluster requirements**
- Amazon EKS Cluster
- EBS CSI Driver enabled
- NGINX Ingress Controller installed
- cert-manager installed

**2. Client requirements**
- Kubectl installed
- Jenkins configured with k8s credentials
- Domain purchased (e.g. `capstonebankapp.com`)
- Domain A-record → NGINX LB IP pointing


### 🎯 Summary
This project implements a complete real-world deployment:
- MySQL with persistent EBS storage
- Spring Boot Bank App
- Kubernetes deployment + services
- Autoscaling using HPA
- Ingress routing via NGINX
- Full HTTPS using Let’s Encrypt
- CI/CD-ready folder structure
- Safe & scalable deployment
