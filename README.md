# Pulse GitOps Microservices Platform

## Project Overview
The Pulse Platform is a comprehensive DevOps demonstration project that implements a full-stack, polyglot microservices architecture. It showcases modern software delivery practices, from optimized containerization and CI/CD pipelines to Kubernetes orchestration, full-stack observability, and GitOps-driven deployment.

## Architecture
The platform consists of four interconnected services designed to demonstrate inter-service communication and lifecycle management:

1.  **Frontend (React/Vite):** A dashboard that triggers user events and visualizes real-time analytics. Served via Nginx.
2.  **Data Ingestion Service (Python/FastAPI):** Entry point for incoming pulses. Validates and forwards events to the analytics engine.
3.  **Analytics Service (Go):** High-performance processing engine that aggregates event counts in-memory.
4.  **User Service (Node.js/Express):** Acts as an internal API Gateway, fetching aggregated data from the Analytics service to serve the Frontend.

## Technical Stack
- **Containerization:** Docker (Multi-stage builds, Distroless images)
- **CI Pipeline:** GitHub Actions
- **Orchestration:** Kubernetes (Local: Kind)
- **Package Management:** Helm (Modular charts with dynamic templating)
- **Observability:** Prometheus, Grafana, Loki, Promtail
- **CD/GitOps:** ArgoCD

## Key Features
- **Polyglot Design:** Seamless integration between Python, Go, and Node.js services.
- **GitOps Workflow:** Fully automated deployments where Git serves as the single source of truth.
- **Advanced Helm Patterns:** Unified values management for the entire microservices stack.
- **Production-Ready Security:** Use of minimal Distroless images to reduce the attack surface.
- **Full-Stack Observability:** Centralized metrics and log aggregation within a unified Grafana interface.

## Local Deployment Guide

### Prerequisites
- Docker and Docker Compose
- Kind (Kubernetes in Docker)
- Helm
- kubectl

### 1. Cluster Setup
```bash
# Create the local cluster
kind create cluster --config kind-config.yaml --name pulse-cluster
```

### 2. Image Preparation
```bash
# Build and load images into Kind
docker build -t ingestion-service:v1 ./project-2/services/data-ingestion-service
docker build -t analytics-service:v1 ./project-2/services/analytics-service
docker build -t user-service:v1 ./project-2/services/user-service
docker build -t frontend:v1 ./project-2/frontend

kind load docker-image ingestion-service:v1 --name pulse-cluster
kind load docker-image analytics-service:v1 --name pulse-cluster
kind load docker-image user-service:v1 --name pulse-cluster
kind load docker-image frontend:v1 --name pulse-cluster
```

### 3. Deploy Platform
```bash
# Install the platform via Helm
helm install pulse ./project-2/k8s/helm/pulse-platform
```

### 4. Access the Dashboard
```bash
# Port-forward the frontend
kubectl port-forward svc/pulse-frontend 8080:80
```
Access the application at http://localhost:8080.

## Development and Maintenance
This project follows the GitOps pattern. Any changes to the Helm charts or values.yaml in the main branch are automatically detected and synchronized by ArgoCD, ensuring the cluster remains in the desired state.
