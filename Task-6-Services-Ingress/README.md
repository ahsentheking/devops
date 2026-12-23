# Task 6 – Kubernetes Services and Ingress

## Objective
To deploy an NGINX application on Kubernetes and expose it using ClusterIP, NodePort, and Ingress services.

## Implementation

1. Created a Kubernetes namespace named `task6`.
2. Created an NGINX Deployment with two replicas.
3. Created a ClusterIP Service to provide internal communication.
4. Created a NodePort Service using port `30081`.
5. Enabled the NGINX Ingress Controller in Minikube.
6. Created an Ingress resource with hostname `task6.local`.
7. Configured `/etc/hosts` to resolve `task6.local` to the Minikube IP.
8. Tested application access through Ingress and NodePort.
9. Tested internal service communication using a BusyBox client.
10. Scaled the NGINX Deployment to three replicas.

## Testing Commands

- `kubectl get pods -n task6`
- `kubectl get services -n task6`
- `kubectl get ingress -n task6`
- `kubectl get endpoints task6-clusterip -n task6`
- `kubectl describe ingress task6-ingress -n task6`

## Results

The NGINX application was successfully deployed and accessed through ClusterIP, NodePort, and Ingress. Internal service connectivity was verified, and deployment scaling was tested.

## Conclusion

Kubernetes Services provide stable network access to application Pods. Ingress provides HTTP-based external access using hostname-based routing.
