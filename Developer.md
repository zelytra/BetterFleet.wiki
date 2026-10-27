# Developer Guide

How to run BetterFleet locally and contribute. See [Architecture](Architecture) for how the pieces fit together.

The repository carries its own, more detailed references, kept in sync with the code:
**[`CONTRIBUTING.md`](https://github.com/zelytra/BetterFleet/blob/master/CONTRIBUTING.md)** (how changes are made and checked) and **[`CLAUDE.md`](https://github.com/zelytra/BetterFleet/blob/master/CLAUDE.md) + [`.claude/docs/`](https://github.com/zelytra/BetterFleet/tree/master/.claude/docs)** (architecture, per-module guides, known traps, step-by-step recipes; written for humans and AI agents alike).

## Repository layout

| Directory | Stack | What it is |
|---|---|---|
| `backend/` | Quarkus (Java 17) | REST API + WebSocket session server |
| `webapp/` | Tauri v2 + Vite + Vue 3 | the **desktop client** (Rust core under `webapp/src-tauri/`, capture crate under `webapp/src-tauri/netcap/`) |
| `website/` | Vite + Vue 3 | the public site (betterfleet.fr), statistics and mobile lobby |
| `deployment/` | Docker Compose, Keycloak, Helm, nginx | local services + self-host reference ([Deployment](Deployment)) |

## Prerequisites
- **Java 17** (Maven comes with the `./mvnw` wrapper)
- **Node 20** + npm (what CI uses)
- **Rust** (stable): only needed to build or run the desktop client
  - **Windows**: the **MSVC** toolchain (`rustup toolchain install stable-x86_64-pc-windows-msvc`) and **Visual Studio Build Tools** with the *Desktop development with C++* workload, which brings the MSVC linker and the Windows SDK. The GNU toolchains do not build the app.
  - **Linux**: the Tauri v2 system dependencies (WebKitGTK and friends).
- **Docker** + Docker Compose: Keycloak + Postgres in dev

## Run in dev mode

1. **Services** (Keycloak + Postgres only):
   ```sh
   docker compose -f deployment/dev/docker-compose.yml up -d
   ```
2. **Backend** (Quarkus live reload on `:8080`):
   ```sh
   cd backend && ./mvnw compile quarkus:dev
   ```
3. **Desktop client** (Tauri; it starts its own Vite server on `:5173`):
   ```sh
   cd webapp && npm install && npm run tauri:dev
   ```
4. **Website** (optional, Vite on `:5174`):
   ```sh
   cd website && npm install && npm run dev
   ```

> **Public sessions look like they poll in dev: they do.** The app's origin is `https://tauri.localhost` while the dev backend is plain `http`, so the browser blocks the live stream (mixed content) and the client falls back to polling every 5 s. Production is HTTPS end to end and streams.

## Tests

| Part | Command | Notes |
|---|---|---|
| Backend | `cd backend && ./mvnw test` | JUnit + real Quarkus WebSocket tests, on an in-memory H2 database: no containers needed |
| Webapp (front) | `cd webapp && npm run test` | Vitest |
| Webapp (Rust) | `cd webapp/src-tauri && cargo test` | run `npm run build` in `webapp/` first: the crate embeds the built frontend |
| Website | `cd website && npm run test` | Vitest |

`npm run build` (it runs `vue-tsc`) is the real type check. Lint & format are `npm run lint:check` / `npm run prettier:check` in `webapp` and `website`. CI runs all of these, only for the modules a pull request touches, plus a Tauri build on Windows and Ubuntu.

## Tauri notes

- **The app is on Tauri v2** (2.12 since 2.4.12). The config uses the v2 schema and updater signing uses the `TAURI_SIGNING_PRIVATE_KEY` / `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` env vars. Don't reintroduce v1 config shapes or the old key names.
- **Keep the crates and the `@tauri-apps/*` npm packages on the same minor version**: the Tauri CLI checks it at build time.
- `cargo test` and `cargo check` need no special environment any more: the `requireAdministrator` manifest (and its `BETTERFLEET_TEST_BUILD` escape hatch) went away in 2.4.0.

## Windows: the capture service

On Windows the app runs as a normal user and asks the **BetterFleet Capture** service (`betterfleet-capture-service.exe`) for captures over a named pipe. The installer registers it; `build.rs` builds and stages its exe on every Windows build, so nothing has to be done by hand to compile.

In development the service is usually not installed, so the app shows the "server detection is offline" banner. To capture anyway, either install a release build once (the service then answers any matching app version), or run `npm run tauri:dev` from an **elevated** terminal: an app running as administrator falls back to capturing in-process.

## Linux: the capture helper

The desktop client runs on Linux (X11, or Wayland through XWayland). Server detection sniffs the game's UDP traffic through an `AF_PACKET` socket, which the kernel only allows for a process holding the `CAP_NET_RAW` capability. To keep the GUI unprivileged, that capture runs in a small dedicated helper, `betterfleet-netcap`, and only the helper holds the capability. The same capture powers both the live server detection and the diagnostic capture.

### In development it is automatic

`npm run tauri:dev` builds the helper and grants it the capability on every start (via `webapp/scripts/netcap-dev.mjs`), so there is nothing to link by hand. Doing it each start is what keeps it working, since the capability does not survive a Cargo relink. The step runs `sudo setcap`, so the first launch asks for your password (or fingerprint).

To skip that prompt, add a NOPASSWD sudoers rule scoped to just this command (run it from the repository root so `$PWD` resolves correctly):

```sh
echo "$USER ALL=(root) NOPASSWD: $(command -v setcap) cap_net_raw+ep $PWD/webapp/src-tauri/target/debug/betterfleet-netcap" | sudo tee /etc/sudoers.d/betterfleet-netcap >/dev/null
sudo chmod 440 /etc/sudoers.d/betterfleet-netcap
sudo visudo -cf /etc/sudoers.d/betterfleet-netcap   # must print: parsed OK
```

The GUI binary (`better_fleet`) is never granted the capability. If the setcap step fails nothing crashes: the app falls back to an in-process capture, and if that also lacks the capability the socket fails with `EPERM`, so detection just reports no server. You can grant it by hand at any time:

```sh
sudo setcap cap_net_raw+ep webapp/src-tauri/target/debug/betterfleet-netcap
getcap  webapp/src-tauri/target/debug/betterfleet-netcap   # expect: ... cap_net_raw=ep
```

### End users

End users never run `setcap`. The `.deb` and `.rpm` ship the helper at `/usr/bin/betterfleet-netcap` and grant it the capability from their shared post-install script (`webapp/src-tauri/deb/postinst.sh`); the pacman package does the same from its `.install` scriptlet. There is no AppImage: it runs from a read-only image, so the helper could never hold the capability.

## Contributing (pull requests)

The full guide is **[`CONTRIBUTING.md`](https://github.com/zelytra/BetterFleet/blob/master/CONTRIBUTING.md)**. In short:

1. Fork the repo and branch from `master`: `feat/<slug>-<issue>` or `fix/<slug>`, one concern per branch.
2. Conventional commit subjects (`feat(scope): ...`, `fix(scope): ...`) with a body that explains why.
3. A bug fix comes with a test that fails without it; a visible change is looked at, not just type-checked.
4. Open the PR against `master` with the template filled in. **CI must be green**.
5. PRs are **squash-merged** by a maintainer.

Translations go through [Crowdin](https://translate.betterfleet.fr), not pull requests: only `webapp/src/assets/locales/source.json` (English) is edited by hand. Security issues go through the [security policy](https://github.com/zelytra/BetterFleet/security/policy), never a public issue.
