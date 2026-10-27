# FAQ & Troubleshooting

## Is BetterFleet cheating? Can I get banned?

BetterFleet is a **coordination tool**, and it is **passive and read-only**. To work out which server you're on, it only *observes the metadata* of your game's network traffic: the remote IP:port and how many packets flow, the same kind of thing your router sees. It does **not**:
- read the contents of any packet,
- inject into, attach to, or modify the *Sea of Thieves* process,
- give any in-game advantage.

Because it never touches the game process, it stays clear of the anti-cheat (EasyAntiCheat). The project's stance is explicitly against any use for cheating.

What we can't do is speak for Rare: they have not published a ruling on tools like this one, so BetterFleet is **not affiliated with or endorsed by Rare**. The one feature that acts on the game is **assisted launch**, which clicks "Raise the Anchor" for you at the end of the countdown; it is optional and can be turned off in the settings.

## Does it need administrator rights?

**On Windows, only when you install or update.** Seeing your game's traffic takes a raw socket, which Windows only grants to elevated processes. Since 2.4 that part lives in a small Windows service, **BetterFleet Capture**, which the installer sets up. The app itself runs as a **normal user**, so there is no UAC prompt when you launch it, only one when the installer runs.

**On Linux, never.** Capture runs in a tiny helper that holds a single network-capture permission (`CAP_NET_RAW`), granted by the package at install. The app itself stays unprivileged.

## The app says "server detection is offline"

On Windows this means the **BetterFleet Capture** service is missing, stopped, blocked by an antivirus, or from another version than the app. **Re-run the BetterFleet installer**: it repairs and restarts the service. The banner disappears by itself as soon as the service answers again.

## Why does my antivirus warn about it?

Packet capture looks, to a heuristic scanner, like a network sniffer, so some antivirus tools flag the capture service. The app is **open source** (you can read exactly what it does at [github.com/zelytra/BetterFleet](https://github.com/zelytra/BetterFleet)), and in-app updates are signature-checked before they install. If your antivirus quarantines it, allow-list it, re-run the installer, or download a fresh copy from **https://betterfleet.fr**.

## It says "in game" but shows no server for a few seconds

That's expected. The signal that identifies a server (the per-server *session flow*) is only a handful of packets spread over several seconds, so BetterFleet waits until it has seen enough before showing your server: usually a few seconds after you load in. It deliberately shows **no** server rather than a wrong one. See [Architecture](Architecture#server-detection).

If it stays silent for a long while, the app **offers a guided diagnostic**: accept it, and it captures what is needed and pre-fills a report.

## We're on the same server but BetterFleet shows us apart (or vice-versa)

Make sure:
- **Everyone is on the latest version**: the app updates itself, accept the update when it's offered.
- You give it a few seconds to resolve after loading in.

If it's still wrong, send a report from the app (the guided diagnostic, or the report page) and share it on [Discord](https://discord.gg/eSvjV7cJ3e), or open a [GitHub issue](https://github.com/zelytra/BetterFleet/issues). Real captures are how detection gets fixed.

## The server's country flag looks wrong

The server card's flag is the **datacenter region** of the game server (from geolocating its IP), not necessarily where the players are. A crew hosted on a US Azure host shows a US flag even if everyone is European: that's the server's location, not a bug.

## Do all of us need BetterFleet?

Every **PC** player who wants to be detected runs their own copy. **Console** players (Xbox / PlayStation) don't install anything: a PC crewmate invites them and they join the lobby from a phone browser. See the [User Guide](User-Guide#5-console-players-join-from-a-phone).

## How do I sign in, and what about my password?

BetterFleet opens the sign-in page **in your browser**. You sign in with a **BetterFleet account** you create there (username / email + password); it's separate from your Xbox login, and you stay signed in across restarts. Forgot your password? Use **"Forgot password?"** on the sign-in page to reset it by email.

If the app says **"Sign-in could not start: another program is using ports 47823-47825"**, those are the local ports BetterFleet listens on for the browser's answer. Close the program holding them (or restart your computer) and try again.

## Which platforms are supported?

- **Windows** (64-bit).
- **Linux**: Debian/Ubuntu (`.deb`), Fedora (`.rpm`) and Arch (pacman package), on X11 or on Wayland through XWayland, with the game running under **Proton**. On Linux the automatic "Raise the Anchor" click is not available (Wayland blocks it), so you click it yourself.
- **Consoles**: from a phone browser, see above.

## I found a bug or have an idea

Send a report from the app for detection issues, chat with the community on **[Discord](https://discord.gg/eSvjV7cJ3e)**, or open an issue on **[GitHub](https://github.com/zelytra/BetterFleet/issues)** (there are forms for bugs and feature requests).

**Found a security vulnerability?** Please don't open a public issue: report it privately, as described in the [security policy](https://github.com/zelytra/BetterFleet/security/policy).
