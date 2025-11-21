# Kubernetes Web Application

A simple Kubernetes application deployment using nginx.

## Components

- **deployment.yaml**: Defines a deployment with 3 replicas of an nginx web server
- **service.yaml**: Exposes the deployment via a LoadBalancer service
- **configmap.yaml**: Configuration data for the application
- **namespace.yaml**: Dedicated namespace for the application

## Deploy

```bash
# Create namespace
kubectl apply -f namespace.yaml

# Deploy all resources
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f configmap.yaml

# Check status
kubectl get all -n default
```

## Access

Once deployed, the service will be available on port 80 (LoadBalancer) or port 30080 (NodePort).
