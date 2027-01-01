# Quick start

From download to dashboard in a few minutes. You need Windows and MSFS 2020, MSFS 2024 or DCS World. Everything else is in the [manual](MANUAL.md).

## 1. Download

Open [Releases](../../releases) and take the newest file that ends in `-exe.zip`.

Right-click the file, choose **Properties**, tick **Unblock** and press OK. Then unpack it to its own folder, for example `C:\PitBridge`.

## 2. Start

Double-click `PitBridge-Flight.exe`. The settings page opens. There is no window, only an icon next to the clock, maybe behind the arrow there.

If Windows asks about network access, allow **private networks** only.

## 3. Connect the game

**MSFS:** load a flight. That is all.

**DCS World:**

1. On the settings page, press **Copy** under Connect DCS World.
2. Paste the line at the end of `Saved Games\DCS\Scripts\Export.lua`. Create the file if it is missing.
3. Start a mission.

## 4. Open the dashboard

- **On the PC:** http://localhost:8765/
- **On a tablet or phone:** point its camera at the QR code on the settings page. It must be on the same home network.

On an iPad, choose **Share** and then **Add to Home Screen** to get full screen. Do this before you allow the buttons, because Safari and the home screen app are paired separately. Turn off Auto-Lock while you play: Settings, Display & Brightness, Auto-Lock, Never.

To use the buttons on the tablet, click the icon next to the clock and choose **Allow buttons**. The next tablet or phone can also be allowed on one that already is: press **Allow** in the row that appears at the top. DCS World has no buttons.

## Try it without a game

Press Windows + R, and type the path to the program followed by `--mock`:

```
C:\PitBridge\PitBridge-Flight\PitBridge-Flight.exe --mock
```

The dashboard then shows made-up data. `--mock dcs` shows DCS World.

## Check the download

This is optional. Each [release](../../releases) has a SHA-256 sum for each file. Copy it, open PowerShell and compare it with your file. Change `v0.27` to the version you downloaded:

```
"PASTE THE SUM HERE" -match (Get-FileHash "$HOME\Downloads\PitBridge-Flight-v0.27-exe.zip").Hash
```

`True` means that your file is the same as the one on GitHub. If it says `False`, delete the file and download it again.

- **Windows warns about an unknown publisher,** because the program is not signed.
- **A single antivirus program can warn by mistake.** That is common for programs packed with PyInstaller, as this one is. If the sum is wrong or you are unsure, do not run the file.
- **To read the code first,** take the file that ends in `-manual.zip`. It has the same program as readable Python code.

[SECURITY.md](SECURITY.md) says what the program opens, saves and fetches.

## If something is wrong

| Problem | Do this |
|---|---|
| "Windows protected your PC" | Choose More info and then Run anyway. The program is not signed |
| Windows blocks it completely | Use the file that ends in `-manual.zip`. It needs [Python](https://www.python.org/downloads/) 3.11 or later and starts with `start.bat` |
| An antivirus program warns | [Check the download](#check-the-download), and report the warning as an [issue](../../issues/new/choose) |
| The tablet cannot open the page | Allow PitBridge Flight on private networks in Windows Firewall |
| Anything else | See [Troubleshooting](MANUAL.md#troubleshooting), and then open an [issue](../../issues/new/choose) |

To quit, click the icon next to the clock and choose **Close**. To remove PitBridge Flight, delete its folder and `%LOCALAPPDATA%\PitBridge`.
