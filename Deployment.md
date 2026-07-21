# Deployment

Self-host the full BetterFleet stack, or run only the backend behind your own reverse proxy. The reference deployment lives in [`deployment/`](https://github.com/zelytra/BetterFleet/tree/master/deployment).

## The stack

`deployment/docker-compose.yml` brings up five services:

| Service | Image | Host port | Role |
|---|---|---|---|
| `backend` | `zelytra/better-fleet-backend:latest` | `2601 → 8080` | Quarkus API + WebSocket sessions |
| `frontend` | `zelytra/better-fleet-website:latest` | `2602 → 80` | the public website |
| `keycloak` | `quay.io/keycloak/keycloak:24.0` | `2604 → 8080` | authentication (OIDC) |
| `postgres-app` | `postgres:14.2-alpine` | `2600 → 5432` | app database |
| `postgres-auth` | `postgres:14.2-alpine` | `2603 → 5432` | Keycloak database |

> The **desktop client** is not part of this stack — it is distributed as a Windows installer via [GitHub Releases](https://github.com/zelytra/BetterFleet/releases) and auto-updates itself.

## Prerequisites
- Docker + Docker Compose
- A domain and a reverse proxy (NGINX example below) terminating TLS
- A [proxycheck.io](https://proxycheck.io) API key (server geolocation)

## Configure

Create a `.env` next to `docker-compose.yml`:

```env
POSTGRES_USER=betterfleet
POSTGRES_PASSWORD=change-me
PUBLIC_KEYCLOAK_HOSTNAME=https://auth.example.com/auth
PUBLIC_QUARKUS_HOSTNAME=https://api.example.com
PROXY_CHECK_API_KEY=your-proxycheck-key
KEYCLOAK_USER=admin
KEYCLOAK_PASSWORD=change-me
# Referenced by the (non-operational) Microsoft IdP — leave empty unless you're working on #674
MICROSOFT_CLIENT_ID=
MICROSOFT_CLIENT_SECRET=
```

## Run

```sh
cd deployment
docker compose up -d
```

Keycloak imports the `Betterfleet` realm from `deployment/keycloak/config` **only if the realm doesn't already exist** (it's a seed — later changes are made in the admin console, not the JSON). The backend `depends_on` Keycloak's health check, which waits until the realm's discovery document is actually served, so it never boots with an uninitialised tenant (this was issue #629).

## Reverse proxy (NGINX)

Front the website (`/`) and the backend (`/api`) with a single vhost. The WebSocket needs the `Upgrade` headers and long timeouts:

```nginx
server {
    server_name betterfleet.fr;

    location / {
        proxy_pass http://127.0.0.1:2602;
    }

    location /api {
        rewrite /api/(.*) /$1 break;
        proxy_pass http://127.0.0.1:2601;
        proxy_redirect off;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_http_version 1.1;
        proxy_connect_timeout 3h;
        proxy_send_timeout 3h;
        proxy_read_timeout 3h;
    }

    listen [::]:80;
    listen 80;
}
```

Keycloak (`2604`) is proxied on its own hostname; the container runs with `KC_PROXY=edge` and `PROXY_ADDRESS_FORWARDING=true`, so terminate TLS at the proxy.

## Authentication

Players sign in with a **BetterFleet account** registered on Keycloak (username/email + password) — the seeded realm has self-registration enabled. No external identity provider is required to run the stack.

> The realm also ships a **Microsoft** identity provider, but it is **not operational** — Microsoft/Xbox login is not a supported method today (tracked in [#674](https://github.com/zelytra/BetterFleet/issues/674)). That's why the `MICROSOFT_CLIENT_ID` / `MICROSOFT_CLIENT_SECRET` in `.env` are left empty.

> **Security — do this before going public.** The seeded realm's `application` client uses wildcard `redirectUris` / `webOrigins` (`*`) for convenience. Lock them to your real origins (`https://betterfleet.fr/*` and the desktop client's `https://tauri.localhost/*`) in the admin console, disable Direct Access Grants, and turn off permanent lockout. Keep regular backups of the `postgres-auth` volume.

## Production gotchas

Real issues hit on the production box — worth checking on any host:

- **Hairpin NAT / `extra_hosts`.** If the box cannot reach its own public IP (common behind NAT), the backend's OIDC discovery to the public Keycloak URL fails and it boots broken. Map the public hostname to the internal IP via `extra_hosts` on the `backend` service. (This caused a ~6-minute outage — #655.)
- **MTU.** If the uplink MTU is below 1500 (e.g. 1420) but the Docker bridge stays at 1500, outbound TLS from containers stalls for seconds. Set the daemon/bridge MTU to match the link. Test from *inside* the container.
- **Keycloak startup.** Cold, loaded boxes can take ~15s+ before Keycloak serves the realm — the compose health check already accounts for this with a generous `start_period`.

## Release process

Releases are driven by the **`Publish`** workflow ([`.github/workflows/release.yml`](https://github.com/zelytra/BetterFleet/blob/master/.github/workflows/release.yml)) — **not** by a keyword in a commit message.

**To cut a release:** push a `v*` tag (e.g. `v2.0.1`), or run the workflow manually (`workflow_dispatch`) with a version.

The workflow then:
1. Resolves the version from the tag and **auto-syncs the version files** via `set-version-from-tag.mjs` — you no longer hand-edit them.
2. Runs the **verify** job (backend + webapp + website build & tests) before publishing anything.
3. Publishes: Docker images `zelytra/better-fleet-backend:{latest,vX.Y.Z}` and `zelytra/better-fleet-website:{latest,vX.Y.Z}`, the **Tauri desktop app** to GitHub Releases, and commits the version bump back to `master`.

A `dry_run` input builds and tests everything but publishes nothing.

> ⚠️ Publishing the image is **not** deploying it. The production host still has to `docker compose pull backend && docker compose up -d backend` to run the new image. Ship the **backend before** the desktop clients when a change spans both.

The version files kept in sync by the tag:
- `webapp/package.json`
- `webapp/src-tauri/Cargo.toml`
- `webapp/src-tauri/tauri.conf.json`
- `backend/src/main/resources/application.properties`
- `website/package.json`
