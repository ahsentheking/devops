# Task 3 - Scheduling, Affinity and Failure Recovery

## 1. Objective
To understand Kubernetes scheduling, node affinity, pod anti-affinity, node labels, resource management and failure recovery.

## 2. Technologies Used
- Kubernetes
- Minikube
- kubectl
- YAML

## 3. Original Deployment

File: qu3/hello-deployment.yaml

The original deployment contains two replicas of the hello-from application.

Important configurations:

- kind: Deployment
- replicas: 2
- strategy: RollingUpdate
- maxUnavailable: 100%
- container image: pbitty/hello-from:latest
- container port: 80

## 4. Pod Anti-Affinity

The original YAML uses podAntiAffinity.

It ensures that Pods with the same app label are scheduled on different nodes.

The topologyKey is kubernetes.io/hostname.

## 5. Initial Deployment

Command:

kubectl apply -f hello-deployment.yaml

Verification:

kubectl get pods -o wide

Both Pods were scheduled on different nodes.

## 6. Node Labeling

Added a label to the minikube node.

Command:

kubectl label nodes minikube disktype=task3 --overwrite

Verified using:

kubectl get nodes --show-labels

The label disktype=task3 was successfully added.

## 7. Updated Deployment

Created hello-deployment_updated.yaml.

Removed podAntiAffinity and added nodeSelector:

nodeSelector:
  disktype: task3

This schedules both replicas on the node having the task3 label.

Verification:

kubectl get pods -o wide -l app=hello

Both Pods were scheduled on minikube.

## 8. Resource Requests and Limits

Configured the following resources:

Requests:
- CPU: 100m
- Memory: 64Mi

Limits:
- CPU: 200m
- Memory: 128Mi

Verified using:

kubectl describe pod -l app=hello

## 9. Node Drain and Recovery

Drained the worker node for maintenance:

kubectl drain minikube-m02 --ignore-daemonsets --delete-emptydir-data

Checked node and Pod status:

kubectl get nodes
kubectl get pods -o wide

The worker node was temporarily unavailable for new scheduling.

Recovered the worker node:

kubectl uncordon minikube-m02

Verified again:

kubectl get nodes

Both cluster nodes returned to Ready status.

## 10. Conclusion

Successfully explored Kubernetes scheduling, Pod anti-affinity, node labels, nodeSelector, resource requests and limits, and node drain and recovery.
