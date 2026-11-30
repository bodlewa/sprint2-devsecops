# Sprint 2 DevSecOps

## Hardened local stack

The backend runs as the dedicated `spring` user and the Nginx frontend runs as
`webapp`; both listen on unprivileged container port `8080`. The frontend is
attached only to `frontend-network`, PostgreSQL only to the internal
`backend-network`, and the backend API is the only service attached to both.
Compose waits for PostgreSQL and the API health checks before starting their
dependents, and applies CPU and memory limits to each service.

Copy `.env.example` to `.env` and set a strong `POSTGRES_PASSWORD`. The root
`.env` file is excluded from Git, and each image build context excludes
environment files, Git metadata, local keys, `node_modules/`, and `target/`.

Build and run the stack:

```sh
docker compose build
docker compose up -d
docker compose ps
```

The root `docker-compose.override.yml` publishes the frontend on
`http://localhost:14200` and the API on `http://localhost:18080`. PostgreSQL
has no host-published port. Check `/actuator/health` on the API port to verify
the Spring Boot Actuator health endpoint.

## Local image registry and vulnerability scans

Images are tagged `localhost:5000/sprint2/backend:v1.0.2` and
`localhost:5000/sprint2/frontend:v1.0.2`. Start the optional local registry
(bound to loopback only), then push the built images:

```sh
docker compose --profile registry up -d registry
docker compose push backend frontend
```

Inspect image layers and scan the exact versioned images before submitting:

```sh
docker history --no-trunc localhost:5000/sprint2/backend:v1.0.2
docker history --no-trunc localhost:5000/sprint2/frontend:v1.0.2
trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 1 \
  localhost:5000/sprint2/backend:v1.0.2
trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 1 \
  localhost:5000/sprint2/frontend:v1.0.2
```

The loopback-only registry is intended for local training use; use the
organization's authenticated registry for shared or production deployments.
# sprint2-devsecops2
# sprint2-devsecops2
# sprint2-devsecops2
