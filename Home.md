# BetterFleet Wiki 🏴‍☠️

**BetterFleet** is a companion app for *Sea of Thieves* that helps crews land on the **same server** so they can meet up and form **alliances**. Everyone joins a shared session, hits *"Raise the Anchor"* on a synchronized countdown, and BetterFleet detects which server each player ended up on, so you know at a glance who made it together.

- 🌐 Website & download: **https://betterfleet.fr**
- 💬 Community & support: **[Discord](https://discord.gg/eSvjV7cJ3e)**
- 🖥️ Desktop app: **Windows** and **Linux** (Debian/Ubuntu, Fedora, Arch). Console players join from a phone, nothing to install.
- 🌍 In 13 languages. Free, open source, no ads.

---

## 📖 Documentation

### For players
- **[User Guide](User-Guide)**: install, sign in, create or join a session, the overlay, the settings.
- **[FAQ & Troubleshooting](FAQ)**: install and permissions, antivirus warnings, "is this bannable?", detection issues.
- **[How to create an alliance](Alliance-Sea-Of-Thieves)**: the step-by-step alliance guide (also in [French](FR-Alliance-Sea-Of-Thieves)).

### For developers & self-hosters
- **[Architecture](Architecture)**: how the pieces fit together and how server detection works.
- **[Server Detection](Server-Detection)**: the implementation-level reference.
- **[Developer Guide](Developer)**: run the project in dev mode and contribute.
- **[Deployment](Deployment)**: self-host the stack (Docker Compose, Keycloak, reverse proxy) and cut a release.
- **[Changelog](Changelog)**: version history.

---

## What's new in 2.4
- **No administrator prompt at launch on Windows**: network capture moved into a small Windows service installed with the app, so UAC only asks when you install or update.
- **Sign in through your browser**, and stay signed in across restarts.
- **Steadier detection**: a quiet moment no longer loses your server, and landing back on the same server resolves in seconds.
- **The overlay shows the attempt count**, and the lobby **animates** crewmates joining and leaving.

**2.3** brought BetterFleet to **Linux** (with server detection under Proton), moved the app to Tauri v2 and added eight languages. **2.2** let **console players join from a phone**, and added the shareable "alliance formed" card, Discord Rich Presence, the "best time to try" hint and the guided diagnostic. See the [Changelog](Changelog).
