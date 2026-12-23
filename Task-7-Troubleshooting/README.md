# Task 7 – Troubleshooting Challenge

## Issue 1: ImagePullBackOff

### Problem
The Deployment used an invalid image:
nginx:invalid-version

### Diagnosis
Used the following commands:

- kubectl get pods
- kubectl describe pod task7-broken-app-bb5b675c-7md44

The Events section showed ErrImagePull and ImagePullBackOff because the image tag was not found.

### Resolution
Changed the image to nginx:latest.

### Verification
Command: kubectl get deployment task7-broken-app

Result:
READY: 1/1
UP-TO-DATE: 1
AVAILABLE: 1

## Issue 2: Service Selector Mismatch

### Problem
The Service selector was app: wrong-label, which did not match the Deployment Pod label.

### Diagnosis
Used:

- kubectl describe service task7-broken-service
- kubectl get endpoints task7-broken-service

The Service had no endpoints.

### Resolution
Changed the Service selector to:

app: task7-broken-app

### Verification
Command: kubectl get endpoints task7-broken-service

Result:
10.244.1.21:80

The Service successfully discovered the application Pod.
