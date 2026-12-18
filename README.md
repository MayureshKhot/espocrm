# EspoCRM Project

Dockerized EspoCRM setup using PostgreSQL 17, ready for local development and VPS deployment behind Caddy.

## Repository Structure

- `compose.yaml` — Local development stack (`espocrm`, `espocrm-db`, `espocrm-daemon`)
- `compose.prod.yaml` — Production stack for the VPS (attaches `espocrm` to the existing `automation-stack_automation` network for Caddy reverse proxy)
- `custom/` — Backend PHP customizations, entity definitions, metadata, hooks, and layouts
- `client/custom/` — Frontend JS/CSS/template customizations
- `.env.example` — Environment variable template

## Local Development Setup

1. Copy `.env.example` to `.env` and update credentials if needed:
   ```bash
   cp .env.example .env
   ```
2. Start Docker Desktop (if on Windows/macOS), then run:
   ```bash
   docker compose up -d
   ```
3. Open EspoCRM at `http://localhost:8080` and log in using `ESPOCRM_ADMIN_USERNAME` and `ESPOCRM_ADMIN_PASSWORD` from `.env`.

### Useful Dev Commands

Rebuild EspoCRM metadata & cache after editing `custom/` or `client/custom/`:
```bash
docker compose exec espocrm php command.php rebuild
docker compose exec espocrm php command.php clear-cache
```

View logs:
```bash
docker compose logs -f espocrm
```

## Production Deployment (VPS)

1. Clone this repository on the VPS (e.g., `~/espocrm`) and create `.env` from `.env.example` with production credentials and `ESPOCRM_SITE_URL=https://espo.crazyfor.tech`.
2. Start the production stack:
   ```bash
   docker compose -f compose.prod.yaml up -d
   ```
3. Route `espo.crazyfor.tech` to `espocrm:80` in Caddy (`~/automation-stack/Caddyfile`) and reload Caddy.
4. After pulling code changes from Git:
   ```bash
   git pull
   docker compose -f compose.prod.yaml up -d
   docker compose -f compose.prod.yaml exec -T espocrm php command.php rebuild
   ```
