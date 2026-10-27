# Deployment

Self-host the full BetterFleet stack, or run only the backend behind your own reverse proxy. The reference deployment lives in [`deployment/`](https://github.com/zelytra/BetterFleet/tree/master/deployment).

## The stack

`deployment/docker-compose.yml` brings up six services. Every port is bound to **`127.0.0.1`** only: the reverse proxy is the one public entry point.

| Service | Image | Host port | Role |
|---|---|---|---|
| `backend` | `zelytra/better-fleet-backend:latest` | `2601 → 8080` | Quarkus API + WebSocket sessions |
| `frontend` | `zelytra/better-fleet-website:latest` | `2602 → 80` | the public website (its nginx sends the security headers) |
| `keycloak` | `quay.io/keycloak/keycloak:24.0` | `2604 → 8080` | authentication (OIDC) |
| `postgres-app` | `postgres:14-alpine` | `2600 → 5432` | app database |
| `postgres-auth` | `postgres:14-alpine` | `2603 → 5432` | Keycloak database |
| `backup` | `postgres:14-alpine` | none | dumps both databases on a schedule (see [Backups](#backups)) |

> The **desktop client** is not part of this stack: it is distributed through [GitHub Releases](https://github.com/zelytra/BetterFleet/releases) (Windows installer, `.deb`, `.rpm`, pacman package) and updates itself. A self-hosted client points at your backend from its settings (**Server address**).

## Prerequisites
- Docker + Docker Compose
- A domain and a reverse proxy (NGINX example below) terminating TLS
- A [proxycheck.io](https://proxycheck.io) API key (server geolocation)

## Configure

Create a `.env` next to `docker-compose.yml`:

```env
POSTGRES_USER=betterfleet
POSTGRES_PASSWORD=change-me
PUBLIC_KEYCLOAK_HOSTNAME=https://example.com/auth
PUBLIC_QUARKUS_HOSTNAME=https://example.com/api
PROXY_CHECK_API_KEY=your-proxycheck-key
KEYCLOAK_USER=admin
KEYCLOAK_PASSWORD=change-me

# Optional
GITHUB_API_TOKEN=            # raises the GitHub rate limit of the release proxy the website downloads through
DISCORD_REPORT_WEBHOOK_URL=  # pings a Discord channel when a bug report lands
BACKUP_INTERVAL_SECONDS=86400
BACKUP_RETENTION_DAYS=14

# Referenced by the (non-operational) Microsoft IdP: leave empty
MICROSOFT_CLIENT_ID=
MICROSOFT_CLIENT_SECRET=
```

## Run

```sh
cd deployment
docker compose up -d
```

Keycloak imports the `Betterfleet` realm from `deployment/keycloak/config` **only if the realm doesn't already exist** (it's a seed: later changes are made in the admin console, not the JSON). The backend `depends_on` Keycloak's health check, which waits until the realm's discovery document is actually served, so it never boots with an uninitialised tenant (#629).

## Reverse proxy (NGINX)

The reference host config is [`deployment/nginx.conf`](https://github.com/zelytra/BetterFleet/blob/master/deployment/nginx.conf): one vhost with the website on `/`, the backend on `/api` (WebSocket upgrade, long timeouts) and Keycloak on `/auth`. Start from that file rather than writing your own; two of its details were each learned from a production incident:

- **Bigger header buffers on every proxied location** (`proxy_buffer_size 16k` and friends). Keycloak's sign-in redirects carry several cookies and a JWT; past nginx's 4k default the proxy answers 502 instead of degrading, which locked a player out of sign-in (#833).
- **HSTS and `nosniff` on `/api`**, which the backend does not send itself (#914). `/` and `/auth` get theirs from the website container and from Keycloak's realm, so the proxy does not add them twice.

TLS is terminated in front of this vhost (certbot or similar); the config passes the original scheme through `X-Forwarded-Proto`.

## Authentication

Players sign in with a **BetterFleet account** registered on Keycloak (username/email + password); the seeded realm has self-registration enabled. The desktop client signs in **through the system browser** with PKCE and a loopback redirect, so the realm's `application` client must allow `http://localhost:47823/callback`, `http://localhost:47824/callback` and `http://localhost:47825/callback` as redirect URIs: the client uses the first free port of that range. The realm requires PKCE (`S256`) and has the password grant off.

> The realm also ships a **Microsoft** identity provider, but it is **not operational**: Microsoft/Xbox login is not a supported method (tracked in [#674](https://github.com/zelytra/BetterFleet/issues/674)). That's why `MICROSOFT_CLIENT_ID` / `MICROSOFT_CLIENT_SECRET` are left empty.

> **Security, before going public.** Check that the `application` client's redirect URIs and web origins are limited to your real origins and the loopback callbacks above, and turn off permanent lockout. Keep the [backups](#backups) running.

## Backups

The `backup` service `pg_dump`s **both** databases (app data and Keycloak, i.e. every account) once at start-up, then every `BACKUP_INTERVAL_SECONDS`, into `deployment/backups/`, pruning dumps older than `BACKUP_RETENTION_DAYS`. Those dumps sit on the same disk as the databases: copy the folder off the machine on a schedule. Restore steps are in [`deployment/backup/README.md`](https://github.com/zelytra/BetterFleet/blob/master/deployment/backup/README.md). A copy of the `psql-data/` directory is **not** a backup.

## Production gotchas

Real issues hit on the production box, worth checking on any host:

- **Hairpin NAT / `extra_hosts`.** If the box cannot reach its own public IP (common behind NAT), the backend's OIDC discovery to the public Keycloak URL fails and it boots broken. Map the public hostname to the internal IP via `extra_hosts` on the `backend` service. (This caused a ~6-minute outage, #655.)
- **MTU.** If the uplink MTU is below 1500 (e.g. 1420) but the Docker bridge stays at 1500, outbound TLS from containers stalls for seconds. Set the daemon/bridge MTU to match the link. Test from *inside* the container.
- **Keycloak startup.** Cold, loaded boxes can take ~15s+ before Keycloak serves the realm; the compose health check already accounts for this with a generous `start_period`.
- **Keycloak memory.** Its heap is pinned in absolute terms in the compose file: left to a percentage, it sized itself off the hypervisor's memory instead of the machine's (#711).

## Release process

Releases are driven by the **`Publish`** workflow ([`.github/workflows/release.yml`](https://github.com/zelytra/BetterFleet/blob/master/.github/workflows/release.yml)).

**To cut a release:** push a `v*` tag on `master` (e.g. `v2.4.13`), or run the workflow manually (`workflow_dispatch`) with a version.

The workflow then:
1. Resolves the version from the tag and **syncs the version files** via `set-version-from-tag.mjs`: you never hand-edit them.
2. Runs the **verify** job (backend + webapp + website builds and tests). Nothing publishes if it fails.
3. Publishes: the Docker images `zelytra/better-fleet-backend` and `zelytra/better-fleet-website` (`latest` + the version), the **desktop app** to GitHub Releases (Windows NSIS installer, `.deb`, `.rpm`, pacman package, and the updater's signed `latest.json`), then commits the version bump back to `master`.

A `dry_run` input builds and tests everything but publishes nothing.

**Pre-releases.** A tag with a pre-release suffix (`v2.5.0-rc.1`) is published as a GitHub pre-release with **nothing "latest"**: no updater `latest.json` (installed apps are not offered it), no `:latest` Docker tag, and no version bump on `master`. The pacman package is still attached. A stable tag turns all of that back on.

> ⚠️ Publishing the image is **not** deploying it. The production host still has to `docker compose pull backend && docker compose up -d backend` to run the new image. Ship the **backend before** the desktop clients when a change spans both. The backend only lets in the client versions listed in its `app.version` allowlist (plus anything newer than the newest one it lists), and tells older clients to update.

> **The Windows installer runs again on every update**, hooks included (the updater installs in passive mode). Anything added to `webapp/src-tauri/windows/hooks.nsh` must be safe to run twice. CI never builds the installer, so test installer changes on a pre-release tag in a VM before a stable one.

The version files kept in sync by the tag:
- `webapp/package.json`
- `webapp/src-tauri/Cargo.toml`
- `webapp/src-tauri/tauri.conf.json`
- `backend/src/main/resources/application.properties`
- `website/package.json`
