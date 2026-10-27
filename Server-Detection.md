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
    C --> D["run_capture()<br/>Windows service / Linux helper"]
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

Windows only grants that socket to an **elevated** process. Since 2.4.0 (#843, #844, #851) the
capture therefore runs in a Windows service, **`BetterFleetCapture`**
(`betterfleet-capture-service.exe`, LocalSystem, installed and repaired by the NSIS installer), and
the app asks it for each window over a **versioned named pipe** (`netcap/src/service_ipc.rs`). The
pipe is locked down against its local attack surface (no network logon, one validated request per
connection, a capped port list). The GUI itself runs `asInvoker`, so UAC only appears when the
installer runs. If the service is missing, stopped or from another version, the app surfaces a
**repair banner** ("re-run the installer") rather than failing silently; an app launched as
administrator still falls back to an in-process capture.

Two field lessons on this socket: `SIO_RCVALL` can deliver **received packets only**, never the
locally sent ones, so the session flow is resolved from receive-only captures too (#837, #840); and
the read loop treats `WSAEMSGSIZE` and `WSAECONNRESET` as recoverable, since a promiscuous raw
socket raises them routinely. The packet-sniffer signature still trips heuristic **antivirus**
alerts now and then; it is the service that gets flagged now, not the app.

**Linux.** An **`AF_PACKET` / `SOCK_DGRAM`** socket, which the kernel only allows for a process holding the `CAP_NET_RAW` capability:

```rust
Socket::new(Domain::PACKET, Type::DGRAM, Some(protocol /* ETH_P_ALL */))?   // capture_af_packet
```

To avoid granting that capability to the whole Tauri/webkit GUI, the capture runs in a **small, privilege-separated helper**, `betterfleet-netcap`: the app spawns it with the candidate ports, it captures for the window, prints the ranked flows as JSON, and exits. **Only the helper holds `CAP_NET_RAW`; the GUI stays unprivileged.** The `.deb`, `.rpm` and pacman packages grant the capability to the helper at install, and in dev `npm run tauri:dev` setcaps it (see [Developer > Linux desktop client](Developer#linux-desktop-client)). If the helper is missing, the app falls back to an in-process capture.

Unlike the Windows per-interface fan-out, one `AF_PACKET` socket sees **every interface at once**, and `SOCK_DGRAM` makes the kernel **strip the link-layer header**, so each datagram arrives network-layer-first, which is exactly what `parse_game_flow` expects. No administrator elevation, and no antivirus surface.

### 3.3 Capture window and flow aggregation

Both backends live in one Tauri-free crate, `better_fleet_netcap` (`webapp/src-tauri/netcap/`),
behind a single blocking entry point, `run_capture(game_ports, window)`. It has no async runtime on
purpose: that is what lets a service or a privileged helper host it. The interface carrying game
traffic is unknown, so on **Windows** it opens **one sniffer per local interface**, all feeding one
aggregator; on **Linux** the helper's single `AF_PACKET` socket already covers every interface (see
3.2). The GUI reaches it through `capture_flows` (`diagnostics.rs`), which picks the backend (the
service's pipe, the helper, or in-process) and keeps the blocking capture off the async runtime:

```rust
pub async fn capture_flows(game_ports: Vec<u16>, window: Duration) -> Vec<FlowStat>
```

Each raw IP packet is decoded with `etherparse`; direction comes from which side owns a game port:

```rust
if game_ports.contains(&source_port) {
    Some((source_port, destination_ip, destination_port, false)) // outbound
} else if game_ports.contains(&destination_port) {
    Some((destination_port, source_ip, source_port, true))       // inbound
} else { None }
```
`parse_game_flow` in `netcap/src/lib.rs`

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
`FlowStat` and `is_plausible_sot_port` in `netcap/src/lib.rs`

Sorting is **fully deterministic** — packets, then bytes, then local port — so no downstream decision
ever depends on `HashMap` iteration order (the aggregator's sort, in `netcap/src/lib.rs`).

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
`pick_server_flow` in `diagnostics.rs`

Its presence **is** the "in a game" signal. Its IP is never published as an identity.

### 4.2 Session coordinator — identity

Five cumulative filters isolate the coordinator:

```rust
pub fn pick_session_flow_excluding(flows, min_packets, excluded_local_port) -> Option<&FlowStat> {
    let host = pick_server_flow(flows, 1);                       // the host, to exclude
    let receive_only = capture_is_receive_only(flows);           // no outbound packet at all
    flows.iter()
        .filter(|f| {
            f.plausible_sot_port
                && f.packets >= min_packets                          // (1) noise floor
                && f.inbound > 0 && (f.outbound > 0 || receive_only) // (2) bidirectional
                && excluded_local_port != Some(f.local_port)         // (5) not on the game socket
                && host.map_or(true, |h| !std::ptr::eq(*f, h))       // (3) not the host itself
                && host.map_or(true, |h| f.packets.saturating_mul(4) <= h.packets)  // (4) sparse
        })
        .max_by(/* packets, bytes, local_port, remote_ip, remote_port */)
}
```
`pick_session_flow_excluding` in `diagnostics.rs`

Each filter pays a specific debt:

- **(2) Bidirectional**: a real coordinator always answers; a one-way probe does not. **Except on a
  receive-only capture** (#837, #840): on some NIC/driver combinations, Wi-Fi especially, `SIO_RCVALL`
  never delivers the locally sent packets, so *every* flow reads `outbound: 0` and requiring a return
  leg rejected every candidate forever (one player, four launches, not one server detected in an
  hour). A capture where not a single flow has an outbound packet is treated as receive-only; one
  bidirectional flow anywhere proves it two-way.
- **(5) Not on the game socket** (#832): the coordinator always lives on its own local socket. After
  a Steam Datagram Relay reroute the game socket can hold **two** host-class flows, and the freshly
  migrated one (a single window's volume) slipped under the ×4 cap and out-ranked the coordinator.
  Live detection knows its game socket and bars it; the diagnostic report, which has no connection to
  name, passes `None`.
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
4 packets in 20 s). Detection therefore accumulates windows **per game**. Everything it remembers
about the current game, and the rules for when any of it may be forgotten, live in one struct,
`DetectionState` (`fetch_informations.rs`), whose `on_window` turns each capture window into a
verdict the loop only interprets. That extraction (#832) is what makes the forgetting rules
unit-testable: report #854 showed a client wiping and re-picking its identity **50 times** inside
one continuous game, because a per-window packet floor was doubling as a liveness test.

| Field | Role |
|---|---|
| `flows` | Flow accumulator for the current game |
| `connection` | The game socket being accumulated for: **(host IP, LOCAL port)** |
| `locked_session` | Locked coordinator endpoint = the published identity |
| `quarantine` + `quarantine_born` | Flow keys of the **previous** game, ignored for up to `QUARANTINE_TTL_SECS` |
| `identity_probation` | The previous game's locked identity, which its own traffic can release early |
| `last_traffic` | Last instant the connection's socket showed any plausible traffic |
| `fallen_back` | The status fell back to the menu; the identity is being held |
| `pending_socket` | A different local port that cleared the host floor once, awaiting confirmation |

**The rules, in one place** (the struct's doc comment carries the same list):

- **Identity is forgotten in exactly two cases**: the game process exits, or a **new game socket**
  appears (a different local port clearing the host floor). Host silence never wipes it.
- **Silence past the grace demotes the STATUS only.** The player is shown in the menu, but a false
  exit resumes with the **same** server (`GameEvent::Resumed`) instead of re-rolling a fresh one.
- **Liveness is judged on the game's socket, not on the floor.** Any plausible packet on the
  connection's local port proves the game alive, however far under `MIN_SERVER_PACKETS` the window
  dipped (#854's diagnostic: 1056 packets over 20 s on a flow the floor kept declaring absent).
- **The host address may move mid-game**: same local port, new host IP is a Steam Datagram Relay
  reroute (`GameEvent::HostMigrated`), not a new game. Only the label moves.
- **A new local port is believed on the second consecutive window it clears the floor** (#892,
  #895). The coordinator can burst past the floor right after a join; read as a fresh socket, that
  burst fired a false new game and quarantined the real identity. A burst is one window, a host
  sustains, so a socket change costs one window of confirmation. The socket the locked identity
  lives on is never a candidate.

### 5.1 Why the local port identifies the game

Comparing **host IPs** to detect a new game is not enough: consecutive servers very often share one
Azure IP. But the game opens a **fresh socket per server** — so a new *local port* means a new game,
even on an identical host IP. Without this, the previous game's coordinator (which had the whole
session to accumulate) outweighs the new one forever: stale identity, two split players still shown
under one shared card.

### 5.2 The quarantine

The window that *reveals* a server switch was captured while the old socket was still open, so it
carries the old host's teardown and the old coordinator's stragglers. Merged unfiltered, they would
re-seed the freshly cleared accumulator. So at a confirmed socket change the previous game's flow
keys are quarantined, the accumulator and the lock are cleared, and every later window is filtered
through `drop_quarantined` before being merged.

The quarantine is about **teardown, not about keys**, and both of its limits came from the field:

- **It expires** after `QUARANTINE_TTL_SECS` (60 s). Teardown stragglers die within seconds; past
  that the quarantine only costs, because the coordinator's local socket persists across servers and
  a surviving coordinator's exact key would otherwise stay barred for the rest of the game.
- **The previous identity gets a probation, not a sentence** (#906, #907). The game regularly puts
  the player back on the **same** session server, and the new game's identity then carries the old
  key. The key alone cannot tell that from teardown; persistence can. Past
  `IDENTITY_PROBATION_SECS` (6 s, about three windows) the stragglers are gone, so a flow still
  dripping on that key is the identity talking: it is released, checked against the **raw** window
  (the filtered one cannot carry it) and before the filtering, so the very window that proves it
  alive also counts. Report #1301: such rejoins took 68 to 80 s against 3 to 12 s for every other
  join, all waiting out the full TTL.
- Everything on the **dead game socket** keeps the full TTL: that socket is gone, so anything
  still on it is an echo by definition.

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
`update_session_lock` in `fetch_informations.rs`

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
    InGame_locked --> InGame_resolving : new socket, confirmed on 2 windows (quarantine + reset)
    InGame_locked --> FellBack : socket silent > 12s (identity held)
    InGame_resolving --> FellBack : socket silent > 12s
    FellBack --> InGame_locked : same socket clears the floor again (Resumed)
    FellBack --> InGame_resolving : new socket (quarantine + reset)
    InGame_locked --> Closed : process gone (identity wiped)
    FellBack --> Closed : process gone (identity wiped)
```

`FellBack` is shown to the player and the fleet as the main menu; the difference is that the
identity is still there, so a false exit comes back on the same server card.

> **Central invariant.** Until the coordinator resolves, the app publishes `InGame` with an **empty
> IP** — never the host's. The engine would rather show **no server** than a possibly wrong one,
> because a false positive would group two different crews onto one card.

### 5.5 Two loop subtleties

- **Host-silent windows still count.** Under the 12 s grace the window is merged anyway: the
  coordinator drips a packet every 2.5–5 s and the host is known to gap — discarding those windows
  would throw away exactly the packets the identity is waiting for. If the lock completes during a
  gap, the identity is published immediately (`WindowOutcome::Holding` carries it).
- **An empty socket table mid-game does not regress the state.** `get_udp_connections` also returns
  an empty list **on error**; regressing to `Started` would make the player leave and rejoin the
  server, a fleet-visible flap from one failed netstat call. `InGame` is held and the 12 s grace
  decides (`SocketlessOutcome`). A game that shows **no** UDP socket cycle after cycle feeds the
  frontend's socketless watchdog instead, which offers the guided diagnostic (#808).

---

## 6. Layer 4 — Client-side sync

The frontend polls the native state **every 400 ms** (`FleetMenuNavigator.vue`) and runs one tick
of `pollGameTick` (`GamePoll.ts`), which feeds a pure sync function and the watchdogs:

```ts
const response: any = await invoke("get_game_object");
const rustSotServer: RustSotServer = {
  status: Utils.parseRustPlayerStatus(response.status),
  ip: response.ip,
  port: response.port,
  noUdpCycles: response.noUdpCycles ?? 0,
};
syncGameState(rustSotServer, UserStore.player, UserStore.player.fleet);
observeDetection(UserStore.player);          // silent detection -> guided diagnostic offer (#688)
observeSocketless(rustSotServer, UserStore.player);  // no UDP socket for minutes (#808)
observeCaptureHealth(response.captureHealth ?? "ok", performance.now());  // repair banner (#819)
observeConvergence(UserStore.player);        // "alliance formed" card (#685)
```

The tick **never rejects** (#859): the interval fires it fire-and-forget, so any IPC hiccup is
caught and logged at most once in a while, instead of an unhandled rejection 2.5 times a second.

`syncGameState` encodes four invariants (`GameSync.ts`):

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
| `SERVER_LOST_GRACE_SECS` | 12 | Absorbs host traffic gaps without flapping the server card; past it the status falls back, the identity stays |
| `QUARANTINE_TTL_SECS` | 60 | Teardown dies within seconds; past that a quarantine only bars a surviving coordinator |
| `IDENTITY_PROBATION_SECS` | 6 | ~3 windows: past it, traffic on the previous identity is the identity, not an echo (#906) |
| socket change confirmation | 2 windows | A coordinator burst clears the host floor for one window at most; a host sustains (#892) |
| `is_plausible_sot_port` | 30000–39999 | Observed SoT game-server port range |
| host/coordinator ratio | ×4 | ~10× margin: worst coordinator 24 pkts/20 s vs weakest host 941 pkts/20 s |
| relock threshold | ×2 | Corrects a real early mispick without yielding to ranking noise |
| frontend poll | 400 ms | UI responsiveness; native state refreshes every 1–5 s anyway |

`dynamic_sleep_ms` adapts cadence to state: 5 s (closed), 3 s (started / in game), 500 ms (main
menu), plus a 1 s in-game / 400 ms otherwise gap between windows
(`dynamic_sleep_ms` and the loop in `fetch_informations.rs`).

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
| Identity re-rolled dozens of times in one game (#832, #854) | Host silence treated as leaving, and leaving wiped the identity | Silence demotes the status only; identity wiped on game exit or new socket |
| False "new game" right after joining (#892, #895) | Coordinator burst past the host floor read as a new socket | New socket believed on its 2nd consecutive window; the identity's socket never a candidate |
| Host flow taken as the identity after an SDR reroute (#832) | Two host-class flows on the game socket | The game's own local port is barred from coordinator candidacy |
| Never resolving on some Wi-Fi cards (#837, #840) | `SIO_RCVALL` delivers received packets only | Bidirectionality waived when the whole capture is receive-only |
| Rejoining the same server took 60-80 s (#906, #907) | The previous identity stayed quarantined for the full TTL | Released once its own traffic outlives the 6 s probation |
| Surviving coordinator barred for the rest of the game | Quarantine without an end | 60 s TTL |
| Silent failure without the capture service (Windows) | Unprivileged GUI cannot open the raw socket | Service health reported with each poll; a repair banner names the fix |

---

## 10. Testing and reproducibility

All decision logic is **pure and unit-tested**: `is_plausible_sot_port`, `pick_server_flow`,
`pick_session_flow_excluding`, `merge_flows`, `update_session_lock`, `drop_quarantined` and the
whole `DetectionState` state machine (its forgetting rules, the socket-change confirmation, the
quarantine TTL and the identity probation) do no I/O; only `capture_flows` and the `init` loop do.
The capture crate's health policy and pipe paths are tested too (#864). The diagnostic mode
(`run_diagnostic`) reuses **exactly** the same `capture_flows`, so a player's report reflects what
live detection sees.

`cargo test` needs no special environment (the elevation manifest left with 2.4.0); build the
frontend first (`npm run build` in `webapp/`), since the crate embeds it. See the
[Developer Guide](Developer).

Ground-truth captures and the full history of the heuristic live in issue
[#364](https://github.com/zelytra/BetterFleet/issues/364).
