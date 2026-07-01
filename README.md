# Hello Express Docker

A minimal Node.js/Express "Hello World" API, containerized with Docker and
tested automatically via GitHub Actions on every push.

## What's included
- `index.js` — Express app with `/` and `/health` endpoints
- `Dockerfile` — builds a production image on `node:20-alpine`
- `docker-compose.yml` — runs the app locally with a container healthcheck
- `.github/workflows/docker-ci.yml` — builds the image and runs a health
  check against `/health` on every push/PR to `main`

## Run locally (without Docker)
\`\`\`bash
npm install
npm start
\`\`\`
Visit http://localhost:3000

## Run with Docker Compose
\`\`\`bash
docker compose up --build
\`\`\`
Visit http://localhost:3000/health

## Assumptions
- App listens on port 3000 by default (configurable via `PORT` env var).
- `/health` is used as the container/CI health check endpoint.
- CI runs on GitHub-hosted `ubuntu-latest` runners with Docker preinstalled.