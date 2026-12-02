LibOps-360 | End-to-End DevOps Project
An end-to-end DevOps implementation of a Python Flask Library Management System, deployed on AWS using containerization, Kubernetes orchestration and automated CI/CD.
🌐 Interactive Demo
Explore LibOps-360
The GitHub Pages demo uses sample data and browser storage. It remains accessible when the original AWS infrastructure is stopped.

Technology Stack
Category	Technologies
AWS	EC2, RDS MySQL, Route 53, VPC, Security Groups
Operating System	Linux (Ubuntu)
Containerization	Docker, Docker Hub
Orchestration	Kubernetes, kubeadm, containerd, Calico
CI/CD	Jenkins, Git, GitHub, Webhooks
Networking	Nginx, Kubernetes Ingress, Services
Application	Python, Flask, Gunicorn, MySQL
Monitoring & Scaling	Metrics Server, Horizontal Pod Autoscaler
Architecture
```mermaid
flowchart TD
    A[GitHub] -->|Webhook| B[Jenkins on EC2]
    B -->|Build and push| C[Docker Hub]
    B -->|Deploy| D[Kubernetes Cluster]
    C -->|Pull image| D
    U[Browser] -. DNS lookup .-> R[Route 53]
    U -->|HTTP| N[Nginx on EC2]
    N --> I[Ingress Controller]
    I --> S[ClusterIP Service]
    S --> P[Flask / Gunicorn Pods]
    D --> P
    H[HPA: 2-5 replicas] --> P
    P --> DB[AWS RDS MySQL]
```
Key Implementations
- Automated Docker image builds, publishing and Kubernetes rolling deployments using Jenkins and GitHub Webhooks.
- Configured a multi-node Kubernetes cluster with Deployments, Services, Ingress, ConfigMaps and Secrets.
- Tested CPU-based HPA scaling from 2 to 5 replicas and automatic pod replacement (self-healing).
- Configured Nginx reverse proxy, Route 53 DNS and RDS MySQL connectivity.
Useful Commands
# Linux service status
sudo systemctl status jenkins nginx kubelet containerd

# Docker images
docker images

# Kubernetes cluster and application status
kubectl get nodes
kubectl get pods -o wide
kubectl get deployments,svc,ingress

# Autoscaling and resource utilization
kubectl get hpa
kubectl top pods

# Deployment verification
kubectl rollout status deployment/library-deployment
sudo nginx -t
Project Structure
- app.py, database.py, templates/, static/ — Application
- Dockerfile — Container image configuration
- Jenkinsfile — CI/CD pipeline
- k8s/ — Kubernetes manifests
- docs/, screenshots/ — Documentation and project outputs
License & Attribution
MIT License — see the repository LICENSE file. Original application: Library Management System. LibOps-360 focuses on the DevOps and cloud deployment implementation.
