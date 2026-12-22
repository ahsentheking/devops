# Task 1 - Kubernetes Cluster

## Objective
Create a 2-node Kubernetes cluster using Minikube and deploy an NGINX application with 3 replicas.

## Tools Used
- Fedora Linux
- Docker
- Minikube
- kubectl
- Kubernetes

## Deployment
Created an NGINX deployment with 3 replicas using deployment.yaml.

## Kubernetes Resources
- Nodes: 2
- Pods: 3
- Container Image: nginx:latest
- Service Type: ClusterIP

## Self-Healing
Deleted one running NGINX pod. Kubernetes automatically created a replacement pod to maintain 3 replicas.

## Screenshots
See the screenshots folder for command outputs and verification.
