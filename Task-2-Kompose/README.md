# Task 2 - Docker Compose to Kubernetes using Kompose

## 1. Objective
Convert a multi-container Docker Compose application into Kubernetes resources using Kompose and deploy it on a Minikube cluster.

## 2. Technologies Used
- Docker
- Docker Compose
- Docker Hub
- Kubernetes
- Minikube
- Kompose
- Python Flask
- Redis

## 3. Docker Application
Used the official Docker Compose Getting Started Flask and Redis application.

The Flask application uses Redis to maintain a request counter.

## 4. Docker Image
Built and published the web application image to Docker Hub.

Image:
ahsan3362/compose-demo:latest

## 5. Docker Compose Configuration
The Compose configuration contains two services:

- Web: Flask application, port 8000 mapped to 5000.
- Redis: Redis database, port 6379.

The web service uses the published Docker Hub image and restart policy always.

## 6. Kompose Conversion
Converted compose.yaml into Kubernetes manifests using:

kompose convert -f compose.yaml

Generated resources:
- web-deployment.yaml
- web-service.yaml
- redis-deployment.yaml
- redis-service.yaml

## 7. Kubernetes Deployment
Applied the generated Kubernetes manifests to Minikube.

Command:

kubectl apply -f .

The web and Redis deployments were created successfully.
Note: Kubernetes manifests were applied separately when necessary.

## 8. Manual Scaling
Modified web-deployment.yaml and changed replicas from 1 to 3.

Command:

kubectl apply -f web-deployment.yaml

Verified using:

kubectl get deployments
kubectl get pods -o wide

The web deployment reached 3/3 ready replicas.

## 9. Load Balancing Verification
Checked the web service:

kubectl get svc web

Checked its endpoints:

kubectl get endpoints web

Three web pod endpoints were registered with the web service.

This confirms that the service can route requests to the available web pods.

## 10. Docker Compose vs Kubernetes

| Docker Compose | Kubernetes |
|---|---|
| Uses compose.yaml | Uses YAML manifests |
| Manages containers | Manages Pods and Deployments |
| Uses restart policies | Supports self-healing |
| Uses Compose services | Uses Kubernetes Services |
| Suitable for local multi-container applications | Suitable for container orchestration |

## 11. Troubleshooting

### Issue 1: Wrong Compose Configuration
Initially, compose.yaml contained the temporary NGINX configuration.

Solution:
Replaced it with the Flask web application and Redis configuration.

### Issue 2: Kubernetes YAML Validation Error
Running kubectl apply -f . also attempted to apply compose.yaml.

Solution:
Applied only Kubernetes manifest files instead of the entire folder.

### Issue 3: Existing Load Test Pod
The load-test pod was already being deleted.

Solution:
Checked pod status and waited for its deletion before running the test again.

## 12. Conclusion
Successfully built and published a Docker image, converted Docker Compose configuration into Kubernetes manifests using Kompose, deployed the application on Minikube, and scaled the web deployment to three replicas.
0

