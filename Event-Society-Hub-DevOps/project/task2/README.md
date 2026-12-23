# Task 2 – Docker Hub, Kubernetes, NGINX Ingress and Kube Eagle

## Components
- Docker Hub image: `ahsan3362/event-society-hub:latest`
- Kubernetes namespace: `event-society`
- Deployment: `event-society-hub` (one replica for the single-node cluster)
- ClusterIP Service: `event-society-hub` on port 80
- NGINX Ingress host: `event-society.local`
- Kube Eagle installed with its Helm chart in namespace `monitoring`

## 1. Use the Assignment 4 single-node cluster
Check your existing Minikube profiles first:

```bash
minikube profile list
```

If the Assignment 4 single-node cluster already exists, start and use that profile. Otherwise create a separate single-node profile without disturbing other coursework clusters:

```bash
minikube start -p assignment4 --nodes=1 --driver=docker
kubectl config use-context assignment4
```

Confirm it is a single-node cluster:

```bash
kubectl get nodes -o wide
```

## 2. Build and push the image
From `project/task1`:

```bash
docker build -t ahsan3362/event-society-hub:latest .
docker login
docker push ahsan3362/event-society-hub:latest
```

## 3. Enable NGINX Ingress and deploy
```bash
minikube -p assignment4 addons enable ingress
kubectl apply -f project/task2/k8s/
kubectl -n event-society rollout status deployment/event-society-hub
kubectl -n event-society get pods,svc,ingress
```

Add this entry to `/etc/hosts` on the machine where the browser runs (use the IP returned by `minikube -p assignment4 ip`):

```text
<MINIKUBE_IP> event-society.local
```

Then open `http://event-society.local`.

## 4. Install Kube Eagle using Helm
Kube Eagle is a Prometheus exporter for Kubernetes pod resource requests, limits and actual usage. The chart's documented repository and installation commands are:

```bash
minikube -p assignment4 addons enable metrics-server
helm repo add kube-eagle https://raw.githubusercontent.com/cloudworkz/kube-eagle-helm-chart/master
helm repo update
helm upgrade --install kube-eagle kube-eagle/kube-eagle --namespace monitoring --create-namespace
helm -n monitoring status kube-eagle
kubectl -n monitoring get pods,svc
```

Check that metrics-server is ready:

```bash
kubectl -n kube-system get pods | grep metrics-server
kubectl top nodes
kubectl top pods -A
```

Kube Eagle exports metrics on port 8080. To inspect its metrics locally, first check the Service name with `kubectl -n monitoring get svc`, then port-forward that Service to local port 8080 and open `/metrics`. The chart deploys the exporter; a Prometheus/Grafana stack is a separate component if a visual dashboard is required.

## 5. Validation evidence
Save terminal/browser screenshots for:
- `kubectl get nodes -o wide`
- `kubectl -n event-society get pods,svc,ingress`
- successful browser access to `http://event-society.local`
- `helm -n monitoring status kube-eagle`
- `kubectl -n monitoring get pods,svc`
- `kubectl top nodes` and `kubectl top pods -A`

## References
- Kube Eagle Helm chart: https://github.com/cloudworkz/kube-eagle-helm-chart
- Kube Eagle exporter: https://pkg.go.dev/github.com/google-cloud-tools/kube-eagle
