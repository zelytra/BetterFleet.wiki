# Server Detection — implementation reference

How BetterFleet works out **which *Sea of Thieves* server a player is on**, from the raw UDP packet
on the wire to the server card in the lobby.

This is the implementation-level walkthrough. For the one-page summary of the same subject, see
**[Architecture § Server detection](Architecture#server-detection)**.

**Source of truth:** `webapp/src-tauri/src/fetch_informations.rs`, `webapp/src-tauri/src/diagnostics.rs`,
`webapp/src/objects/fleet/GameSync.ts`, `backend/src/main/java/fr/zelytra/session/`.

---

## 1. The problem

*Sea of Thieves* exposes no "which server am I on" API. The only signal available from outside the
game is its **network traffic**. BetterFleet reads only flow **metadata** — remote `ip:port` and
packet/byte counts — never packet contents, and never touches the game process.

Two properties of SoT's networking make this hard, both learned in production:

1. **Steam Datagram Relay opens 25+ UDP sockets.** There is no single obvious "server connection" to
   read; the flows have to be ranked.
2. **Azure host IPs are reused across different servers.** This is the core of issue
   [#364](https://github.com/zelytra/BetterFleet/issues/364): several distinct servers were observed
   on the same `51.103.72.36`. The busy gameplay flow — the intuitive candidate — is a **per-client**
   connection to a **shared** host, so it fundamentally cannot tell two servers apart.

### The key insight

Two different flows are used, with two disjoint roles:

| Flow | Volume | Role | Function |
|---|---|---|---|
| **Host** | ~50–90 pkts/s | *"Am I in a game?"* — liveness | `pick_server_flow` |
| **Session coordinator** | ~1 pkt / 2.5–5 s | *"Which server?"* — identity | `pick_session_flow` |

Conflating them **was** bug #364.

What makes the coordinator usable as an identity: its `ip:port` is **identical for everyone on one
world instance** (measured: four players on different ships, one server, all on
`20.33.49.115:31260`) and **differs between servers**, even when they share an Azure host IP.

---

## 2. Pipeline overview

```mermaid
flowchart TD
    A["SoTGame.exe"] --> B["find_pid_of()"]
    B --> C["get_udp_connections(pid)<br/>netstat2"]
    C --> D["create_raw_socket()<br/>SIO_RCVALL promiscuous"]
    D --> E["capture_flows(ports, 2s)"]
    E --> F["parse_game_flow()<br/>etherparse to FlowStat"]
    F --> G{"pick_server_flow<br/>>= 25 pkts"}
    G -- "none" --> H["MainMenu<br/>after 12s grace"]
    G -- "host found" --> I["merge_flows()<br/>per-game accumulator"]
    I --> J["pick_session_flow<br/>sparse + bidirectional"]
    J --> K["update_session_lock()"]
    K --> L["Api { server_ip, server_port, status }"]
    L --> M["webapp poll 400ms<br/>syncGameState()"]
    M --> N["WebSocket JOIN_SERVER"]
    N --> O["backend: SHA-256(ip:port)"]
    O --> P["server card + async geolocation"]
```

---

## 3. Layer 1 — Native capture (Rust)

The two platforms locate the game and open the capture socket differently. The rest of the pipeline (flow aggregation and everything above it) is shared.

### 3.1 Finding the game and its sockets

**Windows.** The process is literally `SoTGame.exe`, matched by name, and it owns its own sockets. The candidate ports are that PID's UDP local ports, read via `netstat2` and deduplicated:

```rust
let pids  = find_pid_of("SoTGame.exe");   // sysinfo, by process name
let ports = get_udp_connections(pid);     // netstat2: that PID's UDP local ports
```

**Linux (Proton).** The Windows game runs under Wine, so its `comm` is `CrBrowserMain` / `GameThread` and its `exe` is the Wine loader; only the **command line** carries `.../SotGame.exe`. It is matched on `cmd()`, excluding the Unreal CEF helper subprocesses:

```rust
joined.contains("sotgame.exe")
    && !joined.contains("unrealcefsubprocess")
    && !joined.contains("--type=")        // cmd_is_sot_game()
```

Two Proton specifics shape the candidate port list:

- **Many task PIDs.** The game exposes ~100 task PIDs that all share the `SotGame.exe` command line, and only one owns the UDP sockets; which one varies from read to read. So the candidate ports are the **union** of the UDP ports of *every* matching task PID, from a single socket-table scan (`udp_ports_owned_by`). Taking one PID made the set flap between the real ports and empty (slow lock, false "left the game").
- **The wineserver.** Some of the game's sockets are attributed to its `wineserver`, so its ports are unioned in too. The wineserver is the process named `wineserver` sharing the game's parent in the Proton tree (`reaper > srt-bwrap > pv-adverb > { game, wineserver, ... }`), with a closest-shared-ancestor fallback (`resolve_wineserver`).

### 3.2 The capture socket

Both platforms open a promiscuous capture and feed the **same** decoder and aggregator (`parse_game_flow` + `FlowAggregator`, in the `better_fleet_netcap` crate). The socket mechanism and its privilege requirement differ.

**Windows.** A **RAW** socket put in promiscuous mode with the `SIO_RCVALL` ioctl:

```rust
let socket = Socket::new(domain, Type::RAW, Some(Protocol::UDP))?;
socket.set_nonblocking(true)?;
socket.bind(&sock_addr)?;
// then: WSAIoctl(fd, SIO_RCVALL /* 0x98000001 */, &1u32, ...)   // create_raw_socket
```

> **Two user-visible constraints come from this.** Windows requires **administrator elevation** to open a promiscuous raw socket (hence the app running as admin), and that same signature (a packet sniffer) occasionally trips heuristic **antivirus** alerts.

**Linux.** An **`AF_PACKET` / `SOCK_DGRAM`** socket, which the kernel only allows for a process holding the `CAP_NET_RAW` capability:

```rust
Socket::new(Domain::PACKET, Type::DGRAM, Some(protocol /* ETH_P_ALL */))?   // capture_af_packet
```

To avoid granting that capability to the whole Tauri/webkit GUI, the capture runs in a **small, privilege-separated helper**, `betterfleet-netcap`: the app spawns it with the candidate ports, it captures for the window, prints the ranked flows as JSON, and exits. **Only the helper holds `CAP_NET_RAW`; the GUI stays unprivileged.** The `.deb` and AUR packages grant the capability to the helper at install, and in dev `npm run tauri:dev` setcaps it (see [Developer > Linux desktop client](Developer#linux-desktop-client)). If the helper is missing, the app falls back to an in-process capture.

Unlike the Windows per-interface fan-out, one `AF_PACKET` socket sees **every interface at once**, and `SOCK_DGRAM` makes the kernel **strip the link-layer header**, so each datagram arrives network-layer-first, which is exactly what `parse_game_flow` expects. No administrator elevation, and no antivirus surface.

### 3.3 Capture window and flow aggregation

The interface carrying game traffic is unknown, so on **Windows** `capture_flows` resolves every local
IP and runs **one sniffer per interface**, all feeding a shared `Arc<Mutex<FlowAggregator>>`; on
**Linux** the helper's single `AF_PACKET` socket already covers every interface (see 3.2). Both then
aggregate identically:

```rust
pub async fn capture_flows(game_ports: Vec<u16>, window: Duration) -> Vec<FlowStat>
```
`diagnostics.rs:192–222`, `sniff_interface` at `:150–187`

Each raw IP packet is decoded with `etherparse`; direction comes from which side owns a game port:

```rust
if game_ports.contains(&source_port) {
    Some((source_port, destination_ip, destination_port, false)) // outbound
} else if game_ports.contains(&destination_port) {
    Some((destination_port, source_ip, source_port, true))       // inbound
} else { None }
```
`diagnostics.rs:118–146` (`parse_game_flow`)

Packets aggregate into **flows**, keyed by `(local_port, remote_ip, remote_port)`:

```rust
pub struct FlowStat {
    pub local_port: u16,
    pub remote_ip: String,
    pub remote_port: u16,
    pub packets: u32,
    pub bytes: u64,
    pub inbound: u32,               // directional counters
    pub outbound: u32,
    pub plausible_sot_port: bool,   // remote port in 30000..40000
    pub first_seen_ms: u64,
    pub last_seen_ms: u64,
}
```
`diagnostics.rs:21–34`, `is_plausible_sot_port` at `fetch_informations.rs:29–31`

Sorting is **fully deterministic** — packets, then bytes, then local port — so no downstream decision
ever depends on `HashMap` iteration order (`diagnostics.rs:104–113`).

---

## 4. Layer 2 — The two-flow heuristic

### 4.1 Host flow — liveness

```rust
pub fn pick_server_flow(flows: &[FlowStat], min_packets: u32) -> Option<&FlowStat> {
    flows.iter()
        .filter(|f| f.plausible_sot_port && f.packets >= min_packets)
        .max_by(|a, b| a.packets.cmp(&b.packets).then(a.bytes.cmp(&b.bytes)))
}
```
`diagnostics.rs:230–235`

Its presence **is** the "in a game" signal. Its IP is never published as an identity.

### 4.2 Session coordinator — identity

Four cumulative filters isolate the coordinator:

```rust
pub fn pick_session_flow(flows: &[FlowStat], min_packets: u32) -> Option<&FlowStat> {
    let host = pick_server_flow(flows, 1);              // the host, to exclude
    flows.iter()
        .filter(|f| {
            f.plausible_sot_port
                && f.packets >= min_packets                      // (1) noise floor
                && f.inbound > 0 && f.outbound > 0               // (2) bidirectional
                && host.map_or(true, |h| !std::ptr::eq(*f, h))   // (3) not the host itself
                && host.map_or(true, |h| f.packets.saturating_mul(4) <= h.packets)  // (4) sparse
        })
        .max_by(/* packets, bytes, local_port, remote_ip, remote_port */)
}
```
`diagnostics.rs:253–286`

Each filter pays a specific debt:

- **(2) Bidirectional** — a real coordinator always answers; a one-way probe does not.
- **(4) The ×4 rule** — the coordinator is *sparse by definition*. Any flow within 4× of the host's
  volume is host-class traffic (typically the **previous** server's gameplay flow, caught in a window
  straddling a server switch). The margin is large: the corpus-worst coordinator (24 pkts/20 s) is
  ~40× below the corpus-weakest host (941 pkts/20 s).
- **Full tie-break** — coordinator packets are fixed size (76 bytes × packets across the whole
  corpus) and its local socket persists across servers, so `(packets, bytes, local_port)` can
  genuinely tie. The ordering ends on `remote_ip` and `remote_port` so a locked identity can never
  become nondeterministic.

---

## 5. Layer 3 — Accumulator and state machine

A 2 s window is not enough: the coordinator can deliver **one packet every ~5 s** (live capture:
4 packets in 20 s). The loop therefore accumulates windows **per game**, with four state variables:

| State | Type | Role |
|---|---|---|
| `game_flows` | `HashMap<key, FlowStat>` | Flow accumulator for the current game |
| `game_connection` | `Option<(String, u16)>` | Connection identity: **(host IP, LOCAL port)** |
| `locked_session` | `Option<(u16, String, u16)>` | Locked coordinator endpoint = published identity |
| `quarantine` | `HashSet<key>` | Flow keys of the **previous** game, to ignore |

`fetch_informations.rs:139–160`

### 5.1 Why the local port identifies the game

Comparing **host IPs** to detect a new game is not enough: consecutive servers very often share one
Azure IP. But the game opens a **fresh socket per server** — so a new *local port* means a new game,
even on an identical host IP. Without this, the previous game's coordinator (which had the whole
session to accumulate) outweighs the new one forever: stale identity, two split players still shown
under one shared card.

### 5.2 The quarantine

The window that *reveals* a server switch was captured while the old socket was still open, so it
carries the old host's teardown and the old coordinator's stragglers. Merged unfiltered, they would
re-seed the freshly cleared accumulator:

```rust
quarantine = game_flows.keys().cloned().collect();
game_flows.clear();
locked_session = None;
game_connection = Some(connection);
// ... then on every window:
let clean_window = drop_quarantined(&window_flows, &quarantine);
crate::diagnostics::merge_flows(&mut game_flows, &clean_window);
```
`fetch_informations.rs:263–272`, `drop_quarantined` at `:119–128`, `merge_flows` at `diagnostics.rs:293–306`

### 5.3 The sticky lock

Once chosen, the identity only moves if a rival accumulates **at least twice** the packets — a real
early mispick being corrected — never on ranking noise:

```rust
if locked_packets == 0 || candidate.packets >= locked_packets.saturating_mul(2) {
    // relock
} else {
    Some(lock)   // keep it
}
```
`fetch_informations.rs:76–114` (`update_session_lock`)

A window with no candidate **keeps** the lock: the coordinator duty-cycles, and identity is not a
liveness signal — the host flow is.

### 5.4 States

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Started : process found
    Started --> MainMenu : UDP ports, no host flow
    MainMenu --> InGame_resolving : host flow >= 25 pkts
    InGame_resolving --> InGame_locked : coordinator locked
    InGame_locked --> InGame_resolving : new connection (quarantine + reset)
    InGame_locked --> MainMenu : host silent > 12s
    InGame_resolving --> MainMenu : host silent > 12s
    InGame_locked --> Closed : process gone
    MainMenu --> Closed : process gone
```

> **Central invariant.** Until the coordinator resolves, the app publishes `InGame` with an **empty
> IP** — never the host's. The engine would rather show **no server** than a possibly wrong one,
> because a false positive would group two different crews onto one card.

### 5.5 Two loop subtleties

- **Host-silent windows still count.** Under the 12 s grace the window is merged anyway: the
  coordinator drips a packet every 2.5–5 s and the host is known to gap — discarding those windows
  would throw away exactly the packets the identity is waiting for. If the lock completes during a
  gap, the identity is published immediately (`fetch_informations.rs:334–362`).
- **An empty socket table mid-game does not regress the state.** `get_udp_connections` also returns
  an empty list **on error**; regressing to `Started` would make the player leave and rejoin the
  server — a fleet-visible flap from one failed netstat call. `InGame` is held and the 12 s grace
  decides (`fetch_informations.rs:193–230`).

---

## 6. Layer 4 — Client-side sync

The frontend polls the native state **every 400 ms** and feeds a pure sync function:

```ts
setInterval(() => {
  invoke("get_game_object").then((response: any) => {
    const rustSotServer: RustSotServer = {
      status: Utils.parseRustPlayerStatus(response.status),
      ip: response.ip,
      port: response.port,
    };
    syncGameState(rustSotServer, UserStore.player, UserStore.player.fleet);
  });
}, 400);
```
`FleetMenuNavigator.vue:37–53`, command `get_game_object` at `main.rs:367`

`syncGameState` encodes four invariants (`GameSync.ts:14–75`):

1. The server is (re)joined on first detection **and** whenever `ip:port` changes.
2. Switching servers **leaves the previous one first** — otherwise the player is in two servers at
   once (shown twice, lingering in the old one).
3. `InGame` + empty IP ⇒ join nothing, and leave any joined server: staying on the old card during
   the 10–60 s resolution window would show a false grouping.
4. `leaveServer()` is only called when a server is actually joined — a payload-less `LEAVE_SERVER`
   crashes the backend handler.

---

## 7. Layer 5 — Identity and grouping (backend)

### 7.1 The hash is the card

```java
String input = this.ip + ":" + this.port;
byte[] hashBytes = MessageDigest.getInstance("SHA-256")
        .digest(input.getBytes(StandardCharsets.UTF_8));
// -> first 6 hex characters
```
`SotServer.java:52–85` (`generateHash`)

The port is part of the identity: the same session IP recurs on different ports across sessions. Two
players share a card **if and only if** their coordinator `ip:port` matches.

### 7.2 Receiving and grouping

```java
SotServer resolved = manager.resolveSotServer(sotServer);   // cache-only, no I/O
manager.playerJoinSotServer(player, resolved);              // under the WRITE lock
if (resolved.getLocation().isEmpty()) {
    geoLocationResolver.resolveAndBroadcast(sotServer);     // off the event loop
}
```
`SessionSocket.java` — `handleJoinServerMessage`

`resolveSotServer` uses a global `computeIfAbsent(hash, …)` cache and returns a **copy**, so each
fleet's `connectedPlayers` stay independent. `playerJoinSotServer` inserts the server if unknown,
rejects duplicates, adds the player and broadcasts an `UPDATE`.

### 7.3 Geolocation (the flag)

Resolution goes through proxycheck.io **off the lock and off the event loop** — the call routinely
takes seconds or times out. Location and country code are broadcast when they land.

> The flag shown is the **server's datacenter** region, not the players': a European crew on a US
> host shows a US flag. Not a bug.

---

## 8. Constants

| Constant | Value | Measured justification |
|---|---|---|
| `CAPTURE_WINDOW_MS` | 2000 | Coordinator may give one packet per ~5 s; short window + high duty cycle to not miss it |
| `MIN_SERVER_PACKETS` | 25 | Host pushes 50–90 pkts/s (corpus-worst 94/window); coordinator peaks at 5–6. Far from both |
| `MIN_SESSION_PACKETS` | 3 | *Accumulated* floor, deliberately low: only rejects one-off stray packets |
| `SERVER_LOST_GRACE_SECS` | 12 | Absorbs host traffic gaps without flapping the server card |
| `is_plausible_sot_port` | 30000–39999 | Observed SoT game-server port range |
| host/coordinator ratio | ×4 | ~10× margin: worst coordinator 24 pkts/20 s vs weakest host 941 pkts/20 s |
| relock threshold | ×2 | Corrects a real early mispick without yielding to ranking noise |
| frontend poll | 400 ms | UI responsiveness; native state refreshes every 1–5 s anyway |

`dynamic_sleep_ms` adapts cadence to state: 5 s (closed), 3 s (started / in game), 500 ms (main
menu), plus a 1 s in-game / 400 ms otherwise gap between windows
(`fetch_informations.rs:34–66`, `:374–379`).

---

## 9. Failure modes handled

| Symptom | Root cause | Countermeasure |
|---|---|---|
| Different crews merged onto one card | Hashing the Azure host IP, reused across servers (#364) | Identity = coordinator flow, never the host |
| One crew split across cards | Identity taken from a per-client `ip:port` | The coordinator is shared by the whole world instance |
| Stale identity after a server switch | Reset keyed on host IP alone | Connection key = (host IP, **local port**) |
| Old server re-locked right after a switch | Straddling window carrying the old game's tail | Quarantine of the previous game's flow keys |
| Server card flapping | Host traffic gaps / ranking noise | 12 s grace + sticky lock (×2) |
| Player in two servers at once | Join before leave | `leaveServer()` first in `syncGameState` |
| Flap on one failed netstat call | Empty list is indistinguishable from an error | Hold `InGame`, let the grace decide |
| Wrong server during resolution | Publishing the host by default | Empty IP published until resolved |

---

## 10. Testing and reproducibility

All decision logic is **pure and unit-tested**: `is_plausible_sot_port`, `pick_server_flow`,
`pick_session_flow`, `merge_flows`, `update_session_lock` and `drop_quarantined` do no I/O — only
`capture_flows` and the `init` loop do. The diagnostic mode (`run_diagnostic`) reuses **exactly** the
same `capture_flows`, so a player's report reflects what live detection sees.

> On Windows, `cargo test` and `cargo check` need `BETTERFLEET_TEST_BUILD=1`: the release build embeds
> an elevation manifest, without which the test binary fails to launch (OS error 740). See the
> [Developer Guide](Developer).

Ground-truth captures and the full history of the heuristic live in issue
[#364](https://github.com/zelytra/BetterFleet/issues/364).
