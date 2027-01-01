![PitBridge Flight on a tablet and a phone, with made-up data](images/flight-devices.png)

# PitBridge Flight (public beta)

PitBridge Flight shows live cockpit instruments from **Microsoft Flight Simulator (MSFS) 2020 and 2024** and **DCS World** in a web browser: on the gaming PC, a second screen, a tablet or a phone. In MSFS the buttons on the dashboard also control the aircraft. DCS World is only shown.

This is a **beta**: it works for daily use on the author's computer, but much is untested with other aircraft and devices. This repository has the downloads, the manual and the place for your reports. Only download the program from here.

> **The program is not signed.** Windows warns about an unknown publisher. See [Is it safe?](#is-it-safe) before you start it.

**[Download](../../releases)** · [Quick start](QUICKSTART.md) · [Manual](MANUAL.md) · [Report a problem](../../issues/new/choose)

## Download and start

You need Windows and one of the games.

1. Open [Releases](../../releases) and take the newest file that ends in `-exe.zip`.
2. Right-click the file, choose **Properties**, tick **Unblock** and press OK.
3. Unpack it to its own folder, for example `C:\PitBridge`, and double-click `PitBridge-Flight.exe`.

The [quick start](QUICKSTART.md) shows the rest: how to connect the game, open the dashboard on a tablet and try it without a game.

| File | For whom |
|---|---|
| `PitBridge-Flight-…-exe.zip` | Most people. Nothing to install |
| `PitBridge-Flight-…-manual.zip` | Those who want to read the code first, or if Windows blocks the exe. Needs [Python](https://www.python.org/downloads/) 3.11 or later |

## Is it safe?

- **The program is not signed,** so Windows warns about an unknown publisher, and Smart App Control in Windows 11 can block it. A single antivirus program can also warn by mistake.
- **Every release has SHA-256 sums.** With them you can [check that your file is the same](QUICKSTART.md#check-the-download) as the one here.
- **It opens one port,** TCP 8765, for the dashboard. Allow it on private networks only, and never open it in your router.
- **Your game data stays in your home network.** The map images come from OpenStreetMap, which can then see roughly where in the simulator you fly. The manual version also downloads one Python package.
- **It never writes in the game folders or in Saved Games.** There are no accounts, no statistics and no automatic updates.

[SECURITY.md](SECURITY.md) has the details.

## What to test

Fly as you normally do. These things have been tried the least, so reports about them help the most, also when everything works:

| Area | What to look at |
|---|---|
| Installation | Did Windows or your antivirus stop anything? Was a step in the quick start unclear? |
| Your tablet or phone | Does everything fit, and do the buttons react the first time? Android has not been tested, only iPad |
| MSFS 2020 | Does it connect, and do the values and buttons work? Only MSFS 2024 has been tested |
| Other aircraft in MSFS | Do the engine gauges, the autopilot and the aircraft's own controls agree with the cockpit? The Cessna 172, Cessna 208B, Citation CJ4 and King Air 350i have been tested the most |
| Helicopters and touch displays in MSFS | The Cabri G2, and the GTC panel in the SF50 (experimental) |
| Approach and landing in MSFS | ILS needles, the APR button with an ILS or a loaded approach, the distance from the course (XTK) and the Landing card |
| Other aircraft in DCS World | Do the instruments agree with the cockpit? The AJS37 and A-10C II have been tested |

Each [release](../../releases) also says what is new and what to look at in that version.

**Do not use it for real flying.** It is made for games only.

## Report

[Open an issue](../../issues/new/choose), one for each problem. Everyone can read it. A security problem is reported [privately](SECURITY.md#report-a-security-problem). Without a GitHub account you can write to pitbridgeapp@gmail.com.

- Write the version, the game, the aircraft and the device.
- For a wrong value, write what the cockpit shows and what PitBridge Flight shows. A picture of both is best.
- Attach `bridge.log`: click the icon next to the clock and choose **Show the log**. Look through it first. It has the network addresses of your devices and can have your Windows user name.

If it is only a question or an idea, an issue is fine for that too.

## Pictures

| ![MSFS, the Cockpit view of the Cabri G2](images/flight-cabri.png) |
|---|
| MSFS, the Cabri G2 (view Cockpit) |

| ![MSFS, the G1000 in the Cessna 172](images/flight-g1000.png) | ![MSFS, the autopilot panel of the King Air](images/flight-kingair.png) |
|---|---|
| MSFS, the G1000 in the Cessna 172 | MSFS, the autopilot panel of the King Air |

| ![MSFS, the autopilot panel of the Cessna 208B](images/flight-gmc710.png) | ![MSFS, large map](images/flight-map.png) |
|---|---|
| MSFS, the autopilot panel of the Cessna 208B | MSFS, large map |

| ![MSFS, engine gauges](images/flight-engine.png) | ![MSFS, radios](images/flight-radio.png) |
|---|---|
| MSFS, engine gauges | MSFS, radios |

| ![DCS World, A-10C II with the gauges of both engines](images/flight-dcs.png) | ![MSFS, night mode](images/flight-night.png) |
|---|---|
| DCS World, A-10C II (layout Cockpit) | MSFS, night mode |

All pictures show made-up data. The [manual](MANUAL.md#msfs-autopilot-panels) shows how to get the autopilot panels.

## Licence

PitBridge Flight may be used, changed and shared for free, but not sold: the MIT License with the Commons Clause, see [LICENSE](LICENSE). Please link to this page instead of sending the files on. Some files in the downloads are from others and have their own terms, see [THIRD-PARTY.md](THIRD-PARTY.md).

The project is independent and is neither approved nor supported by Microsoft or Eagle Dynamics.
