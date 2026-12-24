<p align="center">
  <img src="assets/banner-readme-1200x300.png" alt="RaceEngineer" width="900">
</p>

**English** · [Čeština](README.cs.md)

**RaceEngineer** is a desktop application (Windows, macOS and Linux / Steam Deck) that records telemetry from racing games and shows you where you lose time and what to do about it.

<p align="center"><img src="assets/screenshots/corner-animation.webp" alt="A corner replayed in 3D: your car against the reference, with advice" width="800"></p>

## What it does

- **Corner by corner** – pick a corner and see how you drove it against a faster lap: where to brake, how much speed to carry, when to get back on the throttle, and how much time each mistake costs. The corner can be replayed in 3D with both cars.
- **3D track maps** – surface, kerbs, elevation, landscape by country, floodlights at night, your line and the optimal line
- **Lap analysis** – channel charts, comparison of several laps, sectors, car setup, tyres
- **Race progress** – positions of all cars lap by lap with pit stops, penalties, collisions and safety cars
- **Live dashboard** – racer cards, race order with gaps and tyres, track map with flags, crash and incident alerts
- **Race strategy planner** – pit window, safety car, penalties
- **Racer cards** – statistics and personal bests for everyone who drives on your device
- English (default) and Czech interface; the application updates itself from the releases here

Everything is stored on your computer in an SQLite database.

## Supported games

| Game | Source |
|---|---|
| **F1 25** (2026 Season Pack) | UDP telemetry |
| **Forza Horizon 6** | Data Out (Xbox or PC); world map and circuits recognised from the start line |
| **Forza Horizon 5** | Data Out (Xbox or PC); world map and circuits recognised from the start line |
| **Assetto Corsa EVO** | shared memory (Windows, game on the same PC) |
| **RaceRoom Racing Experience** | shared memory (Windows, game on the same PC) |

## Screenshots

**Lap analysis** – two laps compared, with a written review of where the time went.

<p align="center"><img src="assets/screenshots/analysis-lap.png" alt="Lap analysis with a 3D map, charts and a review" width="100%"></p>

**3D track maps** – Abu Dhabi by day and Las Vegas at night.

<p align="center"><img src="assets/screenshots/map-3d-day.jpg" alt="3D map of Abu Dhabi" width="49%"> <img src="assets/screenshots/map-3d-night.jpg" alt="3D map of Las Vegas at night" width="49%"></p>

**Race progress** – every position change, pit stop, collision and safety car.

<p align="center"><img src="assets/screenshots/analysis-race.png" alt="Race progress chart with events" width="100%"></p>

**Live dashboard** – every module can be moved by dragging its header.

<p align="center"><img src="assets/screenshots/live-driver.png" alt="Live rider card" width="46%"> <img src="assets/screenshots/live-map.png" alt="Live track map" width="52%"></p>
<p align="center"><img src="assets/screenshots/live-race-order.png" alt="Race order" width="49%"> <img src="assets/screenshots/live-yellow-flag.png" alt="Race order with a yellow flag" width="49%"></p>

## Download

Packages are published on the [Releases](../../releases) page: `RaceEngineer-win-x64.zip` (Windows), `RaceEngineer-linux-x64.zip` (Linux / Steam Deck) and `RaceEngineer-osx-arm64.zip` / `RaceEngineer-osx-x64.zip` (macOS, see below). On Windows and Linux unpack the **whole folder** and start `RaceEngineer`. Each package has a `.sha256` file for verification. The source code is not public.

### macOS

Two ways to install, pick the one you like. The app is not signed with an Apple developer certificate.

**A. Terminal (one command, no warnings).** Open Terminal, paste and press Enter. It downloads the version for your Mac, checks it and installs it into Applications:

```bash
curl -fsSL https://github.com/AlchKosac/RaceEngineer/releases/latest/download/install-macos.sh | bash
```

**B. Without Terminal.**

1. Download `RaceEngineer-osx-arm64.zip` (Apple Silicon) or `RaceEngineer-osx-x64.zip` (Intel) and unpack it.
2. Drag `RaceEngineer.app` into **Applications** and open it. macOS refuses: click **Done**, not Move to Trash.
3. Open **System Settings → Privacy & Security**, scroll to the very bottom (section **Security**), click **Open Anyway** and confirm with your password or Touch ID.

Either way, click **Allow** when asked about incoming network connections (the game sends telemetry over the network). Since version 0.11.2 the app updates itself on macOS (*Help → Check for updates*) when it runs from Applications; older versions have to be installed again the same way.

## Game setup (F1 25)

F1 25: in the game Settings → Telemetry → UDP Telemetry on, IP `127.0.0.1`, port `20777`, UDP format `2026`, 20 Hz. If the game runs on another device, use the network address of the computer running RaceEngineer.

## Language and updates

*File → Settings* lets you choose English or Czech (applied after a restart) and switch the automatic check for new versions on or off. *Help → Check for updates* checks manually.

## Data sources

Circuit data and images come from Wikipedia and Wikimedia Commons (CC BY-SA and other licences); authors and licences are listed in `Assets/CREDITS.md` inside the package. F1 and F1 25 are trademarks of their owners; this project is not affiliated with them.
