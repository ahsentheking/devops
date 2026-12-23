# Task 1 – Dockerize Event & Society Hub

## Application inspected
The supplied project is a Flutter/Dart application named **Event & Society Hub**. It includes student, society administrator and super-administrator screens/modules. The source includes Riverpod state management, GoRouter navigation, QR generation/scanning packages, Firebase Core, Firebase Authentication and Cloud Firestore packages.

The supplied project README states that some features still use sample data and local state. Therefore, this container build packages the existing Flutter **web frontend** and serves its compiled static files through NGINX. It does not invent a separate backend or database. Firebase client integration remains in the Flutter application and still requires valid Firebase project configuration, authentication settings, Firestore rules and indexes where applicable.

## Files added
- `Dockerfile`: multi-stage build; Flutter compiles the web app, then NGINX serves `build/web`.
- `nginx.conf`: serves the Flutter web app and supports client-side route fallback.
- `.dockerignore`: excludes local build/cache folders from the Docker build context.
- All supplied application source files are retained, excluding generated `.dart_tool` and `build` caches.

## Build and test locally
Run these commands from this folder (`project/task1`):

```bash
docker build -t ahsan3362/event-society-hub:1.0.0 .
docker run --rm -d --name event-society-hub -p 8080:80 ahsan3362/event-society-hub:1.0.0
docker ps
```

Open `http://localhost:8080` in a browser. Stop the test container with:

```bash
docker stop event-society-hub
```

## Upload to Docker Hub
```bash
docker login
docker push ahsan3362/event-society-hub:1.0.0
```

Replace `ahsan3362` if the Docker Hub username/repository differs.

## Important Firebase note
Firebase web configuration is client-side configuration, not a substitute for security rules. Do not place Firebase Admin service-account JSON or private credentials in this source tree or Docker image. Configure Firebase Authentication providers and Firestore security rules in the Firebase Console before relying on live data.
