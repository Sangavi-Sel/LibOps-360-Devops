<div align="center">

# LibOps-360

### End-to-End DevOps CI/CD on AWS

**Python Flask · Docker · Kubernetes · Jenkins · AWS RDS**

![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20RDS-FF9900?style=flat-square&logo=amazonwebservices)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-2%20Replicas-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-Build%20%232%20Passed-208A45?style=flat-square&logo=jenkins)

[Repository](https://github.com/Sangavi-Sel/LibOps-360-Devops) · [Docker Hub](https://hub.docker.com/r/sangavi17/libraryimage) · [Demo](http://cloudevops.in)

</div>

---

## Project Overview

A Python Flask Library Management System hosted on AWS EC2 with private RDS MySQL. Jenkins automatically builds, pushes and deploys Docker images to Kubernetes whenever code is pushed to GitHub.

## Architecture

```mermaid
flowchart TD
    G[GitHub] -->|Webhook| J[Jenkins]
    J -->|Build and push| H[Docker Hub]
    J -->|Deploy| K[Kubernetes Deployment]
    H -->|Pull image| K
    U[Browser] -. DNS lookup .-> R[Route 53]
    U --> N[Nginx Reverse Proxy]
    N -->|NodePort 32348| I[Ingress Controller]
    I --> S[ClusterIP Service]
    S --> P[Flask Pods - 2 replicas]
    K --> P
    C[ConfigMap and Secret] --> P
    P --> D[(AWS RDS MySQL)]
    classDef ci fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef app fill:#dcfce7,stroke:#16a34a,color:#14532d
    class G,J,H,K ci
    class N,I,S,P app
```

## Tech Stack

| Layer | Tools |
|---|---|
| Cloud | AWS EC2, RDS, VPC, Route 53 |
| Application | Python Flask, Gunicorn, MySQL |
| DevOps | GitHub, Jenkins, Docker, Docker Hub |
| Orchestration | Kubernetes, Nginx Ingress |
| Networking | Nginx Reverse Proxy, Security Groups |

## CI/CD Workflow

1. GitHub push triggers Jenkins via webhook.
2. Jenkins authenticates, builds and pushes a versioned Docker image.
3. Kubernetes deploys the new image and verifies rollout.
4. Nginx routes domain traffic to the application pods.

## Project Structure

```text
LibOps-360-Devops/
│
├── app.py                 # Flask application
├── database.py            # MySQL connection
├── requirements.txt       # Python dependencies
├── test_connection.py     # Database connectivity test
│
├── templates/             # HTML templates
├── static/                # Frontend assets
├── sql/                   # Database schema and queries
│
├── Dockerfile             # Container image definition
├── .dockerignore          # Docker build exclusions
├── .gitignore             # Git tracking exclusions
├── Jenkinsfile            # Automated CI/CD pipeline
│
├── k8s/                   # Kubernetes manifests
│   ├── configmap.yaml     # Non-sensitive configuration
│   ├── deployment.yaml    # Flask workload and replicas
│   ├── service.yaml       # Internal ClusterIP service
│   └── ingress.yaml       # Host-based HTTP routing
│
└── README.md              # Project documentation
```

## Deployment Results

- Jenkins Build #2: **SUCCESS** (automatically triggered).
- Docker image: `sangavi17/libraryimage:v2`.
- Kubernetes: **2/2 replicas ready**, zero restarts at verification.
- Ingress: HTTP 200 OK; website opened successfully.

## Security & Next Steps

Credentials are kept out of Git using Jenkins Credentials and Kubernetes Secrets. Credential rotation, HTTPS, authentication, HPA and monitoring remain hardening or enhancement tasks. The demo is HTTP-only; use dummy data. Availability depends on the AWS instances running.

## Attribution

Application adapted from [CHABAB23/Library-Management-System](https://github.com/CHABAB23/Library-Management-System). This project focuses on cloud deployment and CI/CD automation.
