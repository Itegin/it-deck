# IT-Deck NOVA: the full guide

The short version is in the [README](../README.md). **[Русская версия](README-full.ru.md)**

- [Connect the phone](#connect-the-phone)
- [The window on the computer](#the-window-on-the-computer)
- [Tiles](#tiles)
- [Studio and ready decks](#studio-and-ready-decks)
- [Dictation](#dictation)
- [Webcam](#webcam)
- [Sound, games and the island](#sound-games-and-the-island)
- [Coding agents and OBS](#coding-agents-and-obs)
- [On a Mac](#on-a-mac)
- [Access keys](#access-keys)
- [If something doesn't work](#if-something-doesnt-work)
- [Updates, settings and uninstalling](#updates-settings-and-uninstalling)

## Connect the phone

<img src="screenshots/window.png" alt="The IT-Deck NOVA window: Deck and webcam or Deck only, Open Studio, Webcam and Dictation cards and the palette" width="420">

1. Start IT-Deck NOVA. On Windows choose **Deck and webcam** or **Deck only**: a code appears.
2. Put the phone on the same Wi-Fi, point its camera at the code and tap the link.
3. In Safari tap **Share → Add to Home Screen**. The deck gets its own icon and opens on the whole screen.

Any phone or tablet with a modern browser works. Several devices can use the deck at once.

When the computer is off or IT-Deck is closed, the phone shows a clock on black. The deck comes back by itself.

**Brightness.** If the deck is on the screen often or for long, keep the phone's brightness below the middle: it saves the battery
and protects the screen from burn-in.

## The window on the computer

- **Phone:** the code, Studio, the webcam, dictation and twelve palettes for the window.
- **Sound, games (Windows):** the volume of each program, sound profiles and games.
- **Settings:** language, start with the system, the tray, update check, access keys.

**Exit** stops IT-Deck. **Minimise** leaves it running.

## Tiles

<img src="screenshots/deck.png" alt="The Home deck on a phone held sideways" width="720">

A tap sends the command to the computer, and the tile shows what really happened: Mic turns red while the microphone is muted.
Hold a tile for more: settings of the webcam, the list of sound devices, **Force Stop** for a program.

| Group | Tiles |
| --- | --- |
| Quick launch | Open a website, Open an app |
| Actions | VPN, Screenshot, Webcam, Scene, Program on/off, Hotkey, Media key, Power, Send text, Dictation |
| Sound | Microphone, Sound on/off, Sound and volume, Audio output, Mic volume, App volume, Quiet an app, Mic input |
| Widgets | Clock & weather, PC load, Now playing, Volume meter, GIF |
| Streaming (OBS) | scene, recording, streaming, mute |
| Coding | AI agents, Agent limits |

- **Audio output** opens the list of devices, each with its picture. Choose two of them in Studio, and a tap switches between
  them.
- **Quiet an app** (Windows) lists the programs that have sound. Choose one, then mute it or set how loud it should be, all on the
  phone.
- **Scene** presses several tiles in order with one tap.
- **GIF** plays your own GIF, WebP, PNG, JPG or MP4 up to 16 MB. Drop the file onto an empty cell in Studio.
- **Power** asks before it acts. Any other tile can be told to ask too.
- **Quick-launch bar:** up to seven square buttons below the deck, or at its left side when the phone is sideways.
- Some games ignore simulated keys, so a Hotkey tile may do nothing in them.

**The VPN tile** needs a path first: press **Change** on the VPN card at the top of Studio and paste the path to your VPN
client. The tile lights up while the client runs. If it talks about administrator rights, clear **Run this program as an
administrator** in the exe's **Properties → Compatibility**.

## Studio and ready decks

<img src="screenshots/studio.png" alt="Studio: the deck on the left and the choice of what a tile does on the right" width="720">

**Open Studio** in the window opens the editor in the computer's browser. It also opens on the phone, from the gear.

1. Click **+** in an empty cell or **New tile**.
2. Choose what the tile does.
3. Choose its size: on the small map of the deck press the cell the tile should reach.
4. Press **Save**. The tile is on the phone right away.

Drag tiles to move them. To resize one, press it and open **Size and position**. An icon can be a symbol, a logo, up to three characters, an emoji or the icon of the site.

**Ready decks.** There are 14: Home, Work, Browser, Slides, Music & video, Anime, Gamer, Discord, Calls, Streamer, AI
assistants, Code, Design and Editing. With several decks, swipe sideways on the phone.

**Your own files.** A deck can be saved to a file and added from one. Open only files you trust: a tile can start programs
on your computer.

**Palettes.** Tap the gear on the phone: Keycap, Aurora, Pastel, Glossy, Liquid Glass, Neon, Terminal, Sakura, Coffee and
Ice. Each one works on a light and a dark background.

## Dictation

1. Open the **Dictation** card in the window, switch it on and download the model. It is 35 MB and is needed once.
2. Put the cursor where the text should go.
3. Tap the Dictation tile and speak, up to a minute. Tap again to finish. The shortcut from the same card does this too.

The words appear at the cursor and stay in the clipboard: if they didn't land, paste them. The languages are English, Russian
and Ukrainian. Speech is recognised on the computer itself, without the internet. The computer's microphone is used, not the
phone's.

## Webcam

Windows 11 only.

1. In the window choose **Deck + camera**, press **Install** and agree when Windows asks.
2. Point the phone's camera at the code that appears. The first time takes about a minute.
3. In Zoom, Discord or another app choose **IT-Deck NOVA Camera**.
4. Tap **Start** on the phone. Hold the Webcam tile for its settings: front or back camera, mirror, quality.

- The camera stops by itself 15 seconds after the last app closes it, and when the phone is locked.
- Without a key, you get up to 720p at 30 fps with the `[IT-Deck]` watermark. A key from the author unlocks 1080p, 60 fps and the option to hide the watermark.
- While the camera works, you see yourself on the Webcam tile, as in a mirror.
- In Discord and Zoom your own preview looks mirrored. Other people see the picture the right way round.
- The webcam opens at a trusted address of its own, `<id>.lan.itegin.com`, so nothing has to be installed on the phone. What is
  sent for that is in the [privacy notice](../PRIVACY.md).

<img src="screenshots/webcam-demo.gif" alt="An app on the PC asks for the camera, Start is tapped on the phone, and the picture appears in the app" width="720">

## Sound, games and the island

**The island** is a small bar with the track and its buttons. It also shows dictation. On Windows it sits on the taskbar and
opens into a player with a sleep timer. On a Mac it is under the menu bar.

**Sound and games** are on Windows only: the volume of each program, sound profiles, music that goes down while people talk,
and your games. Pull a card out of the window by its title, and it stays on the desktop as a widget.

## Coding agents and OBS

- **AI agents** shows what Claude Code, Codex and OpenCode are doing, and when one of them waits for you. **Agent limits** shows
  how much of the 5 hours and of the week Claude and Codex have used.
- They are connected in the tile's settings in Studio. Studio first shows which file it will change and the exact text, and
  keeps the old file beside it.
- The phone gets the project's folder name, the state, the time and details such as the model and context use. Your prompts, code
  and answers stay on the computer.
- **Sound of messages.** When an agent waits for you, finishes or fails, the phone shows a message with a short sound. Switch the
  sound off under the gear on the phone or in Studio, **Decks**. It plays after the first touch of the deck, and the phone's
  silent mode may mute it.
- **OBS** tiles change a scene, start recording and streaming, and mute a source. Going live always asks first.

## On a Mac

IT-Deck NOVA needs macOS 11 or later.

macOS asks for permissions when a tile first needs them. They are also in the window, under **Settings → Access for tiles**.

| Permission | What for |
| --- | --- |
| Accessibility | hotkeys, media keys, typing dictated text |
| Microphone | dictation |
| Screen Recording | screenshots |
| Automation | the track's name from Music and Spotify, restart and shutdown |

A Mac has no webcam, volume of one program, mixer, games, volume meter or the Stop media key.

## Access keys

The **phone key** opens the deck, and the **Studio key** lets you change it. The code in the window carries them, so you rarely
type them. Both are in **Settings → Advanced** and in Studio under **Access keys**, where they can be changed.

The code, the link and the keys give control over your computer. Don't show them to strangers, in recordings or on streams.
Too many wrong keys from one device lock it out for a minute.

## If something doesn't work

| What you see | What to do |
| --- | --- |
| The link doesn't open on the phone | Check that both are on the same Wi-Fi and the phone has no VPN. Then press **Doesn't open?** in the window: it can allow IT-Deck in the Windows firewall and try another address |
| The webcam doesn't work with a VPN on the phone | Allow the local network in the VPN and let `lan.itegin.com` go directly, or turn the VPN off while the camera works |
| The window says a VPN is in the way | Turn on LAN bypass in the VPN on the computer |
| The deck shows only a clock | IT-Deck is closed on the computer. Start it again |
| "Token rejected", or the phone asks for a key | Point the phone at the code in the window again |
| A port is taken | Press **Use another port** in the window, then scan the code again |
| IT-Deck NOVA Camera isn't in the app's list | Check that all three steps on the Webcam page are ticked, then restart the app |
| The app shows a waiting picture | Tap **Start** on the phone |
| The picture breaks up | Hold the Webcam tile and choose 720p at 30 fps |
| A tile does nothing on a Mac | Open **Settings → Access for tiles** and allow what it needs |
| A change doesn't show on the phone | Close the deck and open it again |

Nothing helps? [Open an issue](https://github.com/Itegin/it-deck/issues). Logs are in the `logs` folder inside
`%LOCALAPPDATA%\ITDeck-rs` on Windows and `~/Library/Application Support/ITDeck-rs` on a Mac. Remove anything you would rather
not share.

## Updates, settings and uninstalling

- **Updates.** At start IT-Deck checks whether a newer version is out. Switch it off in Settings: **Check for updates**.
  Decks, keys and settings stay when you replace the program.
- **Next to a game.** While no phone has the deck open, IT-Deck does not read the sound or the list of programs.
- **Uninstalling.** Press **Uninstall IT-Deck NOVA** in Settings. It removes the program, decks, settings and, on Windows, the
  camera and firewall rules. Decks cannot be brought back afterwards, so save the ones you need to files first. Then delete the
  icon on the phone.
