# Project Overview

Project demonstrates an end-to-end CI/CD pipeline that deploys an application to AWS EKS.

Flow:
GitHub → Jenkins → Build/Test → SonarQube → (Nexus optional) → Docker Hub → Deploy to EKS → Verify

# Architecture

Components:

- GitHub (source)
- Jenkins (pipeline orchestration)
- SonarQube (quality analysis)
- Nexus (artifact repository - optional)
- Docker Hub (container registry)
- AWS EKS (deployment)

Flow:
GitHub → Jenkins → Maven Build → SonarQube → Docker Build/Push → kubectl apply → LoadBalancer URL

# Prerequisites

- AWS account with permissions for EKS, EC2, IAM
- EKS management host (Ubuntu recommended)
- kubectl installed
- AWS CLI installed and configured
- eksctl installed
- Jenkins configured with required plugins/credentials

# EKS Setup 

1. Launch an EC2 Ubuntu instance as EKS Management Host
2. Install kubectl, AWS CLI, eksctl
3. Configure AWS identity (IAM role preferred)
4. Create EKS cluster using eksctl
5. Verify nodes: `kubectl get nodes`

# Jenkins Setup

Plugins (recommended):

- SonarQube Scanner for Jenkins
- Docker Pipeline (or Docker CLI available on agent)
- Credentials Binding
- Pipeline

Credentials to create in Jenkins:

- Sonar token (for SonarQube server)
- DockerHub creds (`dockerhub-creds`)
- AWS access (prefer IAM role; avoid static keys)

# Pipeline Stages

1. Checkout
2. Build (Maven)
3. SonarQube analysis + quality gate
4. Docker build & push to Docker Hub
5. Deploy to EKS (kubectl apply, rollout status, service get)

# Verification

- Jenkins pipeline success
- SonarQube shows latest analysis / quality gate
- Docker Hub shows pushed image tag
- EKS Deployment running (`kubectl get deploy/pods`)
- Service is LoadBalancer and has External hostname/IP
- Application accessible via LoadBalancer URL

# Conclusion

This project demonstrates CI/CD automation and Kubernetes deployment on AWS EKS using Jenkins,
Docker Hub, kubectl, and quality checks with SonarQube.
  
