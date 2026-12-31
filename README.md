# Kubernetes Demo API – Minikube Deployment

A simple Node.js Express API project to practice containerization and Kubernetes deployment using **Docker, Docker Hub, Kubernetes, and Minikube**.

This project demonstrates how to build a Docker image, push it to Docker Hub, and deploy the application to a local Kubernetes cluster using Minikube.

## Technologies Used

- **Node.js & Express.js** – Backend API
- **Docker** – Containerization
- **Docker Hub** – Docker image registry
- **Kubernetes** – Container orchestration
- **Minikube** – Local Kubernetes cluster
- **kubectl** – Kubernetes command-line tool
- **Bash** – Deployment automation script

## Project Deployment Flow

```text
Node.js Express API
        |
        v
   Dockerfile
        |
        v
 Build Docker Image
        |
        v
 Push Image to Docker Hub
        |
        v
   Minikube Cluster
        |
        v
 Kubernetes Deployment
        |
        v
   Kubernetes Pods
        |
        v
 Kubernetes Service
        |
        v
 Access the API
```

## Project Structure

```text
Kubernetes_Demo/
│
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
│
├── Dockerfile
├── package.json
├── index.js
├── deploy.sh
└── README.md
```

## Prerequisites

Make sure the following tools are installed:

- Node.js
- Docker
- Docker Hub account
- Minikube
- kubectl

Start Minikube:

```bash
minikube start --driver=docker
```

Check cluster status:

```bash
minikube status
kubectl get nodes
```

## Deployment

### 1. Build and Push Docker Image

The deployment script builds the Docker image and pushes it to Docker Hub.

```bash
docker build -t pyaephyoaung237/kubernetes-demo-api:latest .
docker push pyaephyoaung237/kubernetes-demo-api:latest
```

### 2. Apply Kubernetes Manifests

Create the Deployment and Service resources:

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

### 3. Check Kubernetes Resources

Check running Pods:

```bash
kubectl get pods
```

Check Services:

```bash
kubectl get services
```

Check Service endpoints:

```bash
kubectl get endpoints kubernetes-demo-api-service
```

### 4. Access the Application

Use Minikube to access the application through its Kubernetes Service:

```bash
minikube service kubernetes-demo-api-service
```

Keep the terminal session open if Minikube starts a service tunnel.

## Automated Deployment Script

The `deploy.sh` script automates the deployment process.

```bash
#!/bin/bash
set -e

NAME="kubernetes-demo-api"
USERNAME="pyaephyoaung237"
IMAGE="$USERNAME/$NAME:latest"

echo "Building Docker image..."
docker build -t "$IMAGE" .

echo "Pushing image to Docker Hub..."
docker push "$IMAGE"

echo "Applying Kubernetes manifests..."
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

echo "Getting pods..."
kubectl get pods

echo "Getting services..."
kubectl get services

echo "Fetching the main service..."
kubectl get services "$NAME-service"
```

Run the deployment script:

```bash
chmod +x deploy.sh
./deploy.sh
```

**Note:** The image name in `k8s/deployment.yaml` must match the Docker image pushed to Docker Hub.

## Kubernetes Concepts Practiced

| Component | Purpose |
|---|---|
| Cluster | Runs Kubernetes workloads |
| Node | Machine that runs Pods |
| Deployment | Manages application Pods and replicas |
| Pod | Runs the application container |
| Service | Provides stable network access to Pods |
| NodePort | Exposes a Service through a node port |
| Readiness Probe | Checks whether a Pod is ready to receive traffic |
| Resources | Defines CPU and memory requests and limits |

## Useful Commands

```bash
# View Pods
kubectl get pods

# View Deployments
kubectl get deployments

# View Services
kubectl get services

# View detailed Pod information
kubectl describe pods

# View application logs
kubectl logs <pod-name>

# Delete Kubernetes resources
kubectl delete -f k8s/

# Stop Minikube
minikube stop
```

## Learning Objectives

Through this project, I practiced:

- Building and managing Docker images.
- Pushing container images to Docker Hub.
- Creating Kubernetes Deployment and Service YAML manifests.
- Deploying an Express API to a local Minikube cluster.
- Managing multiple application replicas.
- Understanding Pod health and readiness checks.
- Exposing applications through Kubernetes Services.
- Automating deployment tasks using Bash scripts.

## Author

**Pyae Phyo Aung**

GitHub: [@pyaephyoaung237](https://github.com/pyaephyoaung237)
