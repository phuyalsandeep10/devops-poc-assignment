# DevOps Proof of Concept (PoC) - ECS Fargate CI/CD Pipeline

## Overview

This project demonstrates a complete end-to-end DevOps pipeline using AWS cloud services and modern CI/CD practices.

It deploys a containerized "Hello World" web application using:

- AWS ECS Fargate (Serverless Containers)
- Amazon ECR (Container Registry)
- Application Load Balancer (ALB)
- AWS CloudFormation (Infrastructure as Code)
- GitHub Actions (CI/CD Automation)
- Docker (Containerization)

The system is fully automated — every code push triggers build, deployment, and infrastructure updates.

---

## Architecture Overview

### System Flow

```
Developer Push (GitHub)
        ↓
GitHub Actions CI/CD Pipeline
        ↓
Build Docker Image
        ↓
Push Image to Amazon ECR
        ↓
Deploy to ECS Fargate Service
        ↓
Application Load Balancer (ALB)
        ↓
End User Access (Hello World App)
```

---

## AWS Architecture Components

### 1. Networking
- VPC (10.0.0.0/16)
- Public Subnets (ALB)
- Private Subnets (ECS Tasks)
- Internet Gateway

### 2. Compute
- ECS Cluster (Fargate)
- ECS Task Definition (Nginx container)
- ECS Service (auto-scaling ready)

### 3. Load Balancing
- Application Load Balancer (ALB)
- Target Group
- Listener (HTTP:80)

### 4. Container Registry
- Amazon ECR stores Docker images

---

## Application

- Simple static web application
- Served using Nginx container
- Displays:

```
Hello World from ECS Fargate 
```

---

## CI/CD Pipeline (GitHub Actions)

Pipeline steps:

1. Checkout source code
2. Configure AWS credentials (GitHub Secrets)
3. Build Docker image
4. Push image to Amazon ECR
5. Deploy to ECS Fargate
6. Force new deployment for update

---

## Project Structure

```
.github/workflows/
    deploy.yml              → CI/CD pipeline

app/
    Dockerfile              → Container definition
    index.html              → Web application

cloudformation/
    template.yaml           → Infrastructure as Code (AWS resources)

REASONING.md                → Architecture decisions (Q3)

README.md                   → Project documentation
```

---

## Security Design

- IAM roles for ECS task execution
- No hardcoded credentials (uses GitHub Secrets)
- Security Groups:
  - ALB allows HTTP (80) from internet
  - ECS only accepts traffic from ALB
- Least privilege access model applied

---

## Cost Optimization

- AWS Fargate (serverless → pay-per-use)
- No EC2 instances required
- Minimal CPU (256) and memory (512 MB)
- Single ALB for routing
- No idle infrastructure cost

---

## Disaster Recovery (DR)

- Infrastructure defined using CloudFormation (IaC)
- Can be redeployed in any AWS region
- Container images stored in Amazon ECR
- Stateless architecture enables fast recovery
- ALB health checks replace failed tasks automatically

---

## Monitoring & Observability

- CloudWatch Logs for ECS containers
- Metrics tracked:
  - CPU utilization
  - Memory utilization
  - Task health
- ALB health checks ensure availability
- Automatic ECS task replacement

---

## Deployment Steps

### Prerequisites:
- AWS account
- GitHub repository
- GitHub Secrets configured:
  - AWS_ACCESS_KEY_ID
  - AWS_SECRET_ACCESS_KEY
  - AWS_REGION
  - ECR_REPOSITORY
  - ECS_CLUSTER
  - ECS_SERVICE

### Steps:

1. Clone repository
2. Push code to `main` branch
3. GitHub Actions automatically triggers pipeline
4. CloudFormation deploys infrastructure
5. Docker image is built and pushed to ECR
6. ECS pulls latest image and deploys service

---

## Key Features

- Infrastructure as Code (CloudFormation)
- CI/CD automation using GitHub Actions
- Docker containerization
- AWS ECS Fargate deployment
- Secure AWS architecture
- Scalable and production-style design
- Monitoring and logging enabled

---

## Outcome

This project demonstrates real-world DevOps capabilities:

- Cloud-native architecture
- Automated CI/CD pipeline
- Container orchestration using ECS Fargate
- Infrastructure automation using IaC
- Production-ready system design principles

---

## Author

DevOps PoC Project — ECS Fargate CI/CD Implementation