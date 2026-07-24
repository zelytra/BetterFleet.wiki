# FAQ & Troubleshooting

## Is BetterFleet cheating? Can I get banned?

**No.** BetterFleet is **passive and read-only**. To work out which server you're on, it only *observes the metadata* of your game's network traffic — the remote IP:port and how many packets flow — the same kind of thing your router sees. It does **not**:
- read the contents of any packet,
- inject into, attach to, or modify the *Sea of Thieves* process,
- give any in-game advantage.

Because it never touches the game process, it stays clear of anti-cheat (EasyAntiCheat). BetterFleet is purely a coordination tool for forming alliances — a legitimate, in-game social feature. It is **not** a tool for cheating, and the project's stance is explicitly against that use.

## Why does it need administrator rights?

Server detection captures your game's UDP traffic with a **raw socket** in promiscuous mode. On Windows, opening a raw socket requires elevation — so the app runs as administrator. Without it, detection can't see the traffic and can't tell which server you're on.

## Why does my antivirus warn about it?

Raw packet capture looks, to a heuristic scanner, like a network sniffer — so some antivirus tools flag it. The app is **open-source** (you can read exactly what it does at [github.com/zelytra/BetterFleet](https://github.com/zelytra/BetterFleet)) and the installer is signed. If your AV quarantines it, allow-list it or download a fresh copy from **https://betterfleet.fr**.

## It says "in game" but shows no server for a few seconds

That's expected. The signal that identifies a server (the per-server *session flow*) is only a handful of packets spread over several seconds, so BetterFleet waits until it has seen enough before showing your server — usually a few seconds to ~half a minute after you load in. It deliberately shows **no** server rather than a wrong one. See [Architecture](Architecture#server-detection).

## We're on the same server but BetterFleet shows us apart (or vice-versa)

Detection was rebuilt in 2.0 to fix exactly this (crews split across cards, or different crews merged into one). Make sure:
- **Everyone is on the latest client** *and* the backend is up to date — an old server can group by the wrong signal.
- You give it a few seconds to resolve after loading in.

If it's still wrong, capture it from the in-app **Reports** screen and share it on [Discord](https://discord.gg/eSvjV7cJ3e) or open a [GitHub issue](https://github.com/zelytra/BetterFleet/issues) — real captures are how detection gets fixed.

## The server's country flag looks wrong

The server card's flag is the **datacenter region** of the game server (from geolocating its IP), not necessarily where the players are. A crew hosted on a US Azure host shows a US flag even if everyone is European — that's the server's location, not a bug.

## Do all of us need BetterFleet?

Every **PC** player who wants to be detected runs their own copy. **Console** players (Xbox / PlayStation) don't install anything — a PC crewmate invites them and they join the lobby from a phone browser (new in 2.2). See the [User Guide](User-Guide#5-console-players-join-from-a-phone).

## How do I sign in, and what about my password?

You sign in with a **BetterFleet account** you create on first launch (username / email + password) — it's separate from your Xbox login. Forgot your password? Use **"Forgot password?"** on the sign-in screen to reset it by email. Still stuck? Reach out on [Discord](https://discord.gg/eSvjV7cJ3e).

## Which platforms are supported?

**Windows** only, for now. The desktop client relies on Windows raw sockets; a Linux port is being tracked in [#350](https://github.com/zelytra/BetterFleet/issues/350). *Sea of Thieves* itself is Xbox/PC.

## I found a bug or have an idea

Use the in-app **Reports** screen for detection issues, chat with the community on **[Discord](https://discord.gg/eSvjV7cJ3e)**, or open an issue on **[GitHub](https://github.com/zelytra/BetterFleet/issues)**.
