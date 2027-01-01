# Changelog

Newest first. Versions are git tags; `main` between tags is unreleased.

---

## v1.0.1 — 2027-01-01

### Added

- **The Webcam tile is a small mirror** (Windows 11): while the phone is the camera, you see yourself on the tile. The picture that
  apps on the PC get does not change.
- **You choose the size of a new tile** on a small map of the deck. The same map resizes a tile you already have.

### Changed

- Studio on the phone: bigger cells to press, and no numbers to type for the size.
- Webcam and VPN: with a VPN on, the PC keeps giving the phone its home address (Windows), and the phone says when a VPN may be in the way.

### Fixed

- A tile kept its old name, such as "Screenshot", after you changed what it does.

---

## v1.0.0 — 2026-12-31

IT-Deck is now **IT-Deck NOVA**, rewritten in Rust, with an app for macOS.

### Added

- **macOS app** (macOS 11 and later).
- **Dictation:** tap a tile or press a shortcut and speak, the words appear where the cursor is. English, Russian and
  Ukrainian, recognised on the computer.
- **The island:** a small bar with the track and its buttons, which also shows dictation.
- **Sound and games** on Windows: the volume of each program, sound profiles, music that goes down while people talk, and
  cards that can be pulled out onto the desktop.
- **New tiles:** AI agents, Agent limits, OBS, Volume meter and your own GIF, picture or video.
- **Quiet an app** tile (Windows): choose a program that has sound, then mute it or set its volume, all on the phone.
- **A short sound** with the messages of AI agents. The gear on the phone and Studio switch it off.
- **14 ready decks** and **ten palettes** for the deck, twelve for the window.

### Changed

- A new window: choose the deck or the deck with the webcam, scan the code, done.
- **Audio output** opens the list of devices, each with its picture.
- The webcam streams up to 720p at 30 fps without a key. A key from the author unlocks 1080p, 60 fps
  and the option to hide the watermark.
- The camera is called **IT-Deck NOVA Camera**. Choose it once again in your apps.
- Weather comes from MET Norway, and cities are looked up offline.
- Settings are kept in a new folder, `ITDeck-rs`.
- New terms: free to use, all rights reserved. Versions before 1.0.0 stay under their old licence.

---

## v0.7.0 — 2026-10-28

### Added

- **Mic input** tile: switches between the PC's microphones. Switching also
  moves the Communications microphone, so a call follows it.
- **Mic volume** tile: a slider for the microphone level.
- **App volume** tile: a slider for one app's volume. Pick the app from the
  ones playing sound now, or type its exe name. It is dimmed while the app is
  not playing sound.
- **Now playing** widget: the track playing on the PC, with previous,
  play/pause and next buttons.
- **Scene** tile: presses several tiles in order with one tap. A scene's steps
  come with its deck file and are remapped on import. A step on an Audio
  output or Mic input tile can switch to a chosen device instead of pressing.

