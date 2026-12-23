# Task 3 – GitHub Actions CI/CD

## Workflow
The actual GitHub Actions workflow must be stored at the **repository root** in `.github/workflows/release-deploy.yml`. This deliverable includes it at the root of the package and a copy in this task folder for documentation/submission.

The workflow runs when a GitHub Release is published. It:
1. Checks out the repository.
2. Builds the Flutter web Docker image using `project/task1/Dockerfile`.
3. Pushes two tags to Docker Hub: the release tag and `latest`.
4. Runs on a self-hosted Linux runner on the Fedora machine.
5. Selects the `assignment4` Kubernetes context.
6. Updates the `event-society-hub` Deployment image and waits for rollout completion.

## Required GitHub configuration
Create these repository Actions secrets:
- `DOCKERHUB_USERNAME`: your Docker Hub username (`ahsan3362` if unchanged).
- `DOCKERHUB_TOKEN`: a Docker Hub access token (do not use your account password).

## Required self-hosted runner
A GitHub-hosted runner cannot normally reach a Minikube cluster running on your personal Fedora laptop. Therefore this workflow intentionally uses a self-hosted runner on that same Fedora machine.

In GitHub: Repository → Settings → Actions → Runners → New self-hosted runner. Follow GitHub's Linux instructions and run the runner as the same Linux user that owns the Minikube kubeconfig (`ahsen123`). Keep the runner online. Confirm `docker`, `kubectl`, and the `assignment4` context work for that user.

## One-time setup
1. Create/use the single-node Minikube profile named `assignment4`.
2. Deploy Task 2 resources first so the Deployment exists.
3. Add the Docker Hub secrets.
4. Register and start the self-hosted runner.
5. Commit and push the workflow to the repository root `.github/workflows/`.
6. Create a GitHub Release with a tag such as `v1.0.0`.

## Verify
After publishing a release, open GitHub → Actions and inspect the workflow run. Then verify on Fedora:

```bash
kubectl -n event-society get deployment event-society-hub
kubectl -n event-society get pods
kubectl -n event-society describe deployment event-society-hub
```

Expected result: the Deployment rollout completes and its image is tagged with the published release tag.

## Security
Never commit Docker Hub passwords/tokens, Firebase Admin credentials, kubeconfig files, or GitHub runner credentials. Store Docker Hub credentials only in GitHub Actions secrets.
