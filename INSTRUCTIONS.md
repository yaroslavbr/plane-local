# Running Plane locally

## Prerequisites

- Docker with Docker Compose
- Node.js >= 22.22
- pnpm 11 (`corepack enable pnpm`; picks the exact version from `package.json`)

## One-time setup

```bash
./setup.sh
```

This copies every `.env.example` to `.env` (root and `apps/*`), generates the Django `SECRET_KEY`, and runs `pnpm install`.

## Start

**1. Backend (API, workers, Postgres, Redis, RabbitMQ, MinIO) in Docker:**

```bash
docker compose -f docker-compose-local.yml up -d
```

The first run builds the API image. The `migrator` service applies database migrations and then exits.

Check that the API is up:

```bash
curl http://localhost:8000/api/instances/
```

**2. Frontends on the host:**

```bash
pnpm dev
```

Everything is served on one origin, **http://plane.local**, by the host nginx vhost
`/etc/nginx/sites-available/plane.local.conf` (`/etc/hosts` maps `plane.local` to 127.0.0.1).
It routes by path to the dev servers, like `apps/proxy/Caddyfile.ce` does in production:

| App                            | URL                                       | Proxied to     |
| ------------------------------ | ----------------------------------------- | -------------- |
| Web                            | http://plane.local/                       | 127.0.0.1:3000 |
| Admin (god-mode)               | http://plane.local/god-mode/              | 127.0.0.1:3001 |
| Space (public pages)           | http://plane.local/spaces/                | 127.0.0.1:3002 |
| Live (real-time collaboration) | http://plane.local/live/                  | 127.0.0.1:3100 |
| API                            | http://plane.local/api/, /auth/, /static/ | 127.0.0.1:8000 |

The base URLs in `apps/{web,admin,space,api,live}/.env` all point at `http://plane.local`, and the
frontend `.env` files set `__VITE_ADDITIONAL_SERVER_ALLOWED_HOSTS=plane.local` so Vite accepts the
proxied Host header. After changing any `.env`, restart `pnpm dev` and run
`docker compose -f docker-compose-local.yml up -d` (recreates the API containers with the new env).

On a fresh database, open the admin URL first to create the instance admin. Then sign up in the web app.

## After `git pull`

Stop `pnpm dev` before pulling, because a running dev server crashes when source files move. After pulling:

```bash
pnpm install                                             # pick up lockfile changes
docker compose -f docker-compose-local.yml up -d --build # rebuild API image, re-run migrations
pnpm dev
```

## Stop

```bash
# Frontends: Ctrl+C in the pnpm dev terminal, or:
lsof -ti:3000,3001,3002,3100 -sTCP:LISTEN | xargs -r kill

# Backend:
docker compose -f docker-compose-local.yml down      # keep data
docker compose -f docker-compose-local.yml down -v   # also delete the DB, uploads, and other volumes
```

## Database

Postgres 15 runs in the `plane-db` container. Credentials come from the root `.env` (container) and
`apps/api/.env` (API); both use the local defaults:

|          | From the host | From other containers (API, workers) |
| -------- | ------------- | ------------------------------------ |
| Host     | `127.0.0.1`   | `plane-db`                           |
| Port     | `5433`        | `5432`                               |
| Database | `plane`       | `plane`                              |
| User     | `plane`       | `plane`                              |
| Password | `plane`       | `plane`                              |

```bash
# From the host (DB client, psql, IDE):
psql postgresql://plane:plane@127.0.0.1:5433/plane

# Without a local psql:
docker compose -f docker-compose-local.yml exec plane-db psql -U plane -d plane
```

## Notes

- Postgres is published on host port **5433** (changed in `docker-compose-local.yml`) to avoid a clash with a local Postgres on 5432.
- Backend logs: `docker compose -f docker-compose-local.yml logs -f api`
