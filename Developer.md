# Developer Guide

How to run BetterFleet locally and contribute. See [Architecture](Architecture) for how the pieces fit together.

## Repository layout

The project has four parts:

| Directory | Stack | What it is |
|---|---|---|
| `backend/` | Quarkus (Java 17) | REST API + WebSocket session server |
| `webapp/` | Tauri v1 + Vite + Vue 3 | the **desktop client** (Rust core under `webapp/src-tauri/`) |
| `website/` | Vite + Vue 3 | the public marketing site (betterfleet.fr) |
| `deployment/` | Docker Compose, Keycloak, Helm | local services + self-host reference ([Deployment](Deployment)) |

## Prerequisites
- **Java 17** + Maven
- **Node 20** + npm
- **Rust** (stable toolchain) — only needed to build/run the desktop client
- **Docker** + Docker Compose — for Keycloak + Postgres in dev
- **Windows** to run the desktop client itself: server detection uses raw sockets and the app is Windows-only today (Linux porting is tracked in #350)

## Run in dev mode

1. **Services** (Keycloak + Postgres):
   ```sh
   cd deployment/dev && docker compose up -d
   ```
2. **Backend** (Quarkus live-reload on `:8080`):
   ```sh
   cd backend && mvn quarkus:dev
   ```
3. **Desktop client** (Tauri + Vite):
   ```sh
   cd webapp && npm install && npm run tauri:dev
   ```
4. **Website** (optional, Vite on `:5173`):
   ```sh
   cd website && npm install && npm run dev
   ```

## Tests

| Part | Command | Notes |
|---|---|---|
| Backend | `cd backend && mvn test` | JUnit + real Quarkus WebSocket integration tests |
| Webapp (front) | `cd webapp && npm run test` | Vitest |
| Webapp (Rust) | `cd webapp/src-tauri && cargo test` | set `BETTERFLEET_TEST_BUILD=1` (see below) |
| Website | `cd website && npm run test` | Vitest |

Lint & format live under `npm run lint:check` / `npm run prettier:check` in `webapp` and `website`. CI runs all of these plus the Rust unit tests and a Tauri build.

## Tauri v1 gotchas

- **Keep the `tauri*` crates on v1** and `tauri-action` pinned to `@v0`. A bump to Tauri v2 assumptions breaks the build with a cryptic `devPath` / bundle-identifier error.
- **`BETTERFLEET_TEST_BUILD=1`** drops the `requireAdministrator` manifest so `cargo test` can spawn the test binary without an elevation prompt (otherwise Windows fails with OS error 740). It also lets the build proceed without the admin manifest that the release build ships.
- `generate_context!` needs `webapp/dist` to exist at compile time — build the frontend (or copy a `dist`) before running Rust tests standalone.

## Contributing (pull requests)

1. Fork the repo and clone your fork.
2. Branch from `master`: `git checkout -b fix/short-description` (bug fixes target `master`).
3. Make focused changes with clear commit messages (Conventional Commits: `feat(...)`, `fix(...)`, `chore(...)`).
4. Add or update tests — **CI must be green** (backend, webapp, website, Rust). A red pipeline blocks the merge.
5. Open a PR against `master` and respond to review feedback.

> The repo allows **squash/rebase merges only** — merge commits are rejected.
