# Local Docker setup

Requires Docker Desktop with Compose.

Start all three apps from this folder:

```powershell
docker compose up --build -d
```

- Survey: <http://localhost:5263/?local>
- Help Desk: <http://localhost:5264/mock.html>
- Signatures: <http://localhost:5265/?mock=1>

These URLs use each app's local mock mode. Data is stored in the browser and may reset when its mock environment is cleared; real Puter-backed accounts and worker deployments are not configured by this local setup.

View logs with `docker compose logs -f`, stop the apps with `docker compose down`, or rebuild after source changes with `docker compose up --build -d`.

For Docker Hub publishing, VPS deployment, Traefik HTTPS, and troubleshooting, see [DEPLOY_GITHUB_DOCKERHUB.md](DEPLOY_GITHUB_DOCKERHUB.md).