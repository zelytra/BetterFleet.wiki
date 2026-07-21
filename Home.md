# BetterFleet Wiki 🏴‍☠️

**BetterFleet** is a companion app for *Sea of Thieves* that helps crews land on the **same server** so they can meet up and form **alliances**. Everyone joins a shared session, hits *"Raise the Anchor"* on a synchronized countdown, and BetterFleet detects which server each player ended up on — so you know at a glance who made it together.

- 🌐 Website & download: **https://betterfleet.fr**
- 💬 Community & support: **[Discord](https://discord.gg/eSvjV7cJ3e)**
- 🖥️ Desktop app: **Windows** (server detection needs raw socket access — see the [FAQ](FAQ))

---

## 📖 Documentation

### For players
- **[User Guide](User-Guide)** — install, sign in, create or join a session, use the public session browser.
- **[FAQ & Troubleshooting](FAQ)** — admin rights, antivirus warnings, "is this bannable?", detection issues.
- **[How to create an alliance](Alliance-Sea-Of-Thieves)** — the step-by-step alliance guide (also in [French](FR-Alliance-Sea-Of-Thieves)).

### For developers & self-hosters
- **[Architecture](Architecture)** — how the pieces fit together and how server detection actually works.
- **[Developer Guide](Developer)** — run the project in dev mode and contribute.
- **[Deployment](Deployment)** — self-host the stack (Docker Compose, Keycloak, reverse proxy) and cut a release.
- **[Changelog](Changelog)** — version history.

---

## What's new in 2.0
Public/private **sessions browser** (find and join a crew with no code), session **visibility** and **renaming**, session **banners**, per-player **boat-size icons**, and a rebuilt, more reliable **server-detection** engine. See the [Changelog](Changelog).
