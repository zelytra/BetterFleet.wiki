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

## What's new in 2.2
**Console players can join from a phone** (no PC, no account), a shareable **"alliance formed" recap card**, **Discord Rich Presence**, a **"best time to try"** hint in the lobby, a rebindable **overlay shortcut**, and a **guided diagnostic** when detection stalls.

**2.2.1** adds self-service **password reset** ("Forgot password?" on the sign-in screen now mails you a link), a **copy-for-Discord** button on the recap card, and statistics that score each search against **what it was actually after** rather than one fixed bar. See the [Changelog](Changelog).

Earlier, **2.0** brought the public/private **sessions browser** (join a crew with no code), session **visibility**, **renaming** and **banners**, per-player **boat-size icons**, and a rebuilt **server-detection** engine.