- **Trusted HTTPS address** `<id>.lan.itegin.com`: the deck opens on a publicly
  trusted certificate, so the webcam needs no certificate profile. The QR code
  opens the setup page, which uses the trusted address when it works and falls
  back to the local certificate otherwise (that certificate stays as a
  fallback). An existing install shows one "new address" card. Opt out with
  `DOMAIN_CERT=0` in `config.env`.
  Nothing is sent to itegin.com, and no certificate is ordered, until the first
  webcam use ("Install camera" or the phone's webcam button). The service
  deletes an install after 180 days without contact; the PC then registers again
  (a new address) on its next webcam use.

- **IT-Deck key.** A key from the author (Settings → IT-Deck key, then Save
  changes) unlocks 1080p, 60 fps and turning the `[IT-Deck]` mark Off (More →
  watermark; On stays the default and applies from the next camera start),
  and every locked feature added later. It is one signed text: nothing is
  checked online per use, and it works offline and after a reinstall. While a
  key is saved, IT-Deck fetches a signed list of withdrawn keys from itegin.com
  at start; if that fails, the key keeps working.

### Changed

- **Random tokens on a new install.** The phone token and the agent token are
  made at first start, written like `k7m2-xp9d` (typed on a phone, the dash,
  spaces and capitals don't matter). The QR code and **Copy link** carry the
  phone token, **Open Studio** signs Studio in by itself, and both tokens are in
  the IT-Deck window (Settings) and Studio → Access, each with **Copy**. An
  existing install is not changed: if it still uses `admin`, the window and
  Studio → Access say "Default token — change it". In the window, Settings
  lets you type either token or **Generate** one; one **Save changes** button
  for the whole window applies it. Ten wrong tokens in a minute from one
  device lock it out for a minute.
- **One Save changes button in the window's Settings.** Start with Windows, the
  language and the tokens are edits until you press it; it is live only while
  something differs, and closing Settings with unsaved edits asks first. The
  language hint (it applies after IT-Deck restarts) is always visible.
- **Only IT-Deck's own addresses are answered.** The Host must be an IP,
  `localhost` or the install's own `<id>.lan.itegin.com`; any other name gets
  403 (a website can no longer reach the deck by pointing its own name at your
  PC). A device reached as `my-pc.local` stops working: use the IP address.
- **The deck list needs a token.** `GET /api/workspaces` (every tile's
  settings) is no longer open to the whole network.
- **itdeck-lan** counts an IPv6 client by its /64 for rate limits, and prunes
  records not heard from in 180 days once a day, not only at start.
- **Privacy notice** names what Google's icon service and the address
  service's order records receive.
- **Project links.** Studio's header and the PC window have **Support the
  project** and **Project site** buttons (purple, the logo's colour). Studio's
  footer shows the copyright line and a Privacy link.
- **Privacy notice.** `PRIVACY.md` (and `PRIVACY.ru.md`) lists every request
  IT-Deck makes and how to turn each one off.
- **Webcam limit:** the stream is at most 720p at 30 fps, always with the
  [IT-Deck] watermark. 1080p, 60 fps and removing the watermark stay in the
  quality settings, locked and tagged "Coming later". A 1080p or 60 fps choice
  saved by an older version becomes 720p30.
- **A fresh install now picks port `6767`** (HTTPS: the next free one, `6768`).
  Existing installs keep the port in their `config.env`, so phone links don't
  change.
- **Start with Windows** now starts IT-Deck minimised to the taskbar instead of
  opening its window at sign-in. Launching `ITDeck.exe` again brings up the
  running window instead of the "already running" error. An existing
  start-with-Windows setting is upgraded on the first start.
- **The offline clock looks like a StandBy clock.** When IT-Deck or the agent
  is gone, the deck shows the time and the date side by side on a black
  screen (stacked in portrait), whatever the theme. The weather is no longer
  shown there.

- **Origin check:** a WebSocket from another web origin is refused.
- **Faster start:** the window opens at once, and the port check is instant.
- **Smaller exe:** about 27.5 MB, built from one spec file. Releases carry a
  `SHA256SUMS` file.
- **Lower CPU and battery use:** the agent reads only what is on the deck and
  sends only changes; a tile press no longer writes to disk; responses are
  gzipped; the phone loads about 31% less at start; Liquid Glass has no blur.
- **Webcam:** drops to 1 fps while no app uses the camera; a one-time Auto-Lock
  hint; the label shows the real resolution; faster recovery after packet loss.
- **Studio** makes fewer agent calls while you edit.
- **Removed** the unused screenshot upload endpoint.

### Fixed

- **iPhone: the deck loads the new app after an update.** Safari could keep
  an old script from before the update, and the webcam screen then failed to
  load. The pages now fetch their scripts and styles under a new address
  whenever any of them changes.
- **Webcam: a VPN blocking the helper is named.** A VPN in TUN mode can stop
  itdeck-cam from connecting to IT-Deck. The phone no longer asks to "Install
  camera"; it says the PC could not start the webcam, and the IT-Deck window
  shows what to exclude in the VPN. The helper now runs from
  `%LOCALAPPDATA%\IT-Deck\bin\itdeck-cam.exe`, a path a VPN can exclude, not
  from a temporary folder that changes at every start.
- **Phone: a rejected token backs off.** The deck no longer reloads every
  second; it waits longer between tries.
- **Phone: a frozen connection is replaced.** Coming back to the deck after
  more than 3 s replaces a socket that iOS froze silently. A connection stuck
  connecting is dropped after 8 s.
- **Phone: no connection is reported.** A press or Send text with no connection
  shows "No connection to IT-Deck" instead of doing nothing. The text sheet
  stays open.
- **Phone: a failed refresh keeps the deck.** The deck stays on screen and the
  refresh retries.
- **Phone: sliders stay under the finger.** A slider no longer jumps back while
  you drag it.
- **Phone: a scene with broken data** ends in an error instead of hanging.
- **Studio: "Ask before running"** can be turned off and shows the real setting.
- **Studio: the preview matches the phone.** The tile text colour in the
  preview is the same as on the phone.
- **Studio: Delete tile and Compact layout confirm** in a Graphite dialog.
- **Studio: a late save** no longer closes another tile's editor.
- **Studio's replies** (Start Menu list, icons, devices) are no longer sent to
  every phone.
- **A malformed request from a phone is refused** instead of breaking its
  connection.
- **One failing startup step** no longer stops IT-Deck from starting.
- **The VPN tile** is added to the first deck, not to deck 1 by id.
- **The HTTPS key and certificate** are written safely and re-issued if they
  don't match.
- **Webcam: fewer debug files.** No debug snapshot is written every 10 s.
  `itdeck-cam.log` rotates at 5 MB and gets a stats line every 10 s, or at once
  on loss, size change, start or idle.
- **PC window: its own checks ignore the system proxy.** `config.env` keeps
  hand-added keys such as `UPDATE_CHECK=0` and reads cp1251 files.
- **PC window: ports and startup.** A busy port is no longer picked. Startup
  failures show a message.
- **PC window: desktop shortcut.** It follows the real Desktop (OneDrive too)
  and is only created on first run.
- **PC window: Remove IT-Deck** deletes only IT-Deck's own files from a custom
  data folder.
- **PC window: New PIN** no longer freezes the window. Paths with `#` or `%`
  work. Exit also stops the webcam helper.
- **Agent: a malformed command can't crash it.** Volume is clamped to 0–100
  with a plain error. The VPN toggle expands `%VAR%` in its path.
- **Agent: the legacy scheduled task** runs at normal priority and on battery.
- **Agent: requirements** say Python 3.10–3.12.

---

## v0.6.1 — 2026-10-19

### Added

- **Six deck templates** in Studio's Decks dialog: Home, Streamer, Work,
  Gamer, Calls, and Music & video. A new install starts with Home, which has a
  quick-launch bar.

### Changed

- **The Webcam tile is 2 wide** and turns the on-air red while streaming, with
  the quality ("On air · 720p") under its name.
- **Keycap is the default theme.** A theme you picked stays.
- **README screenshots** show the deck held sideways in Keycap; the webcam
  setup steps are one picture.
- **The Home Screen icon is the pixel `[IT]`.** Add the deck to the Home
  Screen again to see it.
- **A 10-second webcam demo** at the top of the README's webcam section.

### Fixed

- **Shut down asks first again.** On a deck held sideways the Run / Cancel
  sheet opened under the finger, and the same tap pressed Run. A sheet now
  counts only presses that start on it, and Cancel has the keyboard focus.

## v0.6.0 — 2026-10-17

### Added

- **The Keycap tile theme.** Tiles look like mechanical keycaps, with an LED
  dot that lights in the state colour.
- **A watermark on the webcam.** Every frame the virtual camera sends carries
  a small `[IT-Deck]` mark.
- **A webcam page in the tour.** The first-run tour shows how to install the
  camera, set up the phone and pick IT-Deck Camera in a video app.
- **A Webcam section in Studio's guide.**
- **A first-time hint on the phone's Webcam screen**: three short steps from
  installing the camera on the PC to choosing it in Discord, Zoom or OBS.
- **A language choice in the PC window's Settings**: As in Windows, English or
  Русский. It applies after IT-Deck restarts.
- **A "Set up phone" QR code** in the PC window, for the certificate page.

- **Webcam setup from the PC window.** A Webcam card with three steps:
  Install camera, Set up phone, Check in Windows Camera. It ticks as each
  step completes and shows "Update camera" when the driver is older.
- **The deck on the Home Screen with the camera.** Setup ends on "Open the
  deck", then Share, Add to Home Screen; the old icon can be deleted.
- **The deck offers Start when an app opens IT-Deck Camera.**
- **Streams stop by themselves** 15 s after the last app closes the camera.
- **A placeholder in the camera** while nobody streams: "Open the deck on your
  phone and press Start".

### Changed

- **Webcam tile:** tap starts or stops, long press opens the Webcam screen.
  The Webcam screen shows the essentials, with the rest under More.
- **Graphite look everywhere.** The phone, Studio and the setup pages follow
  light and dark.
- **A new logo.** The keycap is the app and Home Screen icon. The pixel `[IT]`
  favicon sits in every header next to "IT-Deck". The camera placeholder shows
  the logo in colour.
- **A beginner README** with a picture for every setup step.
- **A new PC window.** It opens on what is happening right now: open decks,
  the Windows agent and the camera, live. Rare actions (start with Windows,
  PIN, token, uninstall) moved into Settings.
- **A new Webcam screen** on the phone: a tighter layout that fits the preview,
  the controls and the status together.
- **A clearer phone certificate setup page**, step by step with the iPhone
  screens drawn.
- **A larger webcam watermark**: 3.4% of the frame height, was 2.6%.
- **"Update camera" only when the camera changed.** Native builds are
  reproducible, so an unchanged camera DLL is not offered again.

### Fixed

- **The phone header wraps its controls** to a second row on narrow phones.
- **12-hour clock:** AM/PM is drawn smaller.
- **Studio:** primary and danger buttons show their text again.
- **The Webcam screen's Deck button** is a 44 px pill.
- **Settings:** no empty gap under "New phone token".
- **The link field** in the PC window fits the whole link.
- **The http deck's camera** offers "Set up webcam", which opens the setup page.

### Removed

- **The camera test page** (`camtest`) and its report to the PC.

---

## v0.5.9 — 2026-10-16

### Added

- **The phone as a webcam.** The deck streams its camera over WebRTC to
  `itdeck-cam.exe` on the PC, which decodes the H.264 on the GPU and feeds
  **IT-Deck Camera**, a Windows 11 virtual camera that video apps list like
  any webcam. The camera is installed once from the PC window (Windows asks
  for administrator rights) and stays listed even when IT-Deck is closed;
  until the phone streams it shows a dark placeholder. `itdeck-cam.exe` runs
  only while a phone streams, so a camera that is off costs nothing. Built in
  GitHub Actions and bundled into ITDeck.exe.
- **Smooth while a game runs.** Frames reach the camera on their own thread
  and are read back from the GPU without waiting on it, so a busy GPU no
  longer drops the stream to 16 fps or adds lag (measured: 29–31 fps at
  720p30 with a game running).
- **Webcam screen on the deck**, opened by the camera button next to
  "Switch deck": a live preview, Start/Stop, front or back camera, quality
  from 480p to 1080p at 20/24/30/60 fps (front camera, 720p 30 fps by
  default), mirror, rotate left/right and reset, and what the PC receives.
  The stream keeps running after you go back to the deck; a dot on the button
  shows it is live. The picture stays upright however the phone lies.
- **Webcam tile.** A tap starts or stops the stream; a long press opens a
  quick menu: switch camera, mirror, lower or higher quality, all settings.
- **HTTPS for the webcam only.** A phone allows the camera only on a secure
  page, so IT-Deck also serves the deck over HTTPS on a second port
  (`HTTPS_PORT` in `config.env`, picked once like `SERVER_PORT`), with its own
  small certificate authority (it may only sign for private network
  addresses) and a certificate for this PC's addresses, re-issued when they
  change. `/setup.html` installs it on the phone once (a profile on iPhone, a
  .crt on Android) and opens the https deck. The plain-http deck is
  unchanged.
- **Camera test page** (`/camtest.html`): what the phone's cameras and
  encoder deliver, with a report saved in the logs folder.

---

## v0.5.8 — 2026-09-26

### Added

- **Decks can be managed.** Studio's Decks dialog lists every deck in the
  phone's order, with ↑/↓, Rename, Download and Delete on each. Deleting asks
  in the row itself, naming the deck and its tile count, and the last deck
  can't be deleted. "Empty deck" adds a blank one with the current grid and
  goes straight to naming it. Before this, a deck added from a template or a
  file could never be removed.
- **Swiping between decks can be turned off** ("On the phone" in the Decks
  dialog), for anyone whose thumb keeps changing the deck by accident. The
  dots still switch. It is one server setting, so it applies to every phone.

### Changed

- **The deck dots take no room.** They sat in a row of their own under the
  header and took 28px of height from every deck; they now sit in the empty
  strip above the first row of tiles, which get that height back.
- A phone that reconnects (after sleep, say) reloads its decks and the swipe
  setting, so nothing changed in Studio meanwhile is missed.
- A phone whose deck was deleted moves to the deck that took its place,
  instead of showing the deck picker.
- A new deck whose name is taken gets numbered (`New deck (2)`), as an
  import already did, and its grid size is bounded like a deck file's.
- **Licence notes cleaned up.** The licence is unchanged (PolyForm
  Noncommercial); the notes on what a paid edition would need are gone from
  `THIRD-PARTY-NOTICES.md`, and the README says commercial use is by agreement
  with the author only.

---

## v0.5.7 — 2026-09-24

**The public release.** It includes the internal milestones v0.5.2 to
v0.5.6 below; an install on v0.5.1 updates straight to it and keeps its
tiles, decks and tokens.

### Fixed

- The tutorial and What's new overlays showed an empty black window and
  stuttered on every page turn. They now sit on Studio's own background,
  with its purple and teal glows. The card keeps one size across pages,
  Back stays in place (greyed on page 1, left of the main button), and a
  page turn changes only text.
- Studio could not save anything once its saved agent token had non-Latin
  letters in it (typed in the Russian layout): every save said "can't reach
  IT-Deck". It now drops that token, says why, and asks again.
- Closing the tutorial or What's new in the PC window revealed the main
  screen in visible strips for a fraction of a second. The screen is now
  rebuilt under a snapshot and appears in one frame; the rounded panels
  and buttons also draw several times faster.

### Changed

- README (EN/RU) covers everything since v0.5.1: the new tiles, several
  decks, tokens, being easy on games and settings surviving updates.
- **NirSoft's `readme.txt` ships with SoundVolumeView.** It is committed next
  to the exe in `agents/windows/tools/` and bundled into `ITDeck.exe` by both
  `build.ps1` and the release workflow, so the NirSoft package goes out
  complete.

---

## v0.5.6 — 2026-09-24

Internal milestone; published together with the rest as v0.5.7.

### Added

- **The PC window looks like Studio.** Studio's own dark Liquid Glass tokens
  (a test reads them back from the CSS), with rounded panels, buttons and
  fields drawn as antialiased images, Studio's accent badge, setup-card
  update notice, `.btn` styles and focus ring. Without Pillow it falls back
  to flat colours.
- **Game and launcher logos:** Valorant, League of Legends, Riot Games,
  Counter-Strike, Dota 2, PUBG, Fortnite, Roblox, Rockstar Games, FACEIT,
  Epic Games, Battle.net, EA, Ubisoft, GOG and PlayStation. Installed games
  pick them up by name.
- **`LICENSE`** (PolyForm Noncommercial 1.0.0) and
  **`THIRD-PARTY-NOTICES.md`**, which lists what is bundled or used and on
  what terms, plus what would have to change before charging money. Both
  are attached to a published release.
- The weather widget's setup credits Open-Meteo (CC BY 4.0), as its data
  licence requires.

### Changed

- The window follows `config.env` by its modification time: one `stat()`
  every 2 s instead of a read and parse.

---

## v0.5.5 — 2026-09-24

Internal milestone; published together with the rest as v0.5.7.

### Added

- **PC load widget.** CPU and memory as bars, network speed as text, live
  on the phone. It is read only while a phone is looking, like all the
  deck's state.
- **Decks as files.** Studio → **Decks** can:
  - download the deck on screen as a file;
  - add a deck from a file;
  - start one from a template (Streamer, Work).

  An import always creates a new deck. It is checked by the same rules as a
  tile saved in Studio, and a bad file adds nothing.
- **Swipe between decks** on the phone, with dots under the header that
  show where you are and switch decks with a tap.

### Changed

- A finger that moves more than a few pixels on a tile no longer presses
  it. It is treated as a drag, which is also what lets a swipe start on a
  tile.
- Widgets can subscribe to the agent's live state (`ctx.onState`). The clock
  is unaffected.

---

## v0.5.4 — 2026-09-24

Internal milestone; published together with later work as v0.5.7.

### Added

- **Hotkey tile.** It presses a key combination on the PC, such as
  `ctrl+shift+m` for Discord's mute, `alt+tab` or `win+d`. Some games and
  anti-cheat systems ignore synthetic keys by design.
- **Media key tile:** play/pause, next, previous, stop, volume up/down, for
  whatever is playing.
- **Power tile:** lock, sleep, restart or shut down. It asks "Run?" on the
  phone first.
- **Send text tile.** Type on the phone and it lands on the PC's clipboard,
  ready to paste (up to 100,000 characters).
- **"Ask before running"** is an option for any tile, under More settings in
  Studio. It is on by default for Power, Program on/off and Close agent, so
  a mis-tap can no longer stop the VPN (tech debt #21).

### Tests

- A new check ties every Studio tile type to an agent command, an icon and
  its strings, so a tile can't ship half-wired.

---

## v0.5.3 — 2026-09-24

Internal milestone; published together with later work as v0.5.7.

### Added

- **Change the tokens without editing files.**
  - Studio → **Access** shows the phone token and changes either token. It
    has a **Random PIN** button.
  - The IT-Deck window gets a **New phone PIN** button.
  - Changes apply immediately. Phones on the old token are signed out and
    ask for the new one once; Studio switches to its new token by itself;
    the window's link and QR code update within two seconds.
  - A legacy Docker install shows the tokens read-only; they live in `.env`
    on the server.
- **"What's new" after an update.**
  - The IT-Deck window shows a short card once per version: "Got it" and
    "All changes".
  - Studio has a quiet **What's new** button with a dot until it has been
    opened.
  - New installs see the tour instead. The phone never shows it.
  - The notes live in `frontend/whats-new.json`, and a release is refused
    without an entry for its version.
- **Start with Windows**: a checkbox in the IT-Deck window, off by default.
  Uninstall removes it.

---

## v0.5.2 — 2026-09-24

Internal milestone; published together with later work as v0.5.7.

A full audit of the backend, agent, frontend, launcher and infrastructure. No
feature was removed. Nothing changes for a deck that was already working; the
fixes are for the situations below. Details are in `docs/ARCHITECTURE.md` and
the Tech Reference §3, §5 and §12.

### Bug fixes

- **An agent that restarted was reported offline while it was connected.**
  The old connection's cleanup removed the new one, so every tap answered
  "agent offline" until the next restart.
- **A tile named "Spotify" (or "Lights", "Sleep PC") was deleted on every
  start, and one named "Camera" was turned into a mic button.** Old startup
  clean-ups matched on the name alone.
- **Deleted or renamed built-in tiles came back on restart** (Headphones,
  Audio Switch, Screenshot, VPN, Close Agent). Each built-in insert now runs
  once per database.
- **Tiles looked live while the agent was away** after any Studio edit. The
  grey "offline" look now survives a redraw.
- **The phone could take up to 30 s to reconnect** after being picked up.
  It now reconnects as soon as the page is visible again or the network
  returns.
- **After a backend restart, the agent could wait 30 s to reconnect.** It
  now retries after 1 s when the connection had been working.
- **One bad message could drop the agent's connection**, e.g. an
  unparseable site address for a site icon. Every command now gets an
  answer, error or not.
- **A PC with no microphone sent no state at all.** One failing reading
  used to throw away the whole update; each value is now read on its own.
- Failed sends to the agent are answered "agent offline" at once instead of
  after a 5 s timeout. Unknown commands get an error reply instead of none.
- Editing a tile with an empty width or height returned a server error
  instead of a clear message.
- With browser storage blocked, the deck did not load at all.
- Uninstall left files and firewall rules behind, and no desktop shortcut
  was made, when the Windows user name contained an apostrophe.
- The deck works behind the HTTPS proxy from the Ansible playbook (the
  WebSocket used `ws://` on an `https://` page).

### Security

- The phone can no longer send arbitrary agent commands through the
  long-press override; only Force Stop is accepted.
- The client token no longer appears in `backend.log` (the dashboard link
  carries it as `?token=`).
- Tokens are compared in constant time, in one place (`backend/app/auth.py`).
- A tile's settings must be a JSON object; other JSON is refused on save.

### Performance

- **IT-Deck stays out of a game's way.**
  - While no phone or PC browser has the deck open, the agent stops reading
    audio and VPN state. It starts again the moment one connects.
  - The backend and the agent's working thread run at below-normal priority.
    Programs launched from a tile still start at normal priority.
- The VPN tile's state no longer walks the process list every second.
- `backend.log` no longer gets a line every second from the agent's state
  updates (tens of MB a day). The launcher rolls each log to `.1` past 5 MB.
- The SQLite `synchronous=NORMAL` setting now applies to every connection,
  not just the first.

### Refactoring

- Both WebSocket endpoints share one handshake and frame reader
  (`backend/app/ws/protocol.py`); the agent's command dispatch is its own
  pure module (`agents/windows/dispatch.py`).
- Startup uses FastAPI's `lifespan` instead of the deprecated `on_event`.
- New `schema_migration` table (additive) records one-time data fixes.

### Infrastructure

- **A pushed version tag no longer publishes anything.**
  - It builds the exe and keeps it as a workflow artifact, and builds the
    Docker image without pushing it.
  - Releases are published by running the workflow by hand.
    `scripts/check_release.py` refuses a release whose version isn't bumped.
- CI gains a fast Linux job: ruff, pytest and the frontend checks.
  `pyproject.toml` holds the ruff and pytest settings.
- Docker: a `HEALTHCHECK`, a `.dockerignore`, and log rotation in
  `docker-compose.yml`. Successful health probes are not logged.
- `check.sh` updated for the quieter log.
- `.bat`/`.ps1` files check out with Windows line endings.
- The legacy Scheduled Task no longer stops the agent after 72 hours.

### Tests

- New: the WebSocket endpoints (including the reconnect race), the startup
  fixups on scratch databases, agent dispatch, input validation, and a check
  that the theme lists agree everywhere they are copied. 31 → 59 Python
  tests, 5 → 6 frontend tests.

---

## v0.5.1 — 2026-09-24

### Fixed

- **Tiles lost their state after a redraw.** A Studio edit re-renders the
  deck on the phone, and the backend only sends state when it *changes* — so
  a muted mic showed as live, VPN unlit, until something happened to change.
  The deck now remembers the last reported state and re-applies it after
  every redraw.

### Docs

- New README screenshots: the quick-launch bar in every theme, Studio with the
  bar, and the current window. README facts brought up to date (Close Agent,
  exe size, Studio's new controls, troubleshooting, status).

---

## v0.5.0 — 2026-09-24

### Added

- **A quick-launch bar.** Up to seven square buttons that sit outside the
  grid: along the bottom when the phone is upright, down the left side when it
  is sideways. Any 1×1 action can go there. Websites and programs added with
  **+ New tile** go there by default, and **Where** in Studio's step 4 moves a
  button between the bar and the grid. An empty bar takes no room, so an
  existing deck looks exactly as it did.
- **Website tiles.** They open any address in the PC's default browser, with
  one-tap presets: Telegram Web, Discord, WhatsApp, YouTube, ChatGPT, Gmail,
  GitHub and more. The browser keeps running after IT-Deck closes, the same
  as any program the deck starts.
- **Choose from installed programs.** Studio asks the PC for its Start Menu
  programs, so a program tile no longer needs a path typed in by hand. Picking
  one fills in the path, any launch arguments, the name and, for well-known
  apps, the logo. Microsoft Store apps (Claude, WhatsApp and the like) are in
  the list too; Force Stop refuses those rather than hitting Explorer, which
  is what starts them.
- **Four kinds of icon:** the built-in symbols, 21 one-colour logos (Chrome, Claude,
  Telegram, Discord, Steam, Spotify, OBS and others), up to three characters
  of text or an emoji, or the site's own icon, fetched by the PC.
- **A tour on first launch,** in the IT-Deck window on the PC and on the phone
  the first time it shows the deck. The PC one can be opened again with
  **Tutorial**.
- **A guide inside Studio:** seven short sections with pictures, in English
  and Russian. It opens by itself on the first visit and from **Guide** after
  that.
- **A Start the agent button** in the IT-Deck window. Before this, the Close
  Agent tile stopped the agent and the only way back was quitting and
  relaunching IT-Deck.

### Changed

- **The offline clock is a proper clock face.** When the PC end goes away,
  the clock drops its tile frame and shows seven-segment digits, like a
  bedside alarm clock.
- Program tiles accept `%APPDATA%`-style paths and launch arguments.
- **Updates reach the phone.** The deck's files are served with
  `Cache-Control: no-cache`, so a phone or Studio no longer runs a cached old
  script against a new page after IT-Deck is updated.
- **Tests run on GitHub Actions** for every push: the backend API, the
  agent's address checks and the frontend's pure logic (`tests/`).

---

## v0.4.6 — 2026-09-19

### Fixed

- **The uninstall button left the Windows Firewall rules behind.** Everything
  else it promised — the exe, the shortcut, the settings and tokens, the temp
  directory — was removed correctly in v0.4.5, but the one step that needs
  administrator rights quietly did nothing, so a later reinstall could still
  meet the old **Block** rules and look dead on the network.

  The elevated command was built as a string inside another string, and the
  outer shell mangled the filter before the elevated half could run it. It is
  a script file now. Measured on a disposable copy carrying two rules of its
  own: two rules before and two after in v0.4.5, two before and none after
  with this fix.

---

## v0.4.5 — 2026-09-19

### Added

- **A button that removes IT-Deck from the PC completely.** It is in step 3 of
  the window, and it deletes the exe, the Desktop shortcut, the settings,
  tokens and tile database, its Windows Firewall rules and the temp directory
  the exe unpacks into — which is everything IT-Deck ever writes; there is no
  registry key, service or scheduled task behind it.

  Deleting the exe by hand never removed the other four, and the firewall
  rules in particular are the reason a later reinstall can look dead on the
  network.

  It asks first, in a window that lists what is about to go. Cancel holds the
  focus and Enter is bound to it, so the reflex that dismisses a dialog cannot
  delete an install; the red button has to be aimed at.

---

## v0.4.4 — 2026-09-19

### Added

- **The deck becomes a clock when the PC end goes away.** Close the agent, or
  IT-Deck itself, and every tile on the deck is a button that cannot do
  anything — except the clock widget, which runs on the phone and keeps
  working. It now takes the whole screen for as long as that lasts, with a
  line saying whether the agent or the connection is what is missing. The
  tiles come back by themselves the moment the PC does; there is nothing to
  switch on or off, and a deck without a clock widget is unaffected.

  A deck opened *while* the agent was already down used to look perfectly
  live until a press timed out. It now knows straight away.

### Fixed

- **Ending IT-Deck in Task Manager left the backend and the agent running**,
  and Windows put up a modal **"Failed to remove temporary directory"**
  warning. The same dialog v0.4.3 fixed for shutdown, reached from the one
  direction no code of ours can cover: "End task" terminates the process
  outright, so nothing IT-Deck could have written would have run.

  The backend and the agent now belong to a Windows job object that the
  kernel empties when IT-Deck's process ends, however it ends. Anything
  launched *from a tile* still survives IT-Deck closing — that rule is older
  than this fix and is now tested rather than assumed.

- **A second copy of IT-Deck damaged the running one.** The startup cleanup
  added in v0.4.3 deleted what it could out of a directory another copy was
  running from before failing on the file it could not touch — measured at 32
  files. It now renames a directory to claim it, which Windows refuses while
  anything inside is open, so a live copy is left alone entirely.

- **Starting IT-Deck twice now says so.** The second copy used to disappear a
  few seconds after launch with the reason buried in a log file. It now
  explains that the port is already in use, in a window, and stops.

- **A tile turned into the clock widget came back as the old tile.** Replacing
  the Terminal tile with "Clock & weather" in Studio and leaving its label
  alone held until the next restart, when a startup fixup rewrote the tile's
  type back and the deck — finding no widget of that type — drew the Terminal
  tile again. The fixups now only touch tiles that are still what they were
  seeded as, and a tile already broken this way is repaired on the next
  start.

---

## v0.4.3 — 2026-09-19

### Fixed

- **Windows still would not shut down.** v0.4.2 fixed the first half of this
  and left the second. IT-Deck now really does close itself, and the PC goes
  down.

  v0.4.2 answered Windows correctly but did its actual cleanup 150 ms later,
  on another thread. Windows does not wait that long — it terminates an app as
  soon as its windows have answered — so that cleanup never ran, and the
  backend and the agent were left running. Both are re-invocations of
  `ITDeck.exe` sharing its unpacked temp directory, so PyInstaller's launcher
  could not delete that directory and put up a modal **"Failed to remove
  temporary directory"** warning. A modal dialog during shutdown is a shutdown
  that never finishes — the same PC left on all night, for a different reason.

  The stop now happens before IT-Deck answers Windows, and waits for the
  backend and the agent to actually be gone rather than only asking them to
  go. Verified against a test that terminates IT-Deck the instant it answers,
  exactly as Windows does — the case v0.4.2 passed only because the earlier
  test was politely waiting for it.

- **Leftover unpack directories are cleaned up on start.** Every shutdown that
  killed IT-Deck before it could tidy up left ~90 MB in `%TEMP%\_MEIxxxxx`.
  This machine had 35 of them, 1.26 GB. Directories belonging to a running
  copy are never touched.

---

## v0.4.2 — 2026-09-19

### Fixed

- **Shutting Windows down with IT-Deck running left the PC switched on.**
  Windows stopped at the "this app is preventing you from shutting down"
  screen and waited for a click, so a PC that had been told to shut down
  stayed on all night. IT-Deck now closes itself the moment Windows says the
  session is ending — shutdown, restart or sign-out — and the machine goes
  down without asking anything.

  The cause was not the info window: Tk answers the shutdown query correctly
  on its own and never opens the Quit confirmation. It was PyInstaller's
  one-file launcher, which keeps a second, invisible process alive to delete
  the exe's unpacked temp directory and asks Windows to hold the shutdown
  while it waits for IT-Deck to exit — which IT-Deck never did, because
  nothing had ever told it to. See §10.8 of the tech reference.

---

## v0.4.1 — 2026-09-16

### Added

- **Widget tiles**, starting with **Clock & weather**: the phone's time and
  date, plus the current weather for a city picked in Studio (Open-Meteo, no
  API key, cached by the backend). It has a wide layout from 2×1 up. Any tile,
  Terminal included, can be turned into one from Studio.
- **Studio redesigned** in Liquid Glass: a live preview of the deck (click to
  edit, `+` to add, drag to move) and a step-by-step editor where you pick what
  a tile does from cards instead of typing command names and JSON. EN/RU.
- **The VPN path has its own setup card** at the top of Studio until it's set.

### Fixed

- Saving a tile in Studio no longer pins teal/red onto it, overriding the
  theme's colours.
- Pressing Enter in Studio's token prompt no longer cancels it.

---

## v0.4.0 — 2026-09-16

Batched on purpose: everything below landed on `main` without a tag and ships
as one release. The headline is that the window an installed copy shows you is
now a setup guide rather than a page of raw values -- and that it tells you
when something is wrong instead of looking fine regardless.

### Added

- **The info window is a three-step setup guide, with a QR code.** It used to
  show two bare URLs, a raw 32-character token and a log path, which told a
  brand-new user nothing — including the thing this project gets asked about
  most, that the VPN tile does nothing until it is given a path in Studio.
  Step one now carries a QR code of the dashboard URL, so the phone needs no
  typing at all; step two names the VPN tile explicitly and hides the agent
  token behind a button that says what it is for; step three explains what
  Minimize and Quit actually do. Verified by reading the rendered pixels back:
  the code is module-for-module identical to the matrix for the URL.
- **An update notice.** One request to the GitHub releases page at startup, on
  a background thread; if a newer version exists the window shows it with a
  Download button. Silent on every failure, and `UPDATE_CHECK=0` in
  `config.env` turns it off. Only the exe can be stale — the phone loads the
  deck from whatever build is running.
- The window lists this PC's other addresses under the link, which only the
  console used to print.

### Fixed

- **The address in the link (now the QR code) could be one no phone can
  reach.** It came from "which address would the OS route an external packet
  from" — that is the default route, and a running VPN owns the default route.
  IT-Deck ships a VPN tile, so this was aimed squarely at its own users:
  measured here, it offered the tunnel's 172.16.0.1/30 while the phone needed
  192.168.0.15. Addresses are now ranked (private range, subnet width, then a
  name hint) with the routed answer kept only as a tie-break.
- **An upgrade could leave you with no agent at all, permanently.** The agent
  exits with code 3 when another instance holds its singleton mutex, and the
  supervisor treated that as "stopped on purpose" and never retried — so if
  the outgoing install's agent was still shutting down when the new one
  started, the deck came up with a backend, a window and no agent, and nothing
  said so. Reproduced deliberately, fixed, and re-verified: it now retries
  with backoff and recovers on its own.
- **The status dot in the window is now real.** It reports whether the agent
  process is actually alive, and a line appears saying what stops working when
  it isn't. It used to be permanently green.
- **The window no longer sits on top of everything.** It set `-topmost` at
  startup and never cleared it, so it floated above browsers and full-screen
  games for its whole life. It now releases the flag after four seconds.
- **"Hide this window" destroyed the only interface IT-Deck has** — see
  v0.3.7; the button now minimizes, and both the update notice and the
  revealed token re-fit the window instead of pushing the Quit button off the
  bottom edge.
- **Logs were minutes stale.** Both child processes write to a file, and
  Python block-buffers a non-tty stdout. They line-buffer now, which matters
  more than usual since the window points users at those files by name.
- **The Mic tile's params and icon were reapplied on every startup**, silently
  reverting anything set on that tile in Studio. Same always-on-reapply bug
  already fixed for the Volume and Terminal tiles; the Mic row was missed.
- The Close Agent tile rendered without an icon — it is seeded as `power` and
  the icon set had no such key, exactly the omission `shield` had.
- The dashboard auto-selects the only deck instead of asking you to pick one
  of one, which is the first screen after scanning the QR on a fresh install.

### Performance

- The agent stopped doing ~100 COM calls a second to read one string: the
  default output device's name is cached against the endpoint id, so an
  unchanged device costs one cheap call. Verified identical output against the
  old implementation on real hardware — 23.8ms → 1.2ms per poll.
- `is_process_running("")` returns immediately instead of walking every
  process on the machine once a second, which is what a standalone install did
  until the VPN tile was configured.
- Smaller, all behaviour-identical: tile ink no longer re-parses two constant
  colours per tile per render, the deck appends every tile before reading any
  computed style, and the unused `onResult` fan-out, the unused pydantic
  models, `gen_icon.py` and an unreferenced `logo.svg` are gone.

---

## v0.3.7 — 2026-09-15

### Fixed

- **The VPN tile's silence finally has a diagnosis: UAC.** `CreateProcessW`
  on the maintainer's `v2RayTun.exe` fails with winerror 740
  (`ERROR_ELEVATION_REQUIRED`) every single time — the exe has no embedded
  manifest, but carries the per-user `RUNASADMIN` compatibility flag, and its
  running instance's token confirms it is elevated. Every press therefore fell
  through to the `os.startfile()` fallback, which puts a **UAC consent dialog
  on the PC** and waits for someone to answer it — which is also why a VPN
  press always came back at exactly the 2.0s launch budget. The press was
  being answered by a dialog nobody was standing in front of. The tile now
  says so, with the two ways out (clear the exe's "Run as administrator"
  flag, or run IT-Deck itself as administrator), instead of reporting a
  success no toast would ever show.
- **"Hide this window" destroyed the only interface IT-Deck has.** Since
  v0.3.6 the exe is built `--windowed`, so there is no console behind that
  window: destroying it left IT-Deck running with no way to see the
  connection URL again and no way to stop it short of Task Manager. The
  button now minimizes (and is labelled that way), and the title bar's X is
  wired to the same confirmed Quit as the button.

---

## v0.3.6 — 2026-09-15

### Fixed

- **IT-Deck no longer has a console at all, and Force Stop can no longer take
  it down.** Force Stop on the Terminal tile kept killing the launcher, the
  backend and the agent along with its target. A first attempt guarded the
  console host by walking its ancestors; it did not work, because
  `OpenConsole.exe`'s parent is `svchost.exe`, not the Windows Terminal it
  belongs to — there is no ancestry link to walk. So the coupling is removed
  instead of guarded: the exe is built `--windowed`, giving it no console and
  therefore no host process that anything can be asked to kill. Verified end
  to end — launch a terminal from the tile, Force Stop it, and IT-Deck and the
  VPN both keep running.
- Launcher output goes to `logs\launcher.log`, since a windowed build has no
  stdout. Only the launcher redirects — wiring it at module level first sent
  every uvicorn request line into `launcher.log` instead of `backend.log`.
- Child processes and the first-launch shortcut helper are spawned with
  `CREATE_NO_WINDOW`, so nothing flashes a console onto the desktop now that
  the parent has none to inherit.

This also retires the console-hiding workaround and the stray rectangle it
caused: there is nothing left to hide.

---

## v0.3.5 — 2026-09-15

Reported from a second machine, plus parity with the author's own deck.

### Fixed

- **Force Stop took IT-Deck down with its target.** `kill_process` matches by
  name and kills every match — and on Windows 11 the default console host is
  Windows Terminal, so a Force Stop on the Terminal tile killed the process
  hosting IT-Deck's own console and the launcher, backend and agent went with
  it. `kill_process` now refuses to touch a protected set: everything attached
  to our console, our own process and its ancestors, and the console host
  **and its ancestors** (under Windows Terminal the host is `OpenConsole.exe`
  whose parent is the `WindowsTerminal.exe` that would be matched by name).
  This makes Force Stop safe for IT-Deck, not safe in general — it still ends
  every other process with that name.
- **Tokens generated by a pre-v0.3.0 install are migrated to `admin`.** A
  fresh download on a new PC kept showing 32-hex tokens, because `config.env`
  was never regenerated. Only values matching the old generator's exact shape
  are rewritten, so a hand-picked secret survives. `SERVER_PORT` is
  deliberately left alone — moving it orphans the phone's stored token on top
  of the token change.

### Changed

- **The VPN tile is a `launch_app`, matching the reference deck.** It was a
  `process_toggle`, which needed params nothing seeded and stopped the VPN on
  its second press. An unconfigured tile now answers with what to set instead
  of failing or toggling. A `process_toggle` someone gave real params to is
  left exactly as it is.
- **Added the missing "Close Agent" tile** (`agent_shutdown`), which the
  reference deck has and standalone never seeded. Its cell is picked at run
  time from the first free one at or below the existing tiles — a fixed cell
  collided, because a fresh database and a migrated one lay the same tiles out
  in different rows. **After pressing it the agent stays stopped by design;
  quit IT-Deck from its window and relaunch to get it back.**

---

## v0.3.4 — 2026-09-15

### Fixed

- **Force Stop on the Terminal tile matched nothing.** It derives a process
  name from the launch path, which gives `wt.exe` — but `wt.exe` is a launcher
  alias and the process it starts is `WindowsTerminal.exe`, so a long-press →
  Force Stop killed nothing and still reported "ok". The tile now carries an
  explicit `process_name`. Introduced by v0.3.2's move to Windows Terminal.
- The Terminal fixup now upgrades installs sitting on *any* previous default,
  not just the original Notepad one, while still leaving a tile customised in
  Studio alone.

---

## v0.3.3 — 2026-09-15

**The first release that actually carries a downloadable `ITDeck.exe`.**
v0.3.2 added the workflow meant to build it and the workflow failed, so that
tag has no artifact. No application code changed between the two.

### Fixed

- **The release workflow now builds.** PyInstaller resolves a relative
  `--add-data` *source* against `--specpath`, not against the working
  directory — so with `--specpath standalone` it went looking for
  `standalone/frontend` and died with "Unable to find ... frontend".
  `build.ps1` never hit this because it has always passed absolute paths.
  The workflow does now too. Reproduced locally in a clean venv with the
  exact CI command, and confirmed fixed the same way before pushing.

---

## v0.3.2 — 2026-09-15

Second real-use pass. Also the release that added CI for a downloadable
`ITDeck.exe` — though that workflow failed on its first run, so this tag has
no artifact; see v0.3.3.

### Fixed

- **Launched apps are now fully detached from IT-Deck.** Closing or killing
  IT-Deck must never take down anything it started — the VPN client above
  all. Every launch goes through `CreateProcess` with `DETACHED_PROCESS |
  CREATE_NEW_PROCESS_GROUP | CREATE_BREAKAWAY_FROM_JOB`: no inherited console,
  its own process group, outside any job object. Verified by launching an app
  from a tile and then hard-killing all four IT-Deck processes — the app and
  the VPN both survived.
- **The VPN tile no longer reports `timeout` while the app starts anyway.**
  `os.startfile()` can take many seconds to return and it ran inline in the
  agent's receive loop, breaching the 5 s command budget. Launches now run on
  a worker thread with a 2 s budget; a fast failure still reports its real
  error, and a slow launch returns "ok" meaning *the launch was started*.
- **The stray rectangle on the desktop is gone.** It was the stub Windows
  draws for a minimized window with no taskbar button. The console is now
  hidden outright (`SW_HIDE`) rather than minimized.

### Changed

- **The Terminal tile opens Windows Terminal, not Notepad.** A tile named
  Terminal that opened a text editor was not useful. Existing installs are
  migrated — but only if the tile was still on the old Notepad default, so a
  tile repointed in Studio is left alone. `wt.exe` with `powershell.exe` as a
  fallback for machines without Windows Terminal.
- **The info window has a Quit button.** With the console hidden there is no
  taskbar button to restore and no way to press Ctrl+C, so the window is now
  the stop control. "Hide this window" and "Quit IT-Deck" are separate.
- **The version is shown in the info window and the console banner**, and now
  exists as a constant in code (`ITDECK_VERSION`) rather than only in git tags.

### Added

- **`.github/workflows/release.yml`** — builds `ITDeck.exe` on a `windows-latest`
  runner for every `v*.*.*` tag and attaches it to the GitHub release.
  Hand-runnable for tags that were already pushed without one.

### Known open

- One `access violation` from `comtypes` was seen in `agent.log`, on the last
  line, during process exit only. Noted, not investigated.
- The VPN "closes when IT-Deck closes" report was never reproduced. The
  isolation above is implemented because it is required, not because a
  mechanism was found — the one VPN death actually captured in a log was a
  toggle press doing what a toggle does.

---

## v0.3.1 — 2026-09-15

First real-use pass over standalone mode. Everything here came out of running
`ITDeck.exe` on an actual PC with an actual phone, not from reading the code.

### Fixed

- **The agent no longer dies on a backend restart.** Its reconnect loop caught
  only `(ConnectionClosed, OSError)`, but websockets' `InvalidHandshake` family
  derives from `WebSocketException`, **not** `OSError`. Any moment the backend
  answered an upgrade with something that wasn't a WebSocket — a restart, or
  the window before uvicorn mounts its routes, which standalone hits on *every*
  launch — killed the agent process outright instead of reconnecting.
- **The launcher now supervises the agent and respawns it** (2 s → 30 s
  backoff, reset after 60 s healthy), printing every restart to its console.
  Deliberate exits are left alone: `0` (the `agent_shutdown` tile) and `3`
  (`EXIT_ALREADY_RUNNING`, the singleton mutex). Code `3` rather than `0`
  because `start_agent.bat` pauses on a non-zero exit — that pause is how the
  legacy shortcut keeps its "already running" message readable.
- **The VPN tile could kill the VPN it was meant to report on.**
  `process_toggle` is a toggle, and the agent only learned its process name
  when a press arrived, so a freshly started agent reported `vpn.running =
  false` while the VPN was up. The tile rendered "off", a tap meaning "on"
  killed it — and every agent start re-armed the trap, which is why it
  presented as "the VPN closes when the agent restarts". The launcher now seeds
  the name from the `item` table into the agent's environment, on first spawn
  and every respawn.
- **The VPN tile is configurable at all on a standalone install.** It read
  `VPN_PROCESS_NAME`/`VPN_PATH` from the agent's `.env`, which standalone never
  generates — a `KeyError` on every press. Now item params come first, env
  second; `handle_force_stop` had the identical bug and shares the fix.
- **The agent's singleton mutex actually holds.** Its `PyHANDLE` was discarded
  and garbage-collected, which destroys the mutex — the guard was only as
  durable as refcounting made it.
- **Studio stops asking for the agent token on every page load.** Persisted to
  `localStorage`, and dropped on a `401` so a wrong value isn't re-sent forever.
- **Two candidate causes removed for a stray white rectangle on the desktop:**
  the Mica backdrop on the tkinter info window, and the `MoveWindow(...,
  bRepaint=TRUE)` immediately before the console minimizes. Neither was
  reproduced under observation — see tech debt §12.22.

### Changed

- **A fresh install now picks port `49732`, not `8000`** (IANA dynamic range).
  `8000` is heavily contested on a developer machine. Existing installs keep
  their port — `config.env` is load-if-exists by design. To move one, delete
  `config.env` and relaunch; the phone then re-prompts for its token once,
  because the origin changed.
- `SERVER_PORT` in `config.env` is documented as hand-editable — that is the
  "choose your own port" answer; there is no picker UI.

### Known open

- The printed "primary" LAN address can be a virtual adapter (Hyper-V, VPN);
  the real one is on the "this PC also has" line. §12.20.
- `process_toggle` still has no confirmation on a genuine mis-tap. §12.21.

---

## v0.3.0 — 2026-09-15

**Standalone mode.** One `ITDeck.exe` runs the backend, the agent and the
frontend on the PC being controlled — no Docker, no second machine. The
pre-0.3.0 Docker-on-a-server layout still works and is now the "legacy" path.

- `standalone/launcher.py` as the single entry point, re-invoking itself with
  `--role backend` / `--role agent` to get two processes out of one frozen exe.
- Config generated once into `%LOCALAPPDATA%\IT-Deck\config.env`, never
  regenerated. `CLIENT_TOKEN` and `AGENT_TOKEN` default to `admin`.
- Desktop shortcut on first launch; a GUI info window with the Dashboard and
  Studio links and a copy button; backend/agent logs to files so the
  connection URL stays on screen.
- `deploy.sh` restored to its local-build design (a GHCR-pull version had gone
  stale against plain `main` commits).

## v0.2.1 — 2026-09-07

Reverted the flat-card visual style from v0.2.0.

## v0.2.0 — 2026-08-29

CI builds the backend image and pushes it to GHCR on version tags.

## v0.1.1 — 2026-07-30

Fixed iOS rubber-band scrolling on the Dashboard; removed leftover header
spacing.

## v0.1.0 — 2026-07-27

Stage 9: agent autostart, backup script, an honest README.
