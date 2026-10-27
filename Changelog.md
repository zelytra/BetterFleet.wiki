# Changelog 📝

This document lists the notable changes to BetterFleet across versions — new features, bug fixes, and other significant changes. For the full commit history, see the [releases](https://github.com/zelytra/BetterFleet/releases).

## Version History

### Unreleased

### 2.4.13
- **Smooth lobby** (#919): a crewmate joining the session fades in, and one leaving fades out where they stood while the rows below glide up, instead of the whole list jumping. Landing on a server moves your row into the server's block the same way. Motion is off if your system asks for reduced motion.

### 2.4.12
- **No more crash on Windows shutdown** (#918, closes #838): the app moves to Tauri 2.12, whose windowing layer (tao 0.37) exits cleanly when Windows or an installer asks it to close, instead of panicking with "cannot move state from Destroyed".
- Website: betterfleet.fr now sends **HSTS**, and a **Content-Security-Policy** in report-only mode, a first step before enforcing it (#915).

### 2.4.11
- Fix: the public sessions list could answer an error for a moment while a session was being created (#910).
- Project: a **security policy** (report vulnerabilities privately, see [SECURITY.md](https://github.com/zelytra/BetterFleet/blob/master/SECURITY.md)), issue forms, a pull request template, a **contributing guide** and a **code of conduct** (#911, #912).

### 2.4.10
- Detection: when your next game puts you back on the **same session server** as the previous one, it now resolves in seconds instead of waiting out a full minute (#907).

### 2.4.8 and 2.4.9
- **Attempt count in the overlay** (#901): the overlay header shows how many tries the session has taken, next to the shortcut, and keeps showing it through the countdown (#904 restored the space before the number).
- Security: cleared the three dependency alerts Dependabot could not fix on its own (#905).

### 2.4.5 to 2.4.7
- Fix: a join code with a **stray space** (pasted from Discord, say) no longer locks you out of a live session (#889).
- Fix: one bug report per click, and the guided diagnostic now knows whether a game is actually running (#886); it also withdraws its offer once detection resolves (#894).
- Detection: a burst of traffic right after joining is no longer mistaken for a new game (#895).
- i18n: the strings that were still in English in the eleven non-French languages are translated (#897).
- Deploy: database backups fixed (#880, #885).

### 2.4.1 to 2.4.4
- Fix: a connection that died silently (Wi-Fi drop, laptop resume) no longer locks you out of **your own session** when you reconnect (#874).
- Fix: an empty session can no longer be left behind in the public list after a backend restart (#877).
- Detection: after a server switch, only the previous game's flows are ignored, never the new one's (#875); a capture with no game ports is skipped instead of reported twice (#857).
- Client: closes its previous connection properly and survives an update that dropped you (#861); backend fixes for duplicate joins, leaked tokens and threads (#863), and statistics counted atomically (#870).
- Website: languages other than English are no longer indexed as English, and /statistics has its own page identity (#862, #867).
- Deploy: the compose stack now **backs up both databases** itself (#866).

### 2.4.0
- **No more administrator prompt at launch on Windows** (#843, #844, #851): packet capture now lives in a small Windows service, **BetterFleet Capture**, installed with the app. The app itself runs as a normal user, so you only see one UAC prompt **when installing or updating**. If the service is missing or out of date, the app shows a banner telling you to re-run the installer instead of failing silently.
- **Installed for all users** (#845): the installer now puts BetterFleet in `C:\Program Files\BetterFleet`. The first update moves a 2.3.x install there automatically; your settings are kept.
- **Sign in through your browser** on every platform (#814): BetterFleet opens the sign-in page in your system browser and keeps you signed in across restarts. If the usual local port is busy it tries two more (#829), and the success page speaks your language (#824).
- Detection: a quiet moment from the game host no longer wipes the server you were on, so a false "left the game" resumes on the same server instead of re-rolling a new one (#834); detection also works when only incoming traffic is visible (#840).
- Fix: the automatic "Raise the Anchor" click lands on the right spot of the game's window (#828).
- Statistics: the whole alliance dashboard now uses one denominator (#847).
- Website: the reports page is paginated, newest first (#825).

### 2.3.1 to 2.3.3
- **The in-app updater is back** (#799): lost in the Tauri v2 migration, it checks for updates at launch again and offers to install them.
- **Guided diagnostic when the game shows no network sockets at all** (#808), and diagnostics now carry raw packet counts, the client version and your username so a report can be followed up (#800, #804, #807). Reports also ping the team's Discord (#794).
- Linux: fixed the window turning **black** until relaunch on some graphics setups (#806).
- Fix: the **copy** buttons work on Linux (#810); a failed token refresh no longer replays an expired login (#805).
- Statistics: daily activity, tries-to-alliance, server regions and downloads per day, with a time range picker (#786, #796, #797).

### 2.3.0
- **BetterFleet runs on Linux** (#735 to #776): Debian/Ubuntu (`.deb`), Fedora (`.rpm`) and Arch (pacman package), all from the [releases](https://github.com/zelytra/BetterFleet/releases) and the website's download page, which detects your OS (#738, #764). Server detection works under **Proton** (#725), using a tiny capture helper that is the only part holding network capture rights; the packages set it up for you (#726).
  - On Linux the automatic "Raise the Anchor" click is **off**: Wayland blocks synthetic clicks, so the app tells you to click it yourself (#753, #755). The overlay stays above the game on X11 (#731).
- **The desktop app moves to Tauri v2** (#735), the base of the Linux port.
- **Eight more languages** (#778): Russian, Simplified Chinese, Japanese, Ukrainian, Hindi, Korean, Brazilian Portuguese and Polish, with German, Spanish and Italian redone: BetterFleet now speaks 13 languages.
- Windows: one installer (NSIS); the MSI is gone (#757).
- Fix: exported logs are the newest lines, not the oldest (#790), and the diagnostic capture is attached to the bug report (#787).

### 2.2.2
- **Rewritten Discover page** on the website, built around forming an alliance (#722), and a loading screen that only shows when the wait is real (#723).
- Fix: a mistyped join code no longer kicks you out of the session you were in (#734).

### 2.2.1
- **Reset your own password** (#703) — "Forgot password?" on the sign-in screen now sends you a mail with a link to choose a new one. The reset pages carry the app's own design rather than Keycloak's default look, and the FAQ no longer tells you a lost password cannot be recovered.
- **Share the alliance card** (#712) — the "alliance formed" card gains a **copy for Discord** button: one tap puts the whole result on the clipboard as a single pasteable line (crew size, tries, how long it took, the server's flag).
- **The best-time hint can be turned off** (#713) — the lobby's "best window" suggestion now has its own setting, next to the recap card's. Switching it off also skips the statistics fetch behind it.
- **Statistics scored against the goal** (#721) — a duo after two ships and a fleet chasing five were both graded on "did two meet?", which flatters the large searches: with more boats in the draw two always meet, even when the crew missed what it came for. **betterfleet.fr/statistics** now also reports how much of its own target each search reached, broken down by search size.
- Fix: a disconnect landing at the wrong moment could abort the cleanup half-way and leave a **ghost player** in the crew list (#705).
- Fix: on a phone, the end-of-countdown message ran off both edges of the screen — the localised "set sail!" phrase was being drawn at the size meant for a single digit (#710).
- **Join a session from the phone menu** (#715) — the console guide told players they could come to the site and type their code, but nothing led there. The mobile menu now carries the entry, and the guide ends on a button.
- Every page now starts at the top when you follow a link, instead of keeping the previous page's scroll position (#718).
- Deploy: Keycloak was sizing its heap off the hypervisor's 62 GiB rather than the machine's 15.6 GiB, granting itself a 43 GiB ceiling and climbing without a plateau. The heap is now pinned in absolute terms (#711). Production also gained gzip and caching on the vitrine, health checks, log caps and loopback-bound ports (#704).

### 2.2.0
- **Console players can join from their phone** (#682) — a PC crewmate hosts a session and taps **Invite console players** to share a link; Xbox/PlayStation players open it on a phone and join the lobby straight from the browser — live servers, ready state and the synced countdown — with **no PC and no account** needed. See the [User Guide](User-Guide#5-console-players-join-from-a-phone).
- **Shareable "alliance formed" card** (#685) — when the crew finally converges on one server, the app shows a recap card (tries, crew size, and how long it took) worth a screenshot. Turn it off in the settings.
- **Discord Rich Presence** (#684) — while you're in a session, your Discord shows what you're up to ("Lobby — 3/4 ready", "Countdown — raising anchors!"). Private session codes are never exposed. Turn it off from the settings.
- **"Best time to try" hint** (#683) — the lobby suggests the hours when alliances converge most often, drawn from the anonymous statistics and shown in your local time.
- **Configurable overlay shortcut** (#687) — rebind the overlay toggle from the settings to any key combination you like; the default stays Ctrl+Shift+O.
- **Guided diagnostic** (#688) — if the app stays in game without detecting a server for a while, it offers, once, to run the traffic capture for you and pre-fill a report — no digging through the Reports screen.
- **What's-new after an update** (#686) — after the app auto-updates, a modal shows the new release's changelog once, so you actually see what changed.
- **Tidier settings** (#694) — the General section is realigned so the fields and toggles line up on every window width.
- Fix: an alliance now counts as **formed** only when **two or more players share one server** (#700) — for both the statistics and the recap card. A lone player no longer counts as a converged alliance.
- i18n: completed the missing website translations across every locale (#701) and synced from Crowdin (#695).

### 2.1.0
- **In-game overlay** (#671) — an always-on-top mini window over the game showing the live session: server cards (hash + region flag), every player's ready state, players still waiting for a server, and the launch countdown. Toggle with **Ctrl+Shift+O** or from the settings; drag it, resize it, and it remembers its position, size and screen across restarts. Renders in the app language.
- **Anonymous alliance statistics + public dashboard** (#673) — each countdown's outcome is recorded anonymously (regions, servers, success — never who), and **betterfleet.fr/statistics** shows the convergence rate, the best hours to form an alliance (day × hour heatmap) and a 3D globe of player regions. An **opt-out** checkbox in the app settings stops your hosted sessions from being counted.
- **Website: real mobile version** (#670) — phones and tablets get a design of their own instead of a squeezed desktop: sticky header with a full-screen menu, phone-appropriate hero actions, a compact stats band, stacked discover cards, a readable ✓/✗ comparison table, a "copy the download link" card, and a footer a third of its former height. Roughly a third less scrolling, no horizontal overflow at any width.
- The countdown **sound now plays even when the app is behind the game** — it is played natively, where Windows used to silence the hidden window's audio.
- Dev: the public-sessions live stream no longer logs a mixed-content error in local development (it goes straight to polling there; production still streams).

### 2.0.0
- **Public/private session browser** — sessions can now be listed publicly and joined straight from the app, with **no code to share**. Private sessions stay code-only.
- **Session visibility** (public/private) and **renaming**, plus decorative session **banners**.
- **Per-player boat-size icons** (Sloop / Brigantine / Galleon).
- **Rebuilt server detection**: a server is now identified by its **per-server session flow** (`ip:port`), not the shared Azure game-host IP. This fixes both false splits (one crew shown as several servers) and false merges (different servers collapsed into one card) — see [Architecture](Architecture).
- Detection hardening: survives server switches, brief host-traffic gaps, and quitting the game before the server is resolved.
- CI now runs the Rust (Tauri) unit tests, not just the build.

### 1.4.3
- Server detection: identify a SoT server by its IP rather than `ip:port`, so crewmates who each get their own port on the same host stop showing as separate servers (#364).

### 1.4.2
- Website: every page now works on mobile; fixed the broken social share image; each page gets its own meta tags (SEO).
- Backend: stopped calling an OIDC introspection endpoint that always answered 403.
- Deploy: the backend now waits for Keycloak to actually serve the realm before starting (#629).
- i18n / Crowdin: translation sync made reliable — fails on real failures, seeds the missing Italian, refuses a sync that hands back English for a translation, and runs with the right token.
- Session: stopped caching failed geolocations and moved the lookup off the event loop, so a timed-out lookup no longer leaves a server permanently location-less.

### 1.4.1
- Session: kept the geolocation lookup out of the session lock — players were being kicked at the end of the countdown.

### 1.4.0
- Server detection rebuilt around **traffic volume** to cope with the Steam Datagram Relay change that opened 25+ UDP sockets (#364), plus a passive diagnostic capture in the Reports screen.
- Backend: decode the proxycheck.io response as UTF-8; keep the server location even when proxycheck.io omits some geo fields.
- Session: refresh the auth token before registering the socket (fixes the "connection error" on a fast first click).

### 1.3.0
- Per-player **boat size** (Sloop / Brigantine / Galleon), shown next to the username with a stable game-state column.
- **Auto "raise the anchor"** once every player is ready.
- Settings: the "General" row now wraps on narrow windows.
- Tauri v1 build fixes (reverted a dependency bump that broke the build; pinned `tauri-action` to v0).

### 1.2.1
- Dependency and maintenance updates.

### 1.2.0
- Dependency and maintenance updates.

### 1.1.0
- Hotspot security update
- Dependencies update
- Fixed the multiple UDP connection problem with some players
- Fixed Tauri client-backend not debugging in reports
- Fixed wrong empty session message
- Fixed an unresolved JSON field issue in the response from the Proxy Checker API for certain countries.
- Resolved a display issue on the website concerning the navigation bar.
- Improved logging on the web client.
- Locked the Keycloak version to 24.0.
- Fixed a caching issue related to the detection of SOT servers.
- Added a new section to the FAQ on "How to Find an Alliance."
- Added a new section to the FAQ on "How to Change Your Password."
- Fix server status updater
- Fix SDR bad server detection
- Add team positionning about using BetterFleet for cheating

### 1.0.2
- Hotspot security update
- Dependencies update
- Fixed the multiple UDP connection problem with some players
- Fixed Tauri client-backend not debugging in reports
- Fixed wrong empty session message

### 1.0.1
- Fixed null username problems
- The backend now handles multiple client versions, allowing users to avoid updating their client if it is still compatible with the backend version list
- New custom installer decoration (added an icon and banner)
- A new page on the website has been added: "Discovery," which explains how to create an alliance with the app (https://betterfleet.fr/tutorial)

### 1.0.0
- Fixed ghost player problem
- Added report page to the application
- Updated dependencies

### 0.2.3-alpha
- Fixed network problem related to hostname

### 0.2.2-beta
- Fixed some translation issues in the web app and website
- Visual fixes on the settings page
- New and last alpha player added to the list
- Added Zamao to README credits
- New look for the F.A.Q. page on the website
- Finally handled the session name of a session
- Patched ghost player issue when spam-clicking "Create Session"
- Removed home page from the application
- Patched translation on the login page

### 0.2.1-alpha
- Now uses mouse macros instead of keyboard for better compatibility
- New look for the preferences page
- Added authentication to the application for security purposes
- Added proxy token provider for improved server location research
- Added a preference parameter for automatic launch (enable/disable)
- Patched navigation tooltip translation issue
- Added a new context menu (right-click on a user) to manage master roles and kick options
- Added a new page to the website: FAQ

### 0.1.5-alpha
- Added a sound countdown to help console players with better click sync
- Added auto language detection for the website
- Patched the color of the SoT server, which was not truly random
- Added a save bar on the preferences page for better UI/UX
- New system of icons for Xbox and PlayStation players
- Added color indicators to the player list to highlight the app owner
- Added confirmation modal for launching countdown when not everyone is ready
- Added confirmation modal when a player tries to leave a session
- Changed the color of the offline status
- Ordered servers by player count

### 0.1.4-alpha
- Fixed SoT server not found when port = 3000
- Patched developer mode button click area
- Added temporary app home page
- Patched game status visual size inconsistency
- Users no longer get disconnected from a session when switching pages in the app
- Session ID is now clickable to copy
- Added HTTP headers for the website
- Updated translations

### 0.1.3-alpha
- Renamed frontend folder to "webapp"
- Refused player connections to sessions if the client is outdated
- Added a "keep-alive" socket message to prevent players from being disconnected while AFK
- Added username maximum length security
- Released website!

### 0.1.2-alpha
- Fixed focus issues when switching between apps
- Patched issue where players were falsely banned from the server

### 0.1.1-alpha
- Increased pipeline execution speed
- Added copy button for session ID
- "Join a session" input will now only accept uppercase characters
- Improved logic for the "Raise the Anchor" button
- Disconnected players on socket close

### 0.1.0-alpha
- Initial release of Better Fleet
- Core functionalities implemented
- Basic user interface designed
- Initial deployment setup and documentation
