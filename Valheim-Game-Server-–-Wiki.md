Welcome to the Valheim Game Server Wiki!
This repo documents the process of building, deploying, and maintaining a dedicated Valheim server using Docker, GitHub Actions, and DevSecOps practices.

## Overview

This project is more than just a Valheim server — it’s also a practical DevSecOps exercise.

It demonstrates:

* Infrastructure as Code (IaC) → all deployment configuration is version-controlled.
* CI/CD Pipeline → changes pushed to main are automatically deployed via a self-hosted GitHub Actions runner.
* Security-First Mindset → firewall rules, secrets management, deploy keys, and principle of least privilege.
* Automation → auto-updates (Watchtower), backups, and scripted deployment.

## Server Specs

Tested on:

* CPU: Ryzen 5 1600 (6c/12t)

* RAM: 16 GB

* Storage: 240 GB SSD

* OS: Ubuntu Server 22.04 / 24.04 LTS

Plenty of headroom for Valheim + CI/CD runner.

## Deployment Architecture

```mermaid
flowchart TD
    A[GitHub Repo] -->|Push main| B[GitHub Actions CI/CD]
    B --> C[Self-hosted Runner]
    C --> D[deploy_valheim.sh]
    D --> E[Docker Compose to Container]
    E --> F[Valheim Clients]
    F -->|Allowed IPs only| G[Firewall]
    C --> H[Watchtower: Auto-Updates]
    C --> I[Backups & Cron Jobs]
```
## Security Measures

* Firewall: Restricts inbound traffic to known friend IPs only.
* SSH Hardening:
  * Forced command for GitHub Actions deploy key
  * No interactive shell, no port forwarding
* Deploy Keys: GitHub Deploy Key (read-only) per repo.
* No Secrets in Git: .env is excluded, only .env.example committed.
* Docker Group Access: game_server user runs the runner and docker services securely.

## CI/CD Pipeline

* Self-hosted GitHub Runner runs on the Valheim host.
* Workflow triggers on:
  * Push to main
  * Manual dispatch (workflow_dispatch)

Steps:
1. Fetch latest code (git fetch/reset)
2. Pull new container images (docker compose pull)
3. Restart services (docker compose up -d)
4. Cleanup old images

## Automation

Backups
* Built into the container.
* Configurable via .env:
```bash
BACKUPS=true
BACKUPS_CRON=5 * * * *   # hourly
BACKUPS_MAX_AGE=3        # keep 3 days
```
* Stored in ./backups.
* Can sync to external NAS with rsync.

Updates
* Managed by Watchtower.
* Configured to update only labeled containers.
* Runs daily at 05:00.

## Setup Guide (Summary)

1. Prepare Ubuntu server, install Docker + Compose.
2. Clone this repo:
3. git clone git@github.com:MrGuato/Valheim_Game_Server.git ~/gameserver
4. Configure .env file (server name, password, etc.).
5. Start services:
```bash
docker compose up -d
```
6. Configure firewall + UniFi port forwarding (2456–2457 UDP).
7. Install GitHub Actions runner on server (as game_server).
8. Add repo Deploy Key in GitHub for git fetch.
9. Push changes → CI/CD pipeline redeploys automatically.

For detailed steps, see the [README](https://github.com/MrGuato/Valheim_Game_Server).

## Why This Matters

* For Gamers: Easily spin up a private, automated, and secure Valheim server for friends.
* For Engineers: Serves as a real-world DevSecOps lab project (CI/CD, Docker security, firewalling, automation).
* For Job Prospects/Peers: Demonstrates applied security engineering, automation, and infrastructure-as-code practices.

## Future Enhancements

* Add monitoring (Grafana + Prometheus or lightweight alternatives).
* Alerting on failed backups or container crashes.
* More granular firewall rules (per-user/IP).
* Add a validate.yml workflow to lint Docker Compose before deploy.
* Option to run on Kubernetes for advanced orchestration.