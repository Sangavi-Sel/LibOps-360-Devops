# LibOps-360 | End-to-End DevOps Automation

A Python Flask Library Management System deployed on AWS using Linux, Docker, Kubernetes and automated Jenkins CI/CD.

**[Live Interactive Demo](https://sangavi-sel.github.io/LibOps-360-Devops/)** · **[Source Code](https://github.com/Sangavi-Sel/LibOps-360-Devops)**

> The GitHub Pages demo uses sample data and browser storage, independently of the original AWS infrastructure.

## AWS Services Used

| Service | Implementation |
|---|---|
| Amazon EC2 | Ubuntu control-plane and worker nodes; Jenkins and Nginx hosting |
| Amazon RDS | Private MySQL database for persistent application data |
| Amazon Route 53 | DNS A record for the custom application domain |
| Amazon VPC | Network connectivity between EC2 and RDS |
| Security Groups | Controlled SSH, HTTP, Jenkins, Kubernetes and database access |
| Amazon EBS | EC2 instance storage |

## DevOps Tools & Implementation

| Tool | Purpose |
|---|---|
| Linux (Ubuntu) | Server administration, SSH, systemd and troubleshooting |
| Git & GitHub | Version control, source repository and webhook triggers |
| Docker & Docker Hub | Container image builds, versioned tags and image publishing |
| Jenkins | Automated checkout, build, push, deployment and verification |
| Kubernetes | Multi-node cluster, rolling deployments and self-healing |
| kubeadm, containerd, Calico | Cluster setup, container runtime and pod networking |
| Deployment, Service, Ingress | Application replicas, internal networking and HTTP routing |
| ConfigMap & Secret | Database configuration and credentials |
| Metrics Server & HPA | CPU monitoring and automatic scaling from 2 to 5 pods |
| Nginx | Reverse proxy for application access |
| Python, Flask, Gunicorn, MySQL | Application, WSGI server and database |
| GitHub Pages | Independent interactive portfolio demo |

## Architecture

```mermaid
flowchart LR
    G[GitHub] -->|Webhook| J[Jenkins]
    J -->|Build / Push| D[Docker Hub]
    D -->|Pull| K[Kubernetes on EC2]
    J -->|Deploy| K
    K --> R[RDS MySQL]
```

**Application access:** Browser → Nginx → Ingress → ClusterIP Service → Flask Pods → RDS MySQL. Route 53 resolves the custom domain to the EC2 public IP.

## Key Features

- Automated CI/CD with versioned Docker images and Kubernetes rolling deployments.
- CPU-based HPA configured at 50% utilization, tested from 2 to 5 replicas.
- Self-healing verified through automatic replacement of a deleted pod.
- Private RDS connectivity and Kubernetes ConfigMap/Secret integration.
- Custom domain routing through Route 53 and Nginx.

## Essential Commands

### Linux & Networking

```bash
sudo systemctl status jenkins nginx kubelet containerd  # Service health
sudo ss -tulnp                                        # Listening ports
sudo nginx -t                                         # Validate proxy configuration
free -h                                               # Memory usage
df -h                                                 # Disk usage
curl -I http://localhost                              # Check HTTP response
```

### Git & Docker

```bash
git status                                            # Working tree status
git log --oneline -5                                   # Recent commits
docker build -t libraryimage:local .                   # Build local image
docker images                                         # List images
docker ps -a                                          # List Docker containers
```

Jenkins handles versioned image publishing and deployment. Kubernetes uses containerd, so its pods do not appear in `docker ps`.

### Kubernetes

```bash
kubectl get nodes -o wide                              # Cluster health
kubectl get pods -o wide                               # Pod placement and status
kubectl get deployments,svc,ingress                    # Application resources
kubectl get configmap library-config                   # Application configuration
kubectl get secret library-secret                      # Verify Secret exists
kubectl rollout status deployment/library-deployment   # Rolling deployment status
kubectl logs -l app=library --tail=50                   # Application logs
kubectl get hpa                                        # Autoscaling status
kubectl describe hpa library-hpa                       # Scaling metrics and events
kubectl top nodes                                      # Node resource usage
kubectl top pods                                       # Pod resource usage
```

### Database Verification

```bash
mysql -h <RDS_ENDPOINT> -u libraryuser -p
```

```sql
SHOW DATABASES;
USE librarydb;
SHOW TABLES;
```

## Repository Structure

```text
LibOps-360-Devops/
├── app.py, database.py, requirements.txt
├── templates/, static/, sql/, tests/
├── Dockerfile
├── Jenkinsfile
├── k8s/             # Kubernetes manifests
├── docs/            # Documentation
├── screenshots/     # Project outputs
└── README.md
```

## License & Attribution

MIT License — see LICENSE. Original application: [Library Management System](https://github.com/CHABAB23/Library-Management-System). This project focuses on the DevOps automation and AWS deployment implementation.
