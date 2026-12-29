# Napkin Race 64

A native 64-bit port of **Napkin Race**, a small Windows racing game from 2003 by Stein Nygaard (Steinware) in which toy cars race across painted paper napkins. The port keeps the original driving and adds what the original never had: more players, more cars, new tracks and a launcher that keeps the game up to date.

> **Status:** work in progress. The game is playable; the port is not declared finished. See [Project status](#project-status).

<!--
Screenshots: none are checked in yet. Candidates from real test runs lie in
testergebnisse/grosse-rennen/ (above.png, gates.png, result2.png, setup.png, split.png, tag.png).
Pick some, copy them to docs/images/ and link them here.
-->

## Contents

- [Features](#features)
- [Install](#install)
- [System requirements](#system-requirements)
- [Network play and firewall](#network-play-and-firewall)
- [Controls](#controls)
- [Your own music](#your-own-music)
- [Build from source](#build-from-source)
- [Tests](#tests)
- [Project status](#project-status)
- [Origin and rights](#origin-and-rights)
- [Report a problem](#report-a-problem)
- [Kurzfassung auf Deutsch](#kurzfassung-auf-deutsch)

## Features

**From the original (version 1.02, built in 2009)**

- Two modes, Tag and Checkpoint, on ten tracks: Berries, Christmas, Flowers, Geese, Heart, Leaves, Marifine, Onions, Plants, Romance.
- Single Race and Tournament against computer drivers.
- Driving physics, collisions, opponents and scoring are compared step by step against the original machine code; in the tested range they match exactly.

**New in the 64-bit version**

- **A real 64-bit program.** No 32-bit EXE, no emulation layer, no `fmod.dll`.
- **LAN play** with a game list: create a game on one PC, click it on the other. Computer drivers and split-screen players can join on every PC. A network game holds one host and many guest PCs with up to 50 cars in all. Optional invitations through Steam, see [docs/15-cloud-spielstand-und-steam.md](docs/15-cloud-spielstand-und-steam.md).
- **Split screen** for up to 4 players on one PC, side by side, one above the other or in quarters.
- **Controllers:** up to 4 Xbox controllers, analogue steering, rumble.
- **Big races:** up to 50 cars in Single Race and Tournament on one PC, on tables made of up to 4 x 4 napkins.
- **Two new tracks,** Coffee and Lemons, painted from scratch in the style of the original.
- **A wide track,** Breakfast: one road over a table of 3 x 3 napkins, made for big fields. A tournament has thirteen races.
- **Track editor:** build your own napkins inside the game, with road, hills, ramps, colours and gates, bridges, tunnels, loops, doors and moving parts, ice, mud and syrup, and race on them at once. See [docs/16-strecken-editor.md](docs/16-strecken-editor.md) (German).
- **Turbo ram:** in Tag mode, ramming the glowing car can give you 2.5 times the speed for 3.5 seconds (Off, 1 in 100, 1 in 10, Always).
- **Borderless full screen** (Alt+Enter), 16:9, anti-aliasing, new menus and HUD, intro that any key skips.
- **Recording friendly:** a single-player race keeps running while another window is in front.
- **Your own music** for menus and races.
- **Launcher** that installs the game, verifies every file and fetches updates.

## Install

1. Start `NapkinRace64-Setup-<version>.exe`. It holds the launcher and the whole game and is passed on by hand, not through this site.
2. Windows may warn about an unknown publisher, because the program has no certificate: "More info", then "Run anyway".
3. Press **Installieren**. The game goes to `%LOCALAPPDATA%\Programs\NapkinRace64`; **Ändern…** under **Optionen** picks another place. No administrator rights are needed. Keep the setup file: it can restore missing files of the original game.
4. Press **Spielen**. Later the launcher offers **Aktualisieren** when a new version is out.

The launcher never touches your settings (`userdata`) or the music you put into `Musik\Menu` and `Musik\Rennen`. If an update fails, the previous version stays in place. Without a network connection the installed game still starts.

> **The releases on GitHub are updates only.** They come without the graphics and sounds of the original game (see [Origin and rights](#origin-and-rights)). The launcher uses the ones that are installed already. Without them it asks for the folder of an installed Napkin Race 1.02, checks each of its 97 data files against a list of checksums and copies them. The original installation is not changed.

## System requirements

- Windows 10 or 11, 64-bit. Tested on Windows 11 only.
- A graphics card with OpenGL. The game uses the old fixed pipeline (OpenGL 1.1), so almost anything works. Tested with Intel graphics; NVIDIA and AMD are untested so far.
- About 20 MB of disk space.
- For network play: both PCs in the same local network.
- Optional: Xbox controllers. PlayStation controllers need Steam Input or DS4Windows.

## Network play and firewall

1. Install the same version on both PCs.
2. Put both PCs into the same network (no guest Wi-Fi, VPN off).
3. Start the game. If Windows asks about the firewall, allow it for private **and** public networks.
4. Open Multiplayer and enter your name.
5. PC A: "Create game". PC B: the game shows up in the list; click it. If it does not, enter the address of PC A under "Join by address".
6. As soon as the host sees "Connected", it starts the race.

The game uses **UDP ports 29790 to 29792**. If the two PCs do not find each other, run `Firewall freigeben.cmd` from the game folder as administrator on both. It allows exactly these ports for this game from the local subnet, and nothing else. Repeat it after moving the game folder.

There is no login or encryption in the network protocol. Play in networks you trust.

Compatibility: this version plays together with the earlier build "LAN v7", then with 2 PCs and 5 cars as before. With "LAN v5" on one side only 1 against 1 works. The new tracks need this version and the same `data` folder on both PCs.

## Controls

- Keyboard keys are shown in the lobby and can be changed under Options, Controls.
- Xbox controller: left stick steers, right trigger accelerates, left trigger brakes, Y changes the view, the menu button pauses. In menus: D-pad or stick, A selects, B goes back.
- Alt+Enter toggles borderless full screen.

## Your own music

Put files into `Musik\Menu` or `Musik\Rennen` in the game folder. mp3, wav, flac, m4a, aac and wma work, up to about 19 minutes per piece. Several pieces play in random order; an empty folder means the original music.

## Build from source

The game and the launcher are plain C++20 and build with [Zig](https://ziglang.org/) 0.13 as the C++ compiler (`zig c++ -target x86_64-windows-gnu`). No other libraries are needed.

```powershell
# the game (about 15 seconds, afterwards only changed files)
powershell -ExecutionPolicy Bypass -File werkzeuge\bauen.ps1 -Ziel "$env:TEMP\nr-bau"

# the launcher
powershell -ExecutionPolicy Bypass -File werkzeuge\launcher-bauen.ps1 -Ziel "$env:TEMP\nr-launcher"
```

The scripts carry a default path to `zig.exe`; pass `-Zig <path>` if yours is elsewhere. The game needs a `data` folder next to the EXE.

Source layout:

| Folder | Content |
|---|---|
| `quelltext/native` | the game |
| `quelltext/launcher` | the launcher |
| `werkzeuge` | build, test and release scripts |
| `strecken` | the new tracks and the program that paints them |
| `docs` | technical documentation (German) |

Documentation, script names and script comments are German; code comments are English.

## Tests

```powershell
# comparison with the original machine code (needs the original EXE and Python with unicorn)
powershell -ExecutionPolicy Bypass -File werkzeuge\vergleich.ps1 -Ziel "$env:TEMP\nr-test" -Exe "$env:TEMP\nr-bau\NapkinRace64.exe"
# comparison with the real game clock at 60, 144 and 299 frames per second
powershell -ExecutionPolicy Bypass -File werkzeuge\uhrvergleich.ps1 -Ziel "$env:TEMP\nr-uhr" -Exe "$env:TEMP\nr-bau\NapkinRace64.exe"
# menus, menu races and LAN on one PC
powershell -ExecutionPolicy Bypass -File werkzeuge\eigentests.ps1 -Ziel "$env:TEMP\nr-eigen" -Exe "$env:TEMP\nr-bau\NapkinRace64.exe"
# launcher and release tooling: install, update, rollback, refused releases, HTTP, window
powershell -ExecutionPolicy Bypass -File werkzeuge\launcher-tests.ps1 -Ziel "$env:TEMP\nr-launcher-test"
```

The launcher tests need no internet connection; they serve a release from a local folder and from a small server on 127.0.0.1.

## Project status

- Done: analysis of the original, the 64-bit memory model, big races on one PC, three new tracks, one of them wide, lap times with a ghost, two of three stages of the track editor, launcher.
- Open: tests on two real PCs and with other graphics cards, long-running tests, a check of all incoming network packets with altered data, your own tracks over the network, more players over the network.
- Known limits: steering by mouse depends on the frame rate, as in the original. Network games against the original 1.02 are untested.

Details: [docs/00-technischer-bericht.md](docs/00-technischer-bericht.md) and [docs/10-ausbauplan.md](docs/10-ausbauplan.md). Changes per version: [CHANGELOG.md](CHANGELOG.md). How a release is made: [RELEASING.md](RELEASING.md).

## Origin and rights

Napkin Race is a 32-bit Windows program by Stein Nygaard (Steinware) from 2003. This port is based on version 1.02, built on 2 February 2009. No source code of the original exists here; this port was written from an analysis of the program.

> **TO BE FILLED IN BY THE PROJECT OWNER BEFORE THIS PAGE GOES PUBLIC**
>
> - Who made the original game, and on what basis this port may be published: `__________`
> - Whether the original graphics, models and sounds (`data` folder, 97 files) may be redistributed: `__________`
> - The sound files name third parties (`intro.wav`: flashkit.com and Q-Music; `c.wav`: another person). Their terms: `__________`
> - License of the new code, the new tracks and the launcher: `__________` (see `LICENSE-HINWEIS.md`)
>
> Until this is settled, do not publish a release that contains the original `data` folder. `release.ps1 -OhneOriginaldaten` builds a release without it.

The new tracks Coffee, Lemons and Breakfast are painted entirely by formulas and contain no parts of the original pictures.

## Report a problem

Open an [issue](https://github.com/OWNER/napkinrace64/issues) and include:

- the version (launcher window, or `version.json` in the game folder),
- what you did and what happened,
- for network problems `userdata\lan.log` from **both** PCs. It contains local IP addresses and player names, nothing else private,
- for launcher problems `launcher.log`, which lies next to `NapkinRaceLauncher.exe`.

## Kurzfassung auf Deutsch

Napkin Race 64 ist eine native 64-Bit-Portierung des Windows-Rennspiels Napkin Race von Stein Nygaard (Steinware) aus dem Jahr 2003. Neu sind unter anderem das Spiel im lokalen Netz mit Spieleliste, Splitscreen für bis zu 4 Spieler, Xbox-Controller, Rennen mit bis zu 50 Wagen an einem PC, die Strecken Coffee, Lemons und Breakfast, ein Strecken-Editor, die Regel „Turbo ram“ und eigene Musik.

**Installation:** `NapkinRace64-Setup-<Version>.exe` starten, „Installieren“ drücken, danach „Spielen“. Auf GitHub liegen nur Updates. Der Launcher prüft jede Datei, holt später Updates und lässt Einstellungen (`userdata`) und eigene Musik unangetastet. Windows warnt beim ersten Start vor einem unbekannten Herausgeber, weil die Programme nicht signiert sind.

**Netzwerk:** beide PCs ins selbe Netz, dieselbe Version, UDP-Ports 29790 bis 29792. Wenn sich die PCs nicht finden, auf beiden `Firewall freigeben.cmd` als Administrator ausführen.

**Rechte:** Ob die Daten des Originalspiels weitergegeben werden dürfen, ist noch nicht geklärt, siehe [Origin and rights](#origin-and-rights). Die ausführliche Dokumentation unter `docs` ist deutsch.
