# develop-devOps

My hands-on DevOps learning lab: containerized projects, CI pipelines, systemd automation, monitoring and a personal Linux/Docker reference. I'm learning DevOps by building things, breaking them and writing down what I figure out.

[![guestbook-ci](https://github.com/wertyjonio/develop-devOps/actions/workflows/guestbook-ci.yml/badge.svg)](https://github.com/wertyjonio/develop-devOps/actions/workflows/guestbook-ci.yml)
[![todo-ci](https://github.com/wertyjonio/develop-devOps/actions/workflows/todo-ci.yml/badge.svg)](https://github.com/wertyjonio/develop-devOps/actions/workflows/todo-ci.yml)
[![security](https://github.com/wertyjonio/develop-devOps/actions/workflows/security.yml/badge.svg)](https://github.com/wertyjonio/develop-devOps/actions/workflows/security.yml)

## Projects

| Project | What it demonstrates | Stack |
|---------|----------------------|-------|
| **[Guestbook](guestbook-new/)** (main project) | Three-container app behind a reverse proxy: multi-stage builds, healthchecks, internal-only services, persistent storage, hardened containers, CI pipeline with image publishing, monitoring with provisioned Grafana dashboards and Telegram alerts; deployed to a VPS with automatic HTTPS via Caddy | Vite, Node.js/Express, Redis, Nginx, Caddy, Prometheus, Grafana, Docker Compose, GitHub Actions |
| **[Todo API](archive_projects/docker-compose2/)** | REST API with a database, startup ordering via healthchecks, config kept out of code (`.env`), layer caching, CI with a smoke test | Flask, PostgreSQL 16, Docker Compose, GitHub Actions |
| **[Guestbook v1](archive_projects/docker_compose_frontend/)** | Earlier iteration of the guestbook: static HTML frontend on Nginx, Node.js API, Redis with AOF persistence and healthchecks. Superseded by the main version above (multi-stage build, Redis password, SPA routing) | Nginx, Node.js/Express, Redis, Docker Compose |
| **[Smart Backup](archive_projects/smart-backup/)** | Backup utility in a minimal Alpine container, run on a schedule by a systemd service and timer (`Persistent=true`), host folders mounted as volumes | Bash, Docker, systemd |
| **[Catnip](archive_projects/flask-app2/)** | Packaging a small Flask app as a custom image, publishing it to Docker Hub and deploying it to a cloud platform | Flask, Docker, Docker Hub, Render |
| [`devops-notes/`](devops-notes/README.md) | Personal reference split by topic: Git, Linux, networking, systemd, hardening, Docker, CI/CD, VPS setup, Ansible, monitoring, interview questions and 24 Docker practice tasks (in Russian) | Markdown |

The smaller and earlier projects live in [`archive_projects/`](archive_projects/); each has its own README.

## Featured project: Guestbook

```
browser ──> frontend (nginx) ──/api/──> api (node :3000) ──> redis (:6379)
            only published port          internal only        internal only

prometheus ──scrapes──> api, redis-exporter, node-exporter ──> grafana (dashboards)
     └──alerts──> alertmanager ──> Telegram
```

- Multi-stage Docker build: Node builds the Vite app, the final image contains only Nginx and static files.
- Nginx serves the SPA (with a fallback for client-side routes) and acts as a reverse proxy for the API.
- Redis is password-protected, uses AOF persistence and a named volume, and is not reachable from outside the Compose network.
- Startup order is driven by healthchecks, not just container start.
- Hardened containers: non-root users, all Linux capabilities dropped, read-only filesystems, memory and CPU limits, log rotation, and isolated networks so the frontend cannot reach Redis.
- Monitoring: Prometheus scrapes the API, Redis (through an exporter) and the host (node-exporter); Grafana is configured entirely from files (data source and dashboard provisioning), so the whole stack comes up with a ready dashboard after `docker compose up`. Alert rules (target down, Redis down, disk, Redis memory, CPU) are sent to Telegram through Alertmanager.
- Secrets live in `.env` (git-ignored); a safe `.env.example` template is committed.

Run it locally:

```bash
cd guestbook-new
cp .env.example .env     # set your own REDIS_PASSWORD and GRAFANA_ADMIN_PASSWORD
docker compose up -d --build
# app:     http://localhost:8080
# Grafana: http://localhost:3000  (user admin, password from .env)
```

## Monitoring

The Guestbook stack ships with its own monitoring (see [`guestbook-new/`](guestbook-new/) and [`devops-notes/12-monitoring.md`](devops-notes/12-monitoring.md)):

- **Prometheus** scrapes the API, `redis-exporter`, `node-exporter` and itself every 15 seconds and keeps 15 days of data.
- **Grafana** is provisioned from files: the Prometheus data source (fixed `uid`) and the `Guestbook` dashboard (service availability, Redis memory and clients, disk usage, CPU, free RAM). Nothing has to be clicked together after a fresh start.
- **Alerting:** Prometheus evaluates rules from `prometheus/alerts.yml` (`TargetDown`, `RedisDown`, `DiskAlmostFull`, `RedisMemoryHigh`, `HighCPU`, each with a `for:` delay against false alarms) and hands firing alerts to **Alertmanager**, which sends them to a Telegram chat through a bot (and reports when the problem is resolved). The bot token is kept in a git-ignored file and, on the server, comes from a GitHub secret.
- Metrics and monitoring traffic use their own Compose networks (`metrics`, `monitoring`), separate from the application networks. Grafana is published on `127.0.0.1` only.
- On the VPS the same stack is rolled out by the `deploy` workflow and Ansible (configs copied, services restarted when configs change, Grafana health checked, Telegram token delivered from a GitHub secret); Grafana is reached through an SSH tunnel.

## Deployment

The Guestbook runs on a VPS rented by the hour, which is enough for learning and keeps costs low. Because the server is recreated from scratch each time, its setup is automated with Ansible (see [`ansible/`](ansible/)) and documented step by step in [`devops-notes/10-vps-setup.md`](devops-notes/10-vps-setup.md).

```
internet ──443──> Caddy (HTTPS, Let's Encrypt) ──> frontend (nginx, 127.0.0.1:8080) ──> api ──> redis
```

- **Domain:** a free [DuckDNS](https://www.duckdns.org/) subdomain pointing to the VPS IP.
- **HTTPS:** [Caddy](https://caddyserver.com/) runs on the host, obtains and renews the TLS certificate automatically and proxies traffic to the frontend container, which is bound to `127.0.0.1` only.
- **Caddyfile:** generated by Ansible from a Jinja2 template; Caddy is reloaded by a handler when the config changes.
- **Images:** pulled from GHCR, pinned by commit SHA.
- **Delivery:** the `deploy` workflow (run by hand with a commit SHA) uses a dedicated SSH key and Ansible to roll that exact version out; rolling back means running it again with an older SHA. Secrets (`DEPLOY_SSH_KEY`, `REDIS_PASSWORD`, `GRAFANA_ADMIN_PASSWORD`, `TELEGRAM_BOT_TOKEN`) live in GitHub Secrets and are passed to Ansible as variables at run time; the server pulls images with the short-lived `GITHUB_TOKEN` of the run.
- **Firewall:** UFW allows only SSH, 80 and 443.
- **Monitoring on the server:** the same playbook copies `prometheus/`, `grafana/` and the Alertmanager config next to the compose file, writes the Telegram bot token from a GitHub secret to a file, restarts Prometheus, Grafana and Alertmanager only when their configs changed (bind-mounted files are not picked up by `compose up`) and waits for Grafana's health endpoint. Grafana listens on `127.0.0.1:3000` only (not proxied by Caddy, not opened in UFW); to look at it, use an SSH tunnel. The API's metrics port is never routed through Nginx, and the deploy workflow checks that `/api/metrics` returns 404 on the public domain.

## CI/CD and automation

All workflows live in [`.github/workflows/`](.github/workflows/). Project workflows use path filters, so a change in one project does not trigger the pipelines of the others.

| Workflow | Trigger | What it does |
|----------|---------|--------------|
| **guestbook-ci** | push to `main` and pull requests touching `guestbook-new/` | Lint (hadolint), validate Compose, build, smoke test through Nginx, Trivy image scan, publish to GHCR on `main` |
| **deploy** | manual (`workflow_dispatch`) with a commit SHA | Checks that images for that SHA exist in GHCR, connects to the VPS over SSH, runs the Ansible deploy playbook (app, `.env`, Prometheus and Grafana configs), checks the site over HTTPS and that metrics are not reachable through the public domain; rollback = run it again with an older SHA |
| **todo-ci** | push to `main` and pull requests touching `archive_projects/docker-compose2/` | Lint (hadolint), validate Compose, build, smoke test on `/health` (checks the app and PostgreSQL together), logs on failure, cleanup |
| **security** | every push and pull request | Scans the full git history for leaked secrets with gitleaks |
| **schedule-scan** | weekly (Monday, cron) and manually | Rebuilds the Guestbook and Todo API images and scans them with Trivy, so new CVEs in base images and dependencies are found even without code changes |
| **Dependabot** | weekly | Opens pull requests with updates for GitHub Actions, Docker base images, Compose images, npm and pip dependencies |

### Guestbook pipeline in detail

1. **Lint** both Dockerfiles with [hadolint](https://github.com/hadolint/hadolint).
2. **Validate** the Compose file (`docker compose config`).
3. **Build** all images.
4. **Smoke test:** start the whole stack and check `/api/health` through Nginx.
5. Print container logs on failure and always clean up.
6. **Scan** the built images with [Trivy](https://github.com/aquasecurity/trivy): fixable HIGH and CRITICAL vulnerabilities fail the pipeline.
7. **Publish** (only on pushes to `main`, after all checks pass): build the images and push them to GitHub Container Registry, tagged `latest` and with the commit SHA. Layers are cached between runs with the GitHub Actions cache.

### Principles

- No real secrets in CI: the checks run with the template values from `.env.example`, and publishing uses the built-in short-lived `GITHUB_TOKEN` with minimal permissions.
- Third-party actions that handle security checks (Trivy) are pinned to a full commit hash.
- Every change goes through a branch and a pull request.

## Skills practiced so far

- **Linux:** shell scripting, processes and signals, systemd services and timers, networking, SSH and firewall hardening
- **Containers:** Dockerfiles, multi-stage builds, Docker Compose, networks, volumes, healthchecks, Docker Hub
- **Container hardening:** non-root users, dropped capabilities, read-only filesystems, resource limits, network segmentation, image vulnerability scanning
- **Data stores:** PostgreSQL and Redis in containers, persistent volumes
- **Web:** Nginx as a static server and reverse proxy; Caddy as an HTTPS reverse proxy with automatic certificates
- **CI:** GitHub Actions workflows, path filters, job dependencies, matrix builds, scheduled runs, build caching, publishing images to GHCR, secret scanning, pinning actions by commit hash, reading and fixing failing pipelines
- **Dependency hygiene:** Dependabot for actions, Docker images and packages
- **Git workflow:** feature branches, pull requests, resolving merge conflicts and divergent branches
- **Deployment:** deploying a container image to a cloud platform (Render); manual deployment of a Compose stack to a VPS from GHCR images pinned by commit SHA; free domain (DuckDNS) with automatic HTTPS through Caddy
- **Configuration management:** Ansible playbooks, templates (Jinja2) and handlers for repeatable server setup
- **CD:** manual-trigger deploy workflow with a dedicated CI SSH key, GitHub Secrets and variables, image existence check before deploy, end-to-end HTTPS check, a negative check that metrics are not exposed publicly, rollback by commit SHA
- **Monitoring:** Prometheus (scrape config, `up`, PromQL basics: `rate`, aggregations, label selectors), exporters for Redis and the host, Grafana provisioning of data sources and dashboards from files (dashboards as code), separate Compose networks for metrics traffic, alert rules (`expr`, `for`, pending/firing states), Alertmanager and Telegram notifications
- **Security hygiene:** keeping secrets out of Git, GitHub push protection, least-privilege setups

## Roadmap

- [x] Docker and Docker Compose fundamentals
- [x] CI with GitHub Actions (lint, build, smoke test)
- [x] Publish images to GitHub Container Registry
- [x] Secret scanning (gitleaks) and image vulnerability scanning (Trivy) in CI
- [x] Run containers as a non-root user
- [x] CI for Todo API
- [x] Scheduled Trivy scan and Dependabot configuration
- [x] Branch protection for `main` (required pull request and checks)
- [x] Manual deploy to a VPS: key-only SSH, hardened sshd, UFW, Docker Engine, images pulled from GHCR by commit SHA
- [x] Harden the applications (graceful shutdown, healthcheck for the frontend, pinned base images)
- [x] Domain and HTTPS (Caddy, free DuckDNS domain)
- [x] Continuous delivery: deploy to the server from GitHub Actions (SSH key for CI, Ansible), rollback by commit SHA
- [x] Automate server setup and deployment with Ansible (server setup and app deployment playbooks, tested on a fresh VPS)
- [x] Monitoring with Prometheus and Grafana (exporters, provisioned data source and dashboard, deployed to the VPS by the same Ansible playbook)
- [x] Alerting (Prometheus alert rules, Alertmanager, Telegram notifications)
- [ ] Provision infrastructure with Terraform
- [ ] Kubernetes basics (k3s / minikube)

## Repository layout

```
.
├── .github/
│   ├── workflows/              # guestbook-ci, todo-ci, security, schedule-scan, deploy
│   └── dependabot.yml          # automatic dependency update PRs
├── guestbook-new/              # main project (own README inside)
│   ├── prometheus/             # Prometheus scrape config and alert rules
│   ├── alertmanager/           # Alertmanager config (Telegram receiver)
│   └── grafana/                # provisioning (data source, dashboard provider) and dashboard JSON
├── archive_projects/
│   ├── docker_compose_frontend/   # Guestbook v1
│   ├── docker-compose2/           # Todo API
│   ├── flask-app2/                # Catnip
│   └── smart-backup/              # Smart Backup
├── ansible/                    # playbooks: server setup (site.yml, incl. Caddy) and app deployment incl. monitoring configs (deploy.yml)
├── devops-notes/               # personal reference notes and Docker practice tasks
└── README.md
```
Проект переехал на gitlab: https://gitlab.com/personal-group651849/develop-devOps
