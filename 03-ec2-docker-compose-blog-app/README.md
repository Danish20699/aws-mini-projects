# Lab 03: Host Multi-Container Docker Compose Stack on AWS EC2

Deployed the full 11-container [blog-web-app (Margin)](https://github.com/Danish20699/blog-web-app) stack—React/Vite frontend, FastAPI backend, PostgreSQL 16, Nginx reverse proxy gateway, Prometheus, Grafana, and 5 exporters—on a single Ubuntu EC2 instance in `ap-southeast-2`.

## Infrastructure & Sizing
- **Instance:** `blog-compose-aws` | `t3.medium` (2 vCPU, 4 GiB RAM) | `30 GiB gp3` EBS | `Ubuntu 26.04 LTS`
- **Security Group:** TCP `22` (SSH), `80` (HTTP Nginx Gateway), `3001` (Grafana)
- **Why `t3.medium` + `30 GiB`:** `t3.micro` (1 GiB RAM / 8 GiB disk) is insufficient for concurrent Node/Python image builds and 11 running containers.

## Setup Commands (On EC2)
```bash
sudo apt update && sudo apt install -y docker.io docker-compose-v2 git
sudo usermod -aG docker ubuntu && newgrp docker

git clone https://github.com/Danish20699/blog-web-app.git
cd blog-web-app
cp .env.example .env
echo "GATEWAY_PORT=80" >> .env

docker compose up -d --build
docker compose ps
```

## Troubleshooting & Real-World Lessons
- **Frontend API base on EC2 (`VITE_API_URL=/api`):** Setting `ENV VITE_API_URL=/api` in `frontend/Dockerfile` right after `COPY . .` ensures compiled React bundles route API calls through the EC2 Nginx gateway (`/api/` -> `backend:8000`) instead of `localhost:8000`.
- **Docker build order (`tsc` help error):** Running `npm run build` before `COPY . .` causes `tsc` to print usage/exit `1` because `tsconfig.json` is not in `/app` yet.
- **Security Group IPv6 vs IPv4 (`3001` timeout):** Port `80` worked while `:3001` timed out (`ERR_CONNECTION_TIMED_OUT`) because rule `3001` held an IPv6 CIDR (`2409:40d5::/32`) instead of IPv4 (`0.0.0.0/0`). Replacing the rule with `Anywhere-IPv4` resolved it immediately.
- **Cleanup:** Terminated `t3.medium` and verified EBS volume cleanup after capturing proof screenshots.

## Screenshots

![Margin feed live on EC2](./screenshots/03-margin-feed.jpg)

![Margin post reader on EC2](./screenshots/03-margin-reader.jpg)

![Grafana observability overview on EC2](./screenshots/03-grafana-overview.jpg)

![Grafana container, Nginx, and PostgreSQL metrics on EC2](./screenshots/03-grafana-infra.jpg)
