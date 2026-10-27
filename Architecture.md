# Architecture

How BetterFleet fits together, and how server detection actually works.

## Components

```mermaid
flowchart LR
    subgraph pc ["Player PC"]
      Game["Sea of Thieves"] -. UDP .-> Capture
      Capture["Capture<br/>Windows service / Linux helper"] --> Client
      Client["Desktop client<br/>Tauri v2 + Rust"]
      Browser["System browser"]
    end
    Client -- WebSocket --> Backend["Backend<br/>Quarkus"]
    Phone["Phone browser<br/>(console players)"] -- WebSocket --> Backend
    Website["Website<br/>Vue"] -- REST/SSE --> Backend
    Browser -- sign-in, PKCE --> Keycloak[("Keycloak")]
    Backend -- validate JWT --> Keycloak
    Backend -- geolocate server IP --> Proxy["proxycheck.io"]
    Backend --- DB[("PostgreSQL")]
```

- **Desktop client** (`webapp/`, Tauri v2): a Vue UI over a Rust core, for **Windows and Linux**. The Rust core detects your *Sea of Thieves* server; the UI runs the session, countdown and fleet display.
- **Capture** (`webapp/src-tauri/netcap/`, the `better_fleet_netcap` crate): the only privileged part. On Windows it runs inside the **BetterFleet Capture** service (LocalSystem), which the app reaches over a named pipe; on Linux inside the tiny `betterfleet-netcap` helper, which holds `CAP_NET_RAW`. The app itself runs unprivileged on both. See [Server Detection](Server-Detection#32-the-capture-socket).
- **Backend** (`backend/`, Quarkus): REST API + a WebSocket server that hosts live sessions and groups players by the server they report.
- **Website** (`website/`, Vue): the public site at betterfleet.fr, its statistics dashboard, and the mobile lobby console players join from.
- **Keycloak**: authentication (self-registered BetterFleet accounts).
- **PostgreSQL**: one database for the app, one for Keycloak.

## Authentication

The desktop client signs in **through the system browser** (the RFC 8252 way): it opens the Keycloak sign-in page there, receives the answer on a local loopback port (the first free one of 47823 to 47825) with **PKCE**, and exchanges the code for tokens itself. It asks for `offline_access`, so the refresh token is kept and the player stays signed in across restarts; a refresh that fails only because Keycloak is unreachable never signs the player out. Players **register a BetterFleet account** (username/email + password) on that page.

The website needs no account: the statistics are public, and console players join a session from their phone with its code. The backend is an OIDC resource server: it validates the JWT on the WebSocket register and on the few authenticated REST calls.

## Sessions & fleets

A **session** is a live group hosted over a WebSocket. The client registers (`socket/register`) then opens the socket and exchanges typed messages — `CONNECT`, `JOIN_SERVER` / `LEAVE_SERVER`, `RUN_COUNTDOWN`, `SET_VISIBILITY`, `RENAME_SESSION`, `KEEP_ALIVE`, and an `UPDATE` broadcast that carries the whole fleet state back to every client.

Inside a session, the backend keeps a **Fleet**: the list of players and a map of **servers**. When a player reports the server they're on, the backend resolves it to a shared `SotServer` (keyed by a hash of its identity) and adds the player to it — so everyone who landed on the same server appears grouped under one card. The server's location flag comes from geolocating its IP via proxycheck.io (resolved off the event loop, so a slow lookup never blocks the session).

**Public sessions** (2.0) are exposed through a REST list + Server-Sent Events stream, so the browser updates live as sessions come and go. Sessions are **private by default**; the master toggles visibility.

## Server detection

This is the heart of BetterFleet, and the trickiest part.

The Rust core finds the `SoTGame.exe` process (on Linux, every Proton task of it plus `wineserver`), lists the UDP ports it owns, and has the capture component sniff them: a promiscuous **raw socket** on Windows, an `AF_PACKET` socket on Linux. That capture is the privileged step, which is why it lives in the service or the helper rather than in the app. It only ever looks at **flow metadata**: which remote `ip:port` each packet goes to and how many packets/bytes flow. It never reads packet contents and never touches the game process, so it stays clear of anti-cheat.

While you're in a world, two flows sit in the *Sea of Thieves* server port range (30000–40000):

| Flow | Volume | What it is |
|---|---|---|
| **Busy** | ~1000 packets / window | the Azure **game host** — but its IP is **reused across different servers**, so it can't tell two servers apart |
| **Sparse** | a handful of packets | the **per-server session coordinator** — its `ip:port` is **unique per world instance** and **shared by everyone on that server** (across ships) |

So the server identity is the **sparse session flow's `ip:port`**, not the busy host IP. Because the sparse flow is only a few packets spread over the whole session, the client **accumulates capture windows** until it can lock onto it, then reports `{ status, ip, port }` to the backend. Once locked, the identity is held for the whole game: a quiet moment from the host only moves the player back to the menu status, and only the game closing or a genuinely new game socket forgets it. The backend hashes `ip:port` and groups every player reporting the same value into one server card.

This design fixes two opposite failures from the earlier heuristics:
- **False split** — one crew shown as several servers (each client gets its own port on the busy host).
- **False merge** — different servers collapsed into one (they share a busy Azure host IP).

The history and ground-truth captures live in issue **[#364](https://github.com/zelytra/BetterFleet/issues/364)**; the code is in `webapp/src-tauri/src/fetch_informations.rs` and `diagnostics.rs`, with the identity hash in the backend's `SotServer`.

> **[Server Detection](Server-Detection)** walks the whole thing at implementation level — the raw socket, the ranking heuristics and their measured thresholds, the per-game accumulator and its state machine, and every failure mode the design defends against.
