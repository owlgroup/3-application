# Three Applications

Survey, Help Desk, and Signatures from the Everything project, packaged for local Docker use and deployment to the existing VPS Traefik instance.

## Apps

- Survey: <https://survey.srv1707839.hstgr.cloud/?local>
- Help Desk: <https://help.srv1707839.hstgr.cloud/mock.html>
- Signatures: <https://sign.srv1707839.hstgr.cloud/?mock=1>

## Local Docker

Requires Docker Desktop with Compose:

```powershell
docker compose up --build -d
```

The apps are available at `http://localhost:5263/?local`, `http://localhost:5264/mock.html`, and `http://localhost:5265/?mock=1`.

## Deployment

See [DEPLOY_GITHUB_DOCKERHUB.md](DEPLOY_GITHUB_DOCKERHUB.md) for Docker Hub publishing, VPS deployment, Traefik TLS, GitHub Actions, and troubleshooting. See [DOCKER.md](DOCKER.md) for local usage.

The current images run Vite development servers in mock mode. This repository is for demos and development, not production use with real customer data.