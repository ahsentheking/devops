# Task 5 - ConfigMaps and Secrets

## 1. Objective
To create Kubernetes ConfigMaps and Secrets, use them as environment variables and mounted volumes, and observe the effect of ConfigMap updates.

## 2. Technologies Used
- Kubernetes
- Minikube
- kubectl
- Docker
- NGINX
- YAML

## 3. Namespace
Created a separate namespace:

task5

Command:
kubectl create namespace task5

## 4. ConfigMap Creation

Created configmap.yaml.

ConfigMap name: app-config

Configuration:
- APP_ENV: development
- APP_COLOR: blue
- APP_MESSAGE: Hello from ConfigMap v1

Applied using:

kubectl apply -f configmap.yaml

## 5. Secret Creation

Created secret.yaml.

Secret name: app-secret

Stored values:
- APP_USERNAME
- APP_PASSWORD

Applied using:

kubectl apply -f secret.yaml

## 6. Using ConfigMap and Secret

Created deployment.yaml using NGINX.

The Deployment uses:
- envFrom with ConfigMap.
- envFrom with Secret.
- ConfigMap mounted at /etc/app-config.
- Secret mounted at /etc/app-secret.

Verified environment variables using:

kubectl exec -n task5 deployment/config-secret-demo -- printenv APP_ENV APP_COLOR APP_MESSAGE APP_USERNAME

Verified mounted ConfigMap files:

kubectl exec -n task5 deployment/config-secret-demo -- ls /etc/app-config

Verified mounted Secret files:

kubectl exec -n task5 deployment/config-secret-demo -- ls /etc/app-secret

## 7. Updating ConfigMap

Updated the ConfigMap values:

APP_COLOR: green
APP_MESSAGE: Hello from ConfigMap v2

Applied the update:

kubectl apply -f configmap.yaml

The mounted ConfigMap files reflected the updated values.

Environment variables in the existing container retained their old values.

## 8. Deployment Restart

Restarted the Deployment:

kubectl rollout restart deployment/config-secret-demo -n task5

Verified updated environment variables after restart.

The new values were:
- APP_COLOR: green
- APP_MESSAGE: Hello from ConfigMap v2

## 9. ConfigMap vs Secret

| ConfigMap | Secret |
|---|---|
| Stores non-sensitive configuration | Stores sensitive information |
| Used for application settings | Used for passwords and credentials |
| Can be mounted as files | Can be mounted as files |
| Can provide environment variables | Can provide environment variables |
| Data is stored as plain configuration | Data is base64 encoded by default |

Note: Base64 encoding is not encryption.

## 10. Troubleshooting

### Issue 1: YAML indentation error
Incorrect YAML indentation caused a parsing error.

Solution:
Corrected the YAML indentation and applied the configuration again.

### Issue 2: Incorrect folder path
The Task 5 folder was not found because it had not been created with the expected path.

Solution:
Created the folder using mkdir -p and continued the work.

## 11. Conclusion

Successfully created and used Kubernetes ConfigMaps and Secrets as environment variables and volumes. Updated the ConfigMap and observed how changes affect mounted files and environment variables.
