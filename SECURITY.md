# Security

PitBridge Flight is a Windows program that shows data from MSFS and DCS World in a web browser. This page says what it does on the computer, what it opens in the network and how to report a security problem.

## Report a security problem

Do not open an issue. Use [Report a vulnerability](../../security/advisories/new), which only the maintainer can read, or write to pitbridgeapp@gmail.com.

Problems are fixed in the latest version only.

## What the program does on the computer

| Game | Reads | Controls the game |
|---|---|---|
| MSFS | SimConnect, Microsoft's interface for other programs | Through SimConnect, when you press a button |
| DCS World | What a script in the game sends to UDP port 42943 on the same computer | No |

The program never writes in the game folders or in Saved Games. You add the line for DCS World yourself.

## What is open in the network

The dashboard is a web server on TCP port 8765. The port can be changed.

- **On from the start:** every device that can reach the computer on that port can open the dashboard. To let in only the computer itself, untick "Show on the home network" on the settings page and restart.
- **Allow private networks only** in Windows Firewall. Never open the port to the internet in your router.
- **Looking needs no permission.** The dashboard shows the game data, such as the aircraft and where it is in the simulator.
- **Buttons and layouts need permission.** You allow each new device once, on the computer or on a device that is already allowed, or type a code of six digits on the new device. The code works once. After five wrong attempts it is replaced, and there is a wait of one minute.
- **Only on the computer itself:** settings, log, pairing code, the list of devices, restart and close.
- **Not encrypted:** the pages use `http`, not `https`. Someone who can listen to the traffic in your network can read it and copy the key of an allowed device. Use PitBridge Flight only in a network you trust.

## What is saved, and where

| File | Has | Where |
|---|---|---|
| `config.json` | The settings | The program's folder |
| `layout.json` | Profiles and layouts | The program's folder |
| `bridge.log` | Events, button presses and the network addresses of the devices, at most two files of 1 MB. Folder paths in it can show your Windows user name | The program's folder |
| `devices.json` | The allowed devices: name, date and a hash of the key | `%LOCALAPPDATA%\PitBridge` |
| `dcs-export.lua` | A copy of the script for DCS World | `%LOCALAPPDATA%\PitBridge` |

A broken settings file is kept with `.bad` at the end of its name. Your browser saves the choices for each screen and a cookie with the key of the device.

`troubleshooting\record.bat` in the manual version saves game data in `recordings`, only when you start it.

To remove everything, delete the program's folder and `%LOCALAPPDATA%\PitBridge`.

## What goes to the internet

The browser gets map images from `tile.openstreetmap.org` while an MSFS dashboard is open. OpenStreetMap then sees your IP address and which part of the map you look at. The program sends nothing else. With the GTC panel open, the bridge reads the displays from MSFS on the same computer (port 19999) and shows them on your screens. The files of the game that are needed for that are only kept in memory.

In the manual version, `start.bat` installs the package in `requirements-flight.txt`, `pyserial`, from the Python Package Index (PyPI). The version is fixed.

There are no accounts, no statistics and no automatic updates. The games have their own connections, which PitBridge Flight does not control.

## Check a download

Only download the program from [Releases](../../releases) in this repository. Each release has a SHA-256 sum for each file. The [quick start](QUICKSTART.md#check-the-download) shows how to compare it.
