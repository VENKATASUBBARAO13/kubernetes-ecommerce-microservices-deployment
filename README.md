# kubernetes-veeraops-ecommerce-microservices-app

**Kubernetes Microservices Deployment on AWS**

![AWS EKS](https://img.shields.io/badge/AWS-EKS-FF9900?style=flat-square)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

A hands-on DevOps deployment of an e-commerce application on Amazon EKS, using Terraform for infrastructure, GitHub Actions for Docker builds and ECR publishing, Argo CD for GitOps delivery, Amazon RDS MySQL for data storage, and Prometheus, Grafana and the EFK stack for observability.

**Implementation and deployment practice:** Venkata Subbarao.

> **Before deploying:** This is a learning-lab configuration. Rotate exposed database and email credentials, supply secrets securely rather than committing them to Git, restrict network access, and update account-specific ECR image references, RDS endpoints and Terraform state settings. Review AWS costs before provisioning. The existing ingress-nginx instructions describe the original lab; use a maintained ingress solution for new deployments. Verify that every Argo CD Application references the intended repository, especially the EFK Application.

This README provides end-to-end steps for installing **eksctl**, **kubectl**, **Docker**, **Ingress-Nginx**, **MariaDB**, **ArgoCD**, and creating necessary namespaces and database tables

## 📸 Architecture & Workflow Diagrams

### AWS Architecture

```mermaid
flowchart TB
    USER["Users"] --> LB["AWS Load Balancer"]
    subgraph AWS["AWS Cloud — us-east-1"]
        ECR["Amazon ECR"]
        STATE["S3 · Terraform state"]
        subgraph VPC["VPC · 10.0.0.0/16 · Two Availability Zones"]
            subgraph PUB["Public subnets"]
                CLIENT["EC2 · EKS client"]
                NAT["NAT Gateway"]
            end
            subgraph PRIV["Private worker subnets"]
                subgraph EKS["Amazon EKS · Managed node group"]
                    IN["NGINX Ingress"]
                    FRONT["19 frontend deployments"]
                    BACK["Python backend · ClusterIP"]
                    ARGO["Argo CD"]
                    PROM["Prometheus"]
                    GRAF["Grafana"]
                    FB["Fluent Bit"]
                    ES["Elasticsearch"]
                    KIB["Kibana"]
                    IN --> FRONT
                    FRONT --> BACK
                    ARGO -. sync .-> FRONT
                    ARGO -. sync .-> BACK
                    PROM --> GRAF
                    FRONT -. logs .-> FB
                    BACK -. logs .-> FB
                    FB --> ES --> KIB
                end
                DB[("Amazon RDS MySQL")]
            end
        end
    end
    LB --> IN
    BACK --> DB
    CLIENT -. cluster administration .-> EKS
    ECR -. container images .-> FRONT
    ECR -. container images .-> BACK
    PRIV -. outbound connectivity .-> NAT
    classDef compute fill:#e8f1ff,stroke:#3974c5,color:#132d52
    classDef data fill:#f1e8ff,stroke:#8754c5,color:#3d205f
    classDef observe fill:#fff0df,stroke:#d58936,color:#613b14
    classDef delivery fill:#e5f7ed,stroke:#36936a,color:#164b35
    class FRONT,BACK,IN,CLIENT compute
    class DB,STATE,ES data
    class PROM,GRAF,FB,KIB observe
    class ARGO,ECR delivery
```

Logical architecture based on the lab configuration. RDS runs outside the Kubernetes cluster; the diagram does not imply that database access or administrative interfaces are production-secured.

### CI/CD & GitOps Workflow

```mermaid
flowchart LR
    A["GitHub Actions · Manual dispatch"] --> B["Terraform validate / plan"]
    B --> C["Terraform apply"]
    C --> D["AWS infrastructure"]
    E["GitHub Actions · App build"] --> F["Docker build"]
    F --> G["Amazon ECR · Commit SHA tags"]
    G --> H["Update deployment manifests"]
    H --> I["GitHub · main"]
    I --> J["Argo CD · Auto-sync"]
    J --> K["Amazon EKS"]
    D -. infrastructure .-> K
    classDef infra fill:#f1e8ff,stroke:#8754c5,color:#3d205f
    classDef ci fill:#e8f1ff,stroke:#3974c5,color:#132d52
    classDef cd fill:#e5f7ed,stroke:#36936a,color:#164b35
    class B,C,D infra
    class A,E,F,G,H,I ci
    class J,K cd
```

### Starter Application Screenshots

![Storefront screenshot](p1.png)

![Category screenshot](p2.png)

Starter application and baseline deployment materials: [CloudTechDevOps](https://github.com/CloudTechDevOps/kubernetes-veeraops-ecommerce-microservices-app). The diagrams above document the hands-on deployment architecture.

## Deployment Screenshots

[View project screenshots](docs/screenshots/README.md) — infrastructure provisioning, EKS, RDS, CI/CD, Argo CD, storefront, Grafana and Kibana.

## Prerequisites

- AWS Account with appropriate IAM permissions
- Linux/Unix environment or WSL2 on Windows
- Sufficient compute resources for EKS cluster

---

## Deployment Workflow

Follow these steps in order for successful deployment:

### Step 1: EKS Cluster Setup with terraform
- Create EKS with terraform files mention on eks terrafom dirictory 

### Step 2: EKS Client & Cluster Update
- Already eks clinet server is creted update your terraform keys 
- Update cluster configuration
- Verify cluster connectivity using `kubectl get nodes`

### Step 3: Configure GitHub Secrets
Store the following secrets in your GitHub repository settings:
- AWS Access Key ID
- AWS Secret Access Key
- AWS Account ID
- Git PAT (Personal Access Token)

---
## Installation Steps

### 4. Install Git

```bash
yum install git -y
```

### 5. Install Ingress-Nginx

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

### 6. Install ArgoCD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'
kubectl get svc -n argocd
```

### 7. Create Application Namespace

```bash
kubectl create namespace microservices
```

### 8. Retrieve ArgoCD Initial Admin Password

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```
### Step 9: Clone Repository on server
```bash
git clone <your-repository-url>   
```
### rds using as a data base mens run the follwing  scripts
```
on backend dirictory run test.sql

sudo dnf install mariadb105-server -y

mysql -h rds-endpoint -u admin -p < test.sql
```
### Step 10 : Deploy Backend
```bash
cd k8s-argocd/backend
kubectl apply -f .
# Check services after Argo CD synchronization
kubectl get svc -n microservices
```
### Step 11: Deploy Frontend
```bash
cd ../frontend
kubectl apply -f .
```

### Step 12: Deploy EFK Stack (Elasticsearch, Fluent Bit, Kibana)
```bash
cd ../efk-stack
kubectl apply -f .
```

### Step 13: Install Grafana & Prometheus
```bash
cd ../../grafana-prometheous
# Follow installation commands in grafana-prometheous/README.md
```
### Step 14: Access the Application
- Get the Ingress Load Balancer URL:
```bash
kubectl get ingress -n microservices
```
- Access the application using the Ingress Load Balancer URL in your browser



## Summary of Key Components

| Component | Purpose |
|-----------|---------|
| **EKS** | Managed Kubernetes service on AWS |
| **RDS** | Managed relational database (MySQL/MariaDB) |
| **ArgoCD** | Continuous Deployment tool |
| **Ingress-Nginx** | Ingress controller for routing |
| **EFK Stack** | Logging and debugging (Elasticsearch, Fluent Bit, Kibana) |
| **Grafana** | Metrics visualization |
| **Prometheus** | Metrics collection and alerting |

---
## for rds 
- sudo dnf install mariadb105-server -y
- on backend dirictory run test.sql
- mysql -h rds-endpoint -u admin -p < test.sql
