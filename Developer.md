# Developer Guide

How to run BetterFleet locally and contribute. See [Architecture](Architecture) for how the pieces fit together.

## Repository layout

The project has four parts:

| Directory | Stack | What it is |
|---|---|---|
| `backend/` | Quarkus (Java 17) | REST API + WebSocket session server |
| `webapp/` | Tauri v2 + Vite + Vue 3 | the **desktop client** (Rust core under `webapp/src-tauri/`) |
| `website/` | Vite + Vue 3 | the public marketing site (betterfleet.fr) |
| `deployment/` | Docker Compose, Keycloak, Helm | local services + self-host reference ([Deployment](Deployment)) |

## Prerequisites
- **Java 17** + Maven
- **Node 20** + npm
- **Rust** (stable toolchain) — only needed to build/run the desktop client
- **Docker** + Docker Compose — for Keycloak + Postgres in dev
- **Windows or Linux** to run the desktop client. Server detection uses raw sockets, so on Linux it needs the `CAP_NET_RAW` capability in dev (see [Linux desktop client](#linux-desktop-client))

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

## Tauri gotchas

- **The app is on Tauri v2** (migrated for the Linux port). The config uses the v2 schema and updater signing uses the `TAURI_SIGNING_PRIVATE_KEY` / `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` env vars. Don't reintroduce v1 config shapes or the old key names.
- **`BETTERFLEET_TEST_BUILD=1`** drops the `requireAdministrator` manifest so `cargo test` / `cargo check` can spawn the test binary without an elevation prompt (otherwise Windows fails with OS error 740). It also lets the build proceed without the admin manifest the release build ships.
- `generate_context!` needs `webapp/dist` to exist at compile time, so build the frontend (or copy a `dist`) before running Rust tests standalone.

## Linux desktop client

The desktop client runs on Linux (X11, or Wayland through XWayland). One extra setup step is needed in development because server detection sniffs the game's UDP traffic through an `AF_PACKET` socket, which the kernel only allows for a process holding the `CAP_NET_RAW` capability. That same capture powers both the live server detection and the network scan in the app's **Help** tab.

After building the client at least once, grant the capability to the compiled binary:

```sh
sudo setcap cap_net_raw+ep webapp/src-tauri/target/debug/better_fleet
getcap  webapp/src-tauri/target/debug/better_fleet   # expect: ... cap_net_raw=ep
```

Then run `npm run tauri:dev` as usual.

**Re-apply it after every Rust rebuild.** The capability is attached to the binary file, so when Cargo relinks (any change under `webapp/src-tauri/`) it is dropped and has to be set again. A frontend-only change (Vue/TS) does not relink the binary, so it survives. For a bundled build the path is `target/release/better_fleet` instead.

Without the capability nothing crashes: opening the socket fails with `EPERM`, the capture logs the error and returns no flows, so detection simply reports no server and the Help-tab scan shows zero packets.

End users never run `setcap`. The production model (issue #726) keeps the application unprivileged and grants the capability to a small dedicated capture helper through the package's post-install step, so installing the `.deb` or the AUR package is all a user has to do.

## Contributing (pull requests)

1. Fork the repo and clone your fork.
2. Branch from `master`: `git checkout -b fix/short-description` (bug fixes target `master`).
3. Make focused changes with clear commit messages (Conventional Commits: `feat(...)`, `fix(...)`, `chore(...)`).
4. Add or update tests — **CI must be green** (backend, webapp, website, Rust). A red pipeline blocks the merge.
5. Open a PR against `master` and respond to review feedback.

> The repo allows **squash/rebase merges only** — merge commits are rejected.
