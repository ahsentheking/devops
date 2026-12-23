# Event & Society Hub – DevOps Project

This project packages the supplied Flutter application and its DevOps deployment files.

## Folder structure
- `task1/` – original Flutter source plus Dockerfile and NGINX config.
- `task2/` – Kubernetes Deployment, Service, Ingress and Kube Eagle Helm instructions.
- `task3/` – GitHub Actions release CI/CD workflow and instructions.

The assignment's opening folder instruction mentions `task4`, but the detailed requirements identify the CI/CD work as Task 3. This package uses `task3` to match the detailed task heading.

## Image
`ahsan3362/event-society-hub`

## Important
The supplied application README describes some features as sample-data/local-state demonstrations. The Docker image serves the Flutter web frontend; it does not add a new backend. Firebase integrations remain dependent on the configured Firebase project and its security rules.
