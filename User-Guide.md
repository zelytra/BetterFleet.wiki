# User Guide

BetterFleet helps you and your friends land on the **same *Sea of Thieves* server** so you can meet up and form an alliance. This page walks through installing and using it. New to the alliance concept? See **[How to create an alliance](Alliance-Sea-Of-Thieves)** ([FR](FR-Alliance-Sea-Of-Thieves)).

## 1. Install

Download BetterFleet from **https://betterfleet.fr**: the download page detects your system and offers the right package. Every package is also on the [GitHub releases](https://github.com/zelytra/BetterFleet/releases).

**Windows**
1. Run the installer. It asks for administrator rights **once**, to install BetterFleet for all users in `C:\Program Files\BetterFleet` together with its small capture service, **BetterFleet Capture**, which is what lets the app see which server you are on.
2. Launch BetterFleet. It runs as a **normal user**: no UAC prompt at launch.
3. Updates are offered inside the app. Installing one asks for administrator rights again, for the same reason as step 1.

> Coming from 2.3.x? The first update moves your install to `C:\Program Files\BetterFleet` on its own, and keeps your settings.

**Linux**: install the package for your distribution. The download page gives the one-line command.
- **Debian / Ubuntu**: the `.deb`.
- **Fedora**: the `.rpm`.
- **Arch**: the pacman package (`.pkg.tar.zst`).

Each package sets up the small capture helper for you, so there is nothing to configure. BetterFleet runs on X11, or on Wayland through XWayland, and detects the game under **Proton**.

> Each PC player runs their own copy. **Console players** (Xbox / PlayStation) don't install anything: a PC crewmate invites them and they join from a phone browser (see [§5](#5-console-players-join-from-a-phone)).

## 2. Sign in

On first launch, click **Sign in**: BetterFleet opens the sign-in page **in your browser**. Create a **BetterFleet account** there (username, email and password) or sign in with yours, then come back to the app. It is separate from your Xbox login.

You stay signed in across restarts. Forgot your password? Use **"Forgot password?"** on the sign-in page to get a reset link by email.

## 3. Create or join a session

A **session** is your group's meeting room in BetterFleet.

- **Create a session**: pick **Public** (listed in the browser, anyone can join) or **Private** (join by code only). As the creator you're the **master**: you can rename the session, choose a banner, set it public or private, and start the countdown.
- **Join a public session**: open the **session browser**, pick a crew from the list, and join. **No code needed**.
- **Join a private session**: enter the **code** the master shared with you.

Crewmates fade into the list as they join, and out as they leave.

## 4. Get on the same server

This is the core loop:

1. Everyone joins the same BetterFleet session.
2. In *Sea of Thieves*, everyone goes to the **"Raise the Anchor"** menu.
3. Each player marks themselves **Ready** in BetterFleet.
4. The **master** starts the **countdown**, or ticks **Auto set sails** in the lobby to start it as soon as every player is ready. There's an optional **sound countdown** to help everyone (including console players) click in sync.
5. On zero, everyone clicks **"Raise the Anchor"** at the same moment. On Windows the app can click it for you: **Settings → Assisted launch**. On Linux you click it yourself: Wayland blocks the synthetic click, and the app reminds you.
6. Once you load in, BetterFleet detects each player's server and **groups everyone who landed together** under the same server card, with each player's **boat-size icon** (Sloop / Brigantine / Galleon).
7. Not everyone together? Repeat from step 2 until the whole fleet shares one server. When two or more of you land together, an **"alliance formed"** card sums it up (tries, crew size, time), with a **copy for Discord** button.

## 5. Console players: join from a phone

No PC? No problem: Xbox and PlayStation players can join a crew's alliance straight from a phone browser.

1. A crewmate on PC creates a session (see §3) and, in the lobby, taps **Invite console players** to copy an invite link (or reads out the session code).
2. On your phone, open that link, or go to **https://betterfleet.fr**, enter the session code, pick a name and your console, and tap **Join**.
3. You land in the mobile lobby and watch the crew fill up: the server each player is on, who's **ready**, and the shared **countdown**.
4. When the countdown hits zero, hit **Set Sail** in the game at the same moment as the rest of the crew.

The mobile lobby mirrors the PC session live, and console players appear in the PC app like any other crewmate. It stays open as long as a PC player is in the session; once the crew disbands you get an end screen with a button to join another.

## 6. In-game overlay

Press **Ctrl+Shift+O** (or tick **Settings → In-game overlay**) to open a small always-on-top window that mirrors the session **over the game**. Run *Sea of Thieves* in **borderless windowed** mode so it can stay on top. Prefer a different key combination? Rebind the shortcut in **Settings → In-game overlay**.

At a glance, in your app language:

- **Server cards**: hash and region flag, with every pirate on them and their **Ready** state.
- **Players without a server yet** are listed above the cards, you first, so your row is always in reach.
- The header shows the session's **attempt count**, which stays visible during the countdown.
- Click **your own Ready badge** in the overlay to toggle it, exactly like the button in the app.
- During the launch **countdown** the overlay switches to the timer; the countdown sound keeps playing even while the game has the focus.

Drag it by its header, resize it (the list scrolls when the session outgrows it): it remembers its **position, size and screen** across restarts, and closes together with the app. On Linux the overlay stays above the game on X11; a game in exclusive fullscreen can still cover it, so use borderless windowed there too.

## 7. Settings

From the app you can set: your **language**, **platform** and **boat size**, the **banner** your hosted sessions carry (or shuffle them), **sound** on/off and volume, **assisted launch** (the automatic "Raise the Anchor" click, Windows only), the **in-game overlay** (and its **keyboard shortcut**), **Discord Rich Presence** on/off, the **alliance recap card** on/off, the **best-time hint** on/off (the "best window" suggestion in the lobby), and whether you contribute to the **anonymous alliance statistics** (on by default, see below). Preferences are saved locally.

## 8. Alliance statistics

**https://betterfleet.fr/statistics** shows how alliance forming actually goes across the community: overall convergence rate, average tries, the best hours to attempt one (day × hour heatmap, UTC), daily activity, server regions, and a globe of where players are. Everything is **anonymous and aggregated**: each data point is just the outcome of one countdown (regions, servers found, success), never who was there.

Prefer not to contribute? Untick **anonymous alliance statistics** in the app settings: sessions you host stop being counted.

## Something wrong?

- Check the **[FAQ & Troubleshooting](FAQ)** first.
- **On Windows, a banner says server detection is offline?** The capture service is missing, stopped or out of date: re-run the BetterFleet installer to repair it.
- If detection stays silent in game, the app **offers a guided diagnostic** once: accept it, and it captures what it needs and pre-fills a report. You can also send a report any time from the app's **report page**.
- Or reach out on **[Discord](https://discord.gg/eSvjV7cJ3e)**.
