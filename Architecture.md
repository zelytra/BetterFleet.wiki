# Architecture

How BetterFleet fits together, and how server detection actually works.

## Components

```mermaid
flowchart LR
    subgraph pc ["Player PC"]
      Game["Sea of Thieves"] -. UDP .-> Client
      Client["Desktop client<br/>Tauri + Rust"]
    end
    Client -- WebSocket --> Backend["Backend<br/>Quarkus"]
    Website["Website<br/>Vue"] -- REST/SSE --> Backend
    Client -- OIDC --> Keycloak[("Keycloak")]
    Website -- OIDC --> Keycloak
    Backend -- validate JWT --> Keycloak
    Backend -- geolocate server IP --> Proxy["proxycheck.io"]
    Backend --- DB[("PostgreSQL")]
```

- **Desktop client** (`webapp/`, Tauri v1) — a Vue UI over a Rust core. The Rust core detects your *Sea of Thieves* server; the UI runs the session, countdown and fleet display. Windows-only (raw sockets).
- **Backend** (`backend/`, Quarkus) — REST API + a WebSocket server that hosts live sessions and groups players by the server they report.
- **Website** (`website/`, Vue) — the public site at betterfleet.fr.
- **Keycloak** — authentication (self-registered BetterFleet accounts).
- **PostgreSQL** — one database for the app, one for Keycloak.

## Authentication

Both the client and website authenticate through **Keycloak** (`keycloak-js`). Players **register a BetterFleet account** (username/email + password) and sign in with it. The backend is an OIDC resource server: it validates the JWT on the WebSocket register and REST calls.

## Sessions & fleets

A **session** is a live group hosted over a WebSocket. The client registers (`socket/register`) then opens the socket and exchanges typed messages — `CONNECT`, `JOIN_SERVER` / `LEAVE_SERVER`, `RUN_COUNTDOWN`, `SET_VISIBILITY`, `RENAME_SESSION`, `KEEP_ALIVE`, and an `UPDATE` broadcast that carries the whole fleet state back to every client.

Inside a session, the backend keeps a **Fleet**: the list of players and a map of **servers**. When a player reports the server they're on, the backend resolves it to a shared `SotServer` (keyed by a hash of its identity) and adds the player to it — so everyone who landed on the same server appears grouped under one card. The server's location flag comes from geolocating its IP via proxycheck.io (resolved off the event loop, so a slow lookup never blocks the session).

**Public sessions** (2.0) are exposed through a REST list + Server-Sent Events stream, so the browser updates live as sessions come and go. Sessions are **private by default**; the master toggles visibility.

## Server detection

This is the heart of BetterFleet, and the trickiest part.

The Rust core finds the `SoTGame.exe` process, lists the UDP ports it owns, and sniffs them with a **raw socket** (promiscuous mode — hence the admin requirement). It only ever looks at **flow metadata**: which remote `ip:port` each packet goes to and how many packets/bytes flow. It never reads packet contents and never touches the game process — so it stays clear of anti-cheat.

While you're in a world, two flows sit in the *Sea of Thieves* server port range (30000–40000):

| Flow | Volume | What it is |
|---|---|---|
| **Busy** | ~1000 packets / window | the Azure **game host** — but its IP is **reused across different servers**, so it can't tell two servers apart |
| **Sparse** | a handful of packets | the **per-server session coordinator** — its `ip:port` is **unique per world instance** and **shared by everyone on that server** (across ships) |

So the server identity is the **sparse session flow's `ip:port`**, not the busy host IP. Because the sparse flow is only a few packets spread over the whole session, the client **accumulates capture windows** until it can lock onto it, then reports `{ status, ip, port }` to the backend. The backend hashes `ip:port` and groups every player reporting the same value into one server card.

This design fixes two opposite failures from the earlier heuristics:
- **False split** — one crew shown as several servers (each client gets its own port on the busy host).
- **False merge** — different servers collapsed into one (they share a busy Azure host IP).

The history and ground-truth captures live in issue **[#364](https://github.com/zelytra/BetterFleet/issues/364)**; the code is in `webapp/src-tauri/src/fetch_informations.rs` and `diagnostics.rs`, with the identity hash in the backend's `SotServer`.

> **[Server Detection](Server-Detection)** walks the whole thing at implementation level — the raw socket, the ranking heuristics and their measured thresholds, the per-game accumulator and its state machine, and every failure mode the design defends against.
