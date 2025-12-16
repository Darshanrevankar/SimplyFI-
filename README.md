# Multi-Service Application: Docker & Kubernetes Deployment

## Overview

This project is a **multi-service application** consisting of:

1. **Backend** – Spring Boot application running on Java 17  
2. **Frontend** – React application (vite) served via NGINX  
3. **Database** – MySQL 8  
4. **Cache (Optional)** – Redis  
5. **Reverse Proxy** – NGINX  

The application is fully **containerized** using Docker, orchestrated using **Docker Compose**, and deployable to **Kubernetes** (Minikube/Kind).

---


## Running the Application

# Build and start all services:
docker-compose up --build -d

# Check running containers:
docker ps

# View logs:
docker-compose logs -f backend
docker-compose logs -f react_app
docker-compose logs -f mysql-container

# Create namespace:
kubectl apply -f k8s/namespace.yaml

# Create secrets:
kubectl apply -f k8s/mysql-secret.yaml

# Deploy applications:
kubectl apply -f k8s/mysql-deployment.yaml
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/frontend-deployment.yaml
kubectl apply -f k8s/redis-deployment.yaml
kubectl apply -f k8s/proxy-deployment.yaml

# Verify pods and services:
kubectl get pods -n sample-app
kubectl get svc -n sample-app
