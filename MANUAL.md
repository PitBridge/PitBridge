# PitBridge Flight user manual

PitBridge Flight shows live data from Microsoft Flight Simulator (MSFS) and DCS World in a web browser, on the gaming PC, a second screen or a tablet. In MSFS the buttons can also control the aircraft.

- [Install and start](#install-and-start)
- [Connect the games](#connect-the-games)
- [Tablet or phone](#tablet-or-phone)
- [What the screen shows](#what-the-screen-shows)
- [Profiles and layouts](#profiles-and-layouts)
- [Settings](#settings)
- [Your files and updating](#your-files-and-updating)
- [Troubleshooting](#troubleshooting)

## Install and start

There are two downloads with the same features. Choose the exe version unless you want to read the code or Windows blocks it.

| | Exe version | Manual version |
|---|---|---|
| File name ends in | `-exe.zip` | `-manual.zip` |
| Python | Included | Install 3.11 or later from python.org |
| Start with | `PitBridge-Flight.exe` | `start.bat` |
| First start | Opens the settings page | Downloads packages, which takes a minute or so, then opens the settings page |

1. Right-click the zip file, choose Properties, tick Unblock and press OK. Only do this if you downloaded the file from [Releases](../../releases) here.
2. Unpack the whole zip file to its own folder, for example `C:\PitBridge-Flight`. Do not use Program Files.
3. Start the program. Your web browser opens, and [an icon](#the-icon-in-the-taskbar) appears in the taskbar, next to the clock.
4. To quit, click the icon and choose Close PitBridge Flight.

The manual version also has a black window with messages from the program. Keep it open while you play. You can quit by closing it too.

The dashboard is at http://localhost:8765/ on the PC. Press F11 for full screen.

### The icon in the taskbar

The icon is a white bridge on blue, next to the clock. Windows hides new icons behind the arrow there: drag it out to the clock to always see it. Click it (left or right) to see:

| In the menu | What it does |
|---|---|
| The two lines at the top | The version, and if the game is connected |
| Allow buttons | One line for each new device. Lets it press buttons, see [Pair the device](#pair-the-device) |
| Pairing code | The code to type on a new device, if you would rather do that |
| Open the dashboard, Settings | Opens the page |
| Open a view | Opens one layout in a window of the web browser, for example to put on a second screen. Nothing in your profile changes |
| Edit layout | Opens the page on the PC in [Edit layout](#change-a-layout). What you save in a profile is also on the tablets that use it |
| Show the log | Opens `bridge.log`, with all messages from the program |
| Restart, Close PitBridge Flight | Starts the program again, or closes it |

The icon gets an orange dot when a new device wants to press buttons, and Windows shows a notification. It never takes the focus from the game. Windows may hold back notifications while a game covers the screen. The orange dot is there anyway.

### Which file does what

You normally need only one file: `PitBridge-Flight.exe` in the exe version, or `start.bat` in the manual version. The folders `demo` and `troubleshooting` are only in the manual version.

**In the main folder: play**

| File | What it does |
|---|---|
| `PitBridge-Flight.exe` | Starts PitBridge Flight and opens the web browser |
| `start.bat` | The same, but first installs or updates the Python packages it needs |

**In the folder `demo`: try it without a game**

| File | What it does |
|---|---|
| `start-mock.bat` | Shows a made-up MSFS flight |

**In the folder `troubleshooting`: with the game running**

Run `start.bat` once before you use these, because it installs what they need.

| File | What it does |
|---|---|
| `self-test.bat` | Tests that the buttons work in the real game. Start PitBridge Flight first |
| `record.bat` | Records what the game sends for 5 minutes |

`self-test.bat` presses real buttons in the game, such as lights.

In MSFS, stand still on the ground.

## Connect the games

### MSFS 2020 and 2024

No settings are needed. Load a flight and PitBridge Flight connects. Add-on aircraft with their own systems, such as PMDG and Fenix, only show what they pass on through MSFS's ordinary variables.

### DCS World

DCS only sends data if you add one line to a file. PitBridge Flight never changes that file or any other file of the game, so you do it yourself, once.

1. Start PitBridge Flight once and open the settings page on the PC. The line is under Connect DCS World. Press Copy.
2. Open the folder `Saved Games\DCS\Scripts`. Create the folder `Scripts` if it is missing.
3. Open `Export.lua` there in Notepad, or create it. Check that the name does not become `Export.lua.txt`.
4. Paste the line at the end and save. Keep the lines that other programs, such as SRS and Tacview, have there.
5. Start a mission. If DCS was already in a mission, start the mission again.

The line is the same for everybody and stays the same when you update PitBridge Flight. If you added it with an older version, it has your user name in it. That line still works, but you can replace it with the new one. To disconnect DCS, remove the line again. PitBridge Flight only reads DCS, so no buttons control the game.

## Tablet or phone

The tablet must be on the same home network as the PC.

1. The first time you start PitBridge Flight, Windows Firewall may ask about network access. Allow private networks only, not public ones.
2. Open the settings page on the PC and point the tablet's camera at the QR code. You can also type the address next to it, for example `http://192.168.1.20:8765/`, in the browser on the tablet.
3. On an iPad, choose Share and then Add to Home Screen to get full screen.
4. On an iPad, turn off Auto-Lock while you play, so that the screen stays on: Settings, Display & Brightness, Auto-Lock, Never.

Everyone on your home network can open the dashboard, but a new device can only look until you allow its buttons.

**To turn this off,** untick "Show on the home network, e.g. on an iPad" on the settings page, save and restart PitBridge Flight. Then only the PC can open the dashboard. If you have used an older version it may already be unticked, because it was off from the start there. PitBridge Flight keeps your saved choice.

### Pair the device

A device only needs pairing to press buttons or change profiles. Screens that just show data do not need it, and neither do windows on the PC itself. Devices that are already paired keep their buttons.

**If another tablet or phone is already paired:**

1. Open the dashboard on the new device. A bar appears at the top of the paired ones, and of dashboard windows on the PC: New device, with its name and address.
2. Press Allow. To check that it is the right device, press any button on the new one. It then shows its name, for example iPad 4F2A.
3. Press the button on the new device again, because the first press is not sent.

Deny means that the device can only look, and you are not asked again about anything from the same address until PitBridge Flight has been restarted. You can still allow it on the settings page. A screen that is only going to show data can be opened with `/?buttons=0` after the address, and then you are never asked.

**The first device:**

1. Open the dashboard on the tablet. Windows shows a notification on the PC, and the PitBridge Flight icon in the taskbar gets an orange dot.
2. Click the icon and choose Allow buttons with the name of the tablet. If there are several, press any button on the tablet to see its name. You can also allow it on the settings page, under Devices.
3. Press the button on the tablet again, because the first press is not sent.

You can also type a 6-digit code on the tablet when it asks. The code is in the menu of the icon in the taskbar and on the settings page. Each code works once. After five wrong codes you get a new code and have to wait a minute.

Safari and the home screen app on an iPad are paired separately. If the PC gets a new address on the network, pair the devices again. To shut out a device, press Remove next to it on the settings page.

## What the screen shows

Names are the same as in the game. The version number is in the top row.

### MSFS

The flight view has six flight instruments (three beside each other, or two on an upright screen where that makes them larger), a map with the next waypoint, fuel, warning lamps, autopilot buttons and knobs.

| Control | How it works |
|---|---|
| − and + | One press is one step. Hold to step faster |
| FLAPS − and + | One press is one notch. Hold to go fully in or fully out |
| HDG SYNC | Sets the heading bug to the current heading |
| QNH | Tap the value to switch between hPa and inHg. STD sets standard pressure |
| GEAR, LAND, P-BRK, TAXI, NAV LT, BCN, STRB | Flashes amber until the aircraft has reacted, and GEAR for as long as the gear moves. A dashed red frame means that the aircraft did not react: press again |
| FOLLOW | Keeps the map centered on the aircraft |
| LNM | Shows Little Navmap instead, if it is running on the PC with its web server on |
| LARGE | Makes the map large |

**Warnings:** STALL, OVERSPEED and LOW FUEL (less than 15 % left) flash in the top row, in every view. Tap one to hide it on that screen. Its lamp stays lit, and it flashes again if it happens again later. STALL and OVERSPEED are not shown there on the ground.

The Heading Indicator has the course pointer of the G1000: magenta when the CDI shows GPS, green when it shows NAV (VOR or localizer).

| What you see | What it means |
|---|---|
| The middle part of the pointer | The course. When it is to the left, the course is to the left of you. The outer dot is full deflection |
| The small triangle | Points along the pointer when you fly TO the waypoint or VOR, and backwards when you fly FROM it |
| XTK | How far you are from the GPS course. As in the G1000, the Heading Indicator writes it only when the pointer is at full scale (about 1 nm near an airport, 2 nm en route). Under the map it is always shown, with R or L for the side of the course that you are on |
| LOC1, VOR1 and so on | What the pointer follows when the CDI shows NAV. Without a signal the middle part is gone |

On an approach with a glide slope or glidepath, a scale with a diamond is shown to the right in the Attitude Indicator. When the diamond is above the middle you are too low.

If MSFS does not send the name of the next waypoint, the airport there is shown instead.

The map needs internet, because the map images come from OpenStreetMap. Your device fetches them directly from there, so OpenStreetMap sees its IP address and which area it shows.

### DCS World

The view shows flight instruments, engine gauges, fuel and which parts are out or open, such as gear, flaps and speedbrakes. A lamp is amber on the way and green when the part is fully out.

- **Units:** knots and feet, or km/h and metres, chosen from the cockpit of the aircraft. Press the button with the units at the top to change. The device remembers your choice for each aircraft.
- **A gauge without a value** shows "—". The game does not send everything for every aircraft. The Viggen has no temperature or fuel flow there, for example.
- **Fuel** is a share of the internal tanks, in percent, for most aircraft. It can be more than 100 with external tanks. In the AJS37 it is what the fuel gauge shows, about 131 with a full external tank. In the A-10C and A-10C II it is in pounds, as TOTAL LBS in the cockpit.
- **LOW FUEL** flashes in the top row when less than 15 % is left in the internal tanks, until you tap it. In aircraft that send the fuel in kg there is no warning, because the size of the tanks is not known. The game does not send stall or overspeed.
- **AOA** is 0 below about 30 knots. In an aircraft that stands still the angle means nothing.
- **The A-10C, A-10C II and AJS37** have instruments that look like those in the cockpit, with the value as a small number too. With other units than those of the cockpit, IAS, VS and ALT have ordinary scales. Choose the layout Cockpit for the A-10C, with one gauge for each engine, or Cockpit, one engine for the AJS37. The panel of the AJS37 is grey. Choose black under Panel in the AJS37 in the editor. What the game does not send is missing, such as OIL PRESS, HYD and the APU.
- **ALT** is what the altimeter shows in the A-10C, A-10C II and AJS37. In the A-10C the window shows the pressure it is set to. In other aircraft it is the real height above the sea. The AJS37 also has a backup altimeter with a pressure of its own, so the two can differ. The backup altimeter is in the layout Cockpit, one engine, and its window shows its pressure. The text under the value of the main altimeter is the pressure it is set to (QFE), or STD when its knob is pulled out. In other layouts, choose Backup Altimeter in the editor.
- **Heading** is magnetic, but in the AJS37 it is what KURS shows, which is the true heading in the game.
- **Other layouts:** choose the view DCS aircraft in the editor, see [Profiles and layouts](#profiles-and-layouts).

### MSFS: descent

Descent shows when to start down and with which vertical speed. It is not in the normal view. Choose it for any slot for instruments, under Descent, see [Profiles and layouts](#profiles-and-layouts). Most slots have − and + for TGT, a large one has all the buttons. "lower TGT" means that the target altitude is not below the aircraft: press −.

| Value or button | Meaning |
|---|---|
| TOD IN | Distance and time to the top of descent. After it: NOW |
| VS | Before the top of descent: the vertical speed for the chosen angle at your speed now. After it: the vertical speed that still gets you down in time |
| TGT | The altitude to go down to. AP after it means that it follows ALT SEL of the autopilot. − and + set your own in steps of 500 ft, a press on the altitude goes back to ALT SEL |
| 3° | The angle: 3°, 2° or 4° |
| −5 nm | How far before the point you want to be down: 5, 10, 0 or 3 nm |
| DEST or WPT | What the distance is measured to: the end of the flight plan or the next waypoint. Press to change |

It needs an active flight plan or Direct-To in the GPS. It only shows the figures: you set the autopilot yourself.

### MSFS: last landing

Landing shows how the last landing went. It is not in the normal view. Choose it for any slot for instruments, under Last landing, see [Profiles and layouts](#profiles-and-layouts). It is empty until you have landed, and is cleared when you go back to the menu.

| Value | Meaning |
|---|---|
| fpm | The vertical speed when the wheels touched the ground |
| BANK | L or R is the wing that was low |
| PITCH | UP or DOWN is where the nose pointed |
| HDG | Magnetic heading |
| CROSSWIND | The wind across the nose of the aircraft. L or R is the side it came from |

If the aircraft bounces, the number of bounces is shown and the values are from the hardest touchdown. The smallest slots only show the vertical speed.

### MSFS: radios

The radio panel shows COM1, COM2, NAV1, NAV2 and the transponder (XPDR). It is not in the normal view. In the editor, put Radios in a panel slot, or a single radio such as COM1. See [Profiles and layouts](#profiles-and-layouts).

| Control | How it works |
|---|---|
| Green number | The active frequency |
| Blue number | The standby frequency. Tap it to type a new one on the keypad, and press ENT |
| ⇄ | Swaps active and standby. COM has the active frequency to the left and NAV has it to the right, as in the G1000 |
| XPDR code | Tap it to type a new code. The green text is the mode, for example ALT |
| IDENT | Lights up while the transponder sends its ident, about 18 seconds |

You do not type the decimal point, and zeros at the end can be left out: 1185 is 118.500. On a PC the ordinary keyboard works too. The mode of the transponder can only be changed in the cockpit. A radio that the aircraft does not have shows a dash.

### MSFS: touch displays

The touch displays are experimental. They are read through a debugging interface inside MSFS, so an update of the simulator can stop them. If MSFS crashes after you have opened the GTC panel, turn them off as described below.

The GTC panel shows the touch controllers of the G3000, for example in the SF50 Vision Jet, and you can press them as in the cockpit: tap a button, or drag to scroll a list. In PitBridge Flight, add the button GTC at the bottom (Edit layout, Buttons at the bottom), or put Displays of the aircraft in a panel slot. With more than one controller, choose it with the buttons above the display.

The labels at the right edge, such as PFD, MFD and NAV COM, belong to keys and knobs beside the display in the cockpit. They cannot be pressed here, use the cockpit for them. The text is in an ordinary font, not the one of the cockpit. The PFD and MFD are not shown. A press only works on a device that may press buttons, and only while "The buttons on the screens may control the game" is ticked on the settings page.

MSFS only lets one program at a time read each display. If you use GlassOut or another program that shows the displays, untick "Show the touch displays of MSFS on the screens" on the settings page on the PC. It is not in the menu under the cogwheel on the screens. PitBridge Flight then never connects to the displays.

| Message | What to do |
|---|---|
| Turned off in the settings | Tick the box on the settings page |
| Another program is using this display, such as GlassOut | Close the display in that program. PitBridge Flight tries again by itself |
| This aircraft has no touch controllers that can be shown | The aircraft has no G3000 controllers |
| The debugger of MSFS does not answer | The simulator is not running a flight, or an update of MSFS has closed this way in |

### MSFS: the aircraft's own controls

Aircraft controls is a panel with switches and knobs from the aircraft you fly: lights, electrics, deice and fuel pumps. MSFS lists them, so another aircraft gives other controls. It is not in the normal view. Choose the base layout Aircraft controls, or put the panel in any slot for instruments, under The aircraft's own controls, see [Profiles and layouts](#profiles-and-layouts).

| Control | How it works |
|---|---|
| LIGHTING, ELECTRICAL, DEICE, FUEL | Chooses which controls are shown. A group that the aircraft lacks is left out |
| A switch | Tap it to switch over. Green is on. It blinks until the aircraft has reacted, and gets a dashed red frame if it did not |
| − and + | Changes a light in steps of 5 %. Hold to continue. MSFS does not say if a light can be dimmed in your aircraft: if it can only be on or off, − and + become a switch after the first + |
| 1/2 › | The next page, when not all of them fit |

The names are the aircraft's own names in MSFS, without the first word, so they can differ from the text in the cockpit. The number at the end tells controls of the same kind apart. ON and OFF are what the aircraft reports for its own switch, not which lamps are lit: in the King Air 350i a light from above shines on the panel while PANEL 1 is OFF. Circuit breakers, covers and buttons that spring back are not in the panel. Some aircraft may ignore a press, or not have any controls that fit here.

### MSFS: helicopters

In a helicopter the screen shows the view Helicopter instead of the Aircraft view, and changes back in an aeroplane. You change it like any other view, see [Profiles and layouts](#profiles-and-layouts). **Same as Aircraft** in the editor turns it off. A profile whose Aircraft view has the base layout Large map, Button panel or Phone keeps it in a helicopter too.

The view has the flight instruments and the map on one side, and the rotor, the torque, the collective and the engine on the other. AGL, GS, VS and OAT are below in figures.

- **NR** is the speed of the main rotor in % of its rated speed.
- **COLL** is the pitch that the collective gives the blades. It rises when you pull the lever up.
- **ROTOR BRK** is lit red while the rotor brake is on.

The flight instruments differ too: no arcs for flaps and stall speed on the airspeed indicator, and no STALL warning. Without an autopilot there is no GPS glidepath on the attitude indicator, and the heading bug is only shown once it is set. Without a NAV radio there is no VOR, LOC or ILS. GEAR is only lit when the gear can be retracted.

A helicopter with a piston engine shows RPM (the main rotor, not the engine) instead of NR, and POWER and MAN where the others show TRQ. The Cabri G2 and the H125 have their own gauges, drawn as on the displays of their cockpits in MSFS 2024. N1 in the H125 has no needle: its scale counts from a limit that changes with the conditions, and MSFS does not send it.

Their Heading Indicator is also drawn as in the cockpit, without the heading in figures. The one in the Cabri G2 only shows the heading. The one in the H125 has the course pointer, the needle that shows how far off the course you are, the heading bug and the glide slope at the sides. The red NAV flag is shown when there is no signal. For the heading in figures, put HDG in the layout, see [Profiles and layouts](#profiles-and-layouts).

In the Cabri G2 this view shows the base layout **Cockpit** by itself. A layout of your own that you have saved for the view is kept: to get the Cockpit, press the gear, **Edit layout**, Helicopter, **Reset the view**. Upright, the panel has the gauges where they are in the cockpit and in the same size. On a screen that lies down they are placed to be larger: the lamps, the engine screen, the NR lamps and the compass on the left, the others on the right with the altimeter in the lower right corner. The panel has the warning lamps, the turn coordinator, the NR lamps, the engine screen, the compass, the altimeter, the attitude indicator, the airspeed indicator, the vertical speed indicator and the course deviation indicator (CDI). The engine screen is dark until the power is on (MASTER). The panel cannot be edited, and it has no figures in the gauges, as the cockpit has none. The view is only the panel, with no map and no figures. The row of switches, the knobs and the radio are not there. Until the rotor is up to speed the engine screen says START and shows the engine RPM (ENG), and its stopwatch stands at zero. After that the stopwatch shows the time since then (or since PitBridge Flight first saw the rotor running), and the battery bar the load of the battery. FL. h is worked out from the fuel flow of the last minute. In another helicopter the view shows Helicopter, and Cockpit comes back with the Cabri. The GOV. OFF lamp is lit while the engine is off or the governor is off. These parts have not been tried in the game yet.

The gauges of the cockpit can also be put in other layouts, under **As in the cockpit**.

### MSFS: engine gauges

Engine gauges show RPM, torque, temperatures, oil and fuel flow. They are not in the normal view. Choose the base layout Engine, or put single gauges in any layout, see [Profiles and layouts](#profiles-and-layouts).

- **Analog or digital:** every gauge comes in both styles. Tap a gauge in the editor and choose under Style.
- **Follows the aircraft:** Gauge 1 to Gauge 8 show the most important gauges of the aircraft you fly, for example RPM first in a Cessna 172 and N1 first in a jet. If the aircraft has fewer gauges, the last places are empty.
- **Always the same:** a gauge such as OIL TEMP stays what it is, and shows a dash in an aircraft without it.
- **Several engines:** there is one needle and one number for each engine.

MSFS does not tell PitBridge Flight where the green, yellow and red arcs are, so they come from a file for each aircraft. These are included: Cessna 152, Cessna 172, Diamond DA62, Air Tractor AT-802, Canadair CL-415, Cessna 208B Grand Caravan EX, Pilatus PC-12 NGX, King Air 350i, Cirrus Vision Jet SF50, Citation CJ4, Citation Longitude, Guimbal Cabri G2, Airbus H125 and Aero L-39 Albatros. In the King Air, EGT, N1 and TRQ have the scales and colors of its displays in MSFS 2024. In the others the limits are those of the real engine, so the cockpit can differ a little.

The L-39 Albatros has four gauges, drawn as in its cockpit in the analog style: the tachometer with both rotors (needle 1 and 2), EGT, the instrument with fuel pressure, oil pressure and oil temperature, and the fuel in kg without the tip tanks.

Other aircraft get the usual gauges for their engine type, mostly without colors. Helicopters get NR and COLL too, see [helicopters](#msfs-helicopters). A red arc there comes from the limit in the aircraft's own MSFS files, which may differ from the cockpit.

An add-on aircraft with the same name as one of these can get its gauges and autopilot panel, although the cockpit is another. The included King Air 350i and 208B files are not used when the name has "Black Square" or "Analog". For other add-ons, make a file of your own as below, it always goes first.

**To add an aircraft,** create the folder `my_aircraft` next to `config.json` and put a text file in it, for example `bonanza.json`:

```json
{
  "match": ["Bonanza"],
  "gauges": [
    {"show": "rpm", "max": 3000, "green": [[1800, 2700]], "red": [[2700, 3000]]},
    {"show": "oil_temp", "unit": "°F", "min": 50, "max": 250}
  ]
}
```

The numbers above are only an example. Take the real ones from the aircraft's handbook or cockpit.

| Field | Meaning |
|---|---|
| `match` | Part of the aircraft's name, as it is written at the top left of the dashboard |
| `not` | Can be left out. The file is not used when one of these is in the name, for example `["Black Square"]`: an add-on aircraft can have the same name but another cockpit |
| `gauges` | The gauges in order. The first one becomes Gauge 1 |
| `show` | `rpm`, `prop`, `man`, `trq` (ft-lb), `trq_pct`, `pwr` (power of a piston engine in %), `itt`, `n1`, `n2`, `egt`, `cht`, `oil_pres` (psi), `oil_temp`, `ff` (gallons per hour) or `ff_pph` (pounds per hour). Also `fuel_pres` (psi), and `rpm2`, `emi` and `fuel_kg` as in the L-39. For helicopters also `nr` (rotor speed in %), `nr_rpm` (the same in RPM) and `coll` |
| `min`, `max` | The ends of the scale. Without `max` the scale grows with the value |
| `green`, `yellow`, `red` | Arcs, each one from and to. There can be several |
| `unit` | `°F` changes a temperature from °C, and `BAR` the oil pressure from psi. Then write the scale and the arcs in that unit too |
| `label` | Another name on the gauge |

The Cabri G2 and the H125 also have their own Airspeed Indicator, and the fuel is in litres in the Cabri and in kilos in the H125. The altitude is shown to the foot. The H125 has its radar altimeter among the engine gauges. The Cabri G2 has the warning lamps of its cockpit in a row under the top row. MSFS sends nothing for the MGB T° lamp, so it is always dark.

A gauge can also have `"dial"`, which draws it as on a cockpit display: the names are in `h125.json` and `cabri-g2.json`. Outside `gauges`, `"compass": "cabri"` or `"compass": "h125"` draws the Heading Indicator as in that helicopter. `"faces": "cabri"` draws the attitude indicator, altimeter, turn coordinator and vertical speed indicator as in the Cabri, `"screen": "cabri"` sends what the engine screen needs, and `"cockpit"` places the panel of the base layout Cockpit: `"size"` is the width and height of the panel, and `"places"` lists each view as a name and `x`, `y`, width and height; `"wide"` can give another `"size"` and `"places"` with the same names for a screen that lies down. `"asi"` (`cabri`, `h125`) does the same for the Airspeed Indicator, `"warnings": "cabri"` adds the warning lamps, `"fuel"` (`L`, `KG`) sets the unit of the fuel, and the gauge `radalt` is a radar altimeter.

In the King Air 350i the autopilot buttons and knobs also have the order and the names of the cockpit, with YD and SPEED. Its VNAV, 1/2 BANK and CPL are not there. In your own file you can do the same with `"autopilot"`. Those you leave out are hidden:

```json
"autopilot": {
  "buttons": {"fd": "FD", "nav": "NAV", "apr": "APPR", "ap": "AP"},
  "knobs": {"spd": "SPEED", "hdg": "HDG", "alt": "ALT"}
}
```

The buttons are `ap`, `fd`, `hdg`, `nav`, `apr`, `alt`, `vs`, `flc` and `yd`, and the knobs `hdg`, `alt`, `vs`, `crs` and `spd`. A name has at most 8 characters.

The Cirrus Vision Jet has no taxi, navigation or beacon light that can be switched, so the lamps TAXI, NAV and BCN and the buttons TAXI, NAV LT and BCN are not shown in it. The included file says which with `"no_lights": ["taxi", "nav", "bcn"]`.

In the Cirrus Vision Jet, P-BRK, GEAR, LAND and the flaps set the controls of the aircraft itself, because it takes back the ordinary MSFS commands. The included file says which with `"inputs"`. A file of your own for the Vision Jet replaces the included one, so it needs the same line:

```json
"inputs": {"PARKING_BRAKES": "SF50_HANDLING_PARKING_BRAKE", "GEAR_TOGGLE": "SF50_HANDLING_LANDING_GEAR_LEVER", "LANDING_LIGHTS_TOGGLE": "SF50_LIGHTING_LANDING_LIGHTS", "FLAPS": {"control": "SF50_HANDLING_FLAP_SELECTOR", "max": 2}}
```

Your file is used before the included ones. Changes are read while you fly, and mistakes are explained in the log: click the icon in the taskbar and choose Show the log.

### MSFS: autopilot panels

Some autopilots can be shown as the panel in the cockpit, with − and + instead of the knobs. Choose the base layout **Autopilot**, or put **Autopilot, follows the aircraft** in a large slot.

![The G1000 in the Cessna 172, with made-up data](images/flight-g1000.png)

| Panel | Aircraft | `panel` |
|---|---|---|
| G1000 | Cessna 172 | `g1000` |
| G1000 with YD | Diamond DA62 | `g1000yd` |
| GMC 710 | Cessna 208B | `gmc710` |
| King Air | King Air 350i | `kingair` |
| CJ4 | Citation CJ4 | `cj4` |
| PC-12 | Pilatus PC-12 NGX | `pc12` |
| Vision Jet | Cirrus Vision Jet SF50 | `sf50` |

- A G1000 fills the whole page. The other panels have flight instruments under them. The panel of the Vision Jet is higher, so on a screen in landscape there may be room for only one row of them.
- In the DA62 the autopilot keys are on the display to the right. Here they are beside the flight instruments.
- Hold − or + to repeat. The wheel, NOSE UP and NOSE DN change the speed in FLC, the vertical speed in VS and otherwise the pitch.
- Grey keys do nothing: there is no known command for them.
- The green lines in the GMC 710, King Air, CJ4 and Vision Jet show the modes that are on. The cockpit shows them on the displays instead. The PC-12 has lamps above its keys, as in the cockpit.
- When the autopilot is switched off, AP flashes in yellow on the G1000 for 5 seconds.
- APR (APPR) only stays on when there is an approach to follow: an ILS on NAV1, or an approach loaded in the GPS.
- A key is lit when its mode is on or armed. The G1000 writes armed modes in white and active ones in green.
- BARO has the unit you chose for QNH.

An aircraft without an autopilot gets no panel, and one without a drawn panel says so. You can then choose a panel yourself, in one of two ways. The keys send ordinary MSFS commands, so most of them work in other aircraft too, but some aircraft may ignore a key.

**On the screen, for every aircraft you fly:**

1. Press the gear button and **Edit layout**, and choose the view **Aircraft** under Edit view.
2. Choose the base layout **Autopilot**.
3. Tap the large slot at the top.
4. Under **Autopilot as in the cockpit**, choose for example **Autopilot, G1000**.
5. Press **Save**.

The panel stays the same when you change aircraft. To go back, tap the panel in the editor and choose **Autopilot, follows the aircraft**.

**In a file, for one aircraft:**

1. Create the folder `my_aircraft` next to `config.json`, if you do not have it.
2. Put a text file in it, for example `bonanza.json`, with the name of the aircraft, the panel and the engine gauges:

   ```json
   {
     "match": ["Bonanza"],
     "panel": "g1000",
     "gauges": [
       {"show": "rpm"},
       {"show": "man"},
       {"show": "ff"}
     ]
   }
   ```

3. Change `match` to a part of the aircraft's name, as it is written at the top left of the dashboard.
4. Change `panel` to one of the names in the table above.
5. Change `gauges` to those of the aircraft. They must be there, and replace the gauges that the aircraft had before. See [MSFS: engine gauges](#msfs-engine-gauges).
6. Choose the base layout **Autopilot** on the screen, with **Autopilot, follows the aircraft** in the large slot. It is there from the start.

## Profiles and layouts

A profile holds one layout for each view. Each device remembers which profile it uses, so the tablet and the PC can show different things. A view you have not changed keeps its normal look.

**Devices that use the same profile show the same layouts.** If you change it on one iPad, it changes on the other one too. To change only one of them:

- **Before you start:** press the gear and **Edit for this screen only**.
- **When you save:** press **Save on this screen only** in the editor, instead of Save.

Both make a copy of the profile when you save, for example "Standard iPad", and that device uses it from then on. The old profile is not changed. To go back, press the gear and choose the old profile.

Everything here starts with the gear button at the top right. What you see first only changes the screen you are holding: night mode and the profile.

### Change a layout

1. Press the gear button and **Edit layout**, and choose the view under Edit view.
2. Choose a base layout.
3. Tap a slot and choose what to show there. To swap two slots, tap one and then the other.
4. Press Save. Undo takes back one step, and Cancel drops all changes.

"Reset the view" brings back the normal look.

### Buttons that change the view

A row of buttons at the bottom can change what the screen shows, for example COCKPIT, ENGINE, NAV, RADIO and CONTROLS.

1. Press the gear button and **Edit layout**.
2. Choose the views under "Buttons at the bottom". With only one chosen there is no row. The choice is saved when you press **Close**, for the screens chosen under "Who gets the change?" at that moment.

COCKPIT is the view you have already. The others start with a ready layout, and you change them like any other view: press the gear and Edit layout, and choose the view under Edit view. MSFS has six views and DCS World has COCKPIT and ENGINE.

The choice of buttons is saved in the profile. Which view is shown is up to each device, so one iPad can show NAV while another shows ENGINE.

### Night mode

Press the gear button and choose On under **Night mode**. The colors become dimmer, for a dark room. Each device remembers its own choice. Turn down the brightness of the screen too, PitBridge Flight cannot do that.

The map becomes dimmer too.

### Custom buttons

Tap a button slot, or a tile in Status, and look for Custom button.

- **MSFS:** type an event name from the Event IDs list in the MSFS SDK, for example `PITOT_HEAT_TOGGLE`.

### More with profiles

Press the gear button and **Manage profiles**.

- **Create:** a new profile starts as a copy of the current one.
- **New window:** opens a profile in its own window, for example on a second screen.
- **Share:** save a profile to a file and send it to a friend, who loads it in their PitBridge Flight. This is not available in the iPad home screen app.

## Settings

The settings page is at http://localhost:8765/settings.html, and only opens on the PC that runs PitBridge Flight. The first time you start it opens by itself. After that, press the gear button on the dashboard and then the settings at the bottom, which opens it in a window of its own.

At the top it shows if the game is connected, and has these buttons:

| Button | What it does |
|---|---|
| Open the dashboard | Opens the dashboard in the web browser |
| Restart | Starts PitBridge Flight again, for example after a change of the port |
| Close PitBridge Flight | Press twice. Closes the program |
| Latest messages | The latest lines of the log, `bridge.log` |

| Setting | What it does | Takes effect |
|---|---|---|
| Show on the home network | Lets other devices open the dashboard. On from the start | After a restart |
| The buttons on the screens may control the game | Untick to only show data | At once |
| Show the touch displays of MSFS on the screens | Untick if you use GlassOut or another program that shows the displays | At once |
| Port | The number after the colon in the address. Normally 8765 | After a restart |
| Connect DCS World | Shows the line for `Export.lua` | |
| Tablet or phone | Shows the address and its QR code | |
| Devices | Shows new and paired devices, and the pairing code | At once |
| Serial port | For a button box. Leave empty if you do not have one | After a restart |

Press Save after a change.

## Your files and updating

1. Close PitBridge Flight.
2. Unpack the new zip file and copy the new folder `PitBridge-Flight` over the old one, before you start the new version.

Your files are not in the zip file, so they are kept. You can switch between the exe and manual versions the same way. Do not copy a folder where PitBridge Flight has already been used, because its settings replace yours.

PitBridge Flight saves everything in its own folder, except the paired devices. They are in `%LOCALAPPDATA%\PitBridge`.

| File | Holds | If it is missing |
|---|---|---|
| `config.json` | Settings | You have to enter them again |
| `layout.json` | Profiles and custom layouts | You get the standard views and profiles |
| `%LOCALAPPDATA%\PitBridge\devices.json` | Paired devices | You have to pair them again |
| `%LOCALAPPDATA%\PitBridge\dcs-export.lua` | The script that DCS runs, if you have added the line | It is written again when PitBridge Flight starts |
| `my_aircraft` | Your own files with engine gauges | Those aircraft get the included or the usual gauges |
| `bridge.log` | Log for troubleshooting | A new one is created |

If you install to a new folder instead, copy `config.json` and `layout.json`.
Copy the folder `my_aircraft` too if you have one.

## Troubleshooting

Start with the text on the dashboard and in the log. Click the icon in the taskbar and choose Show the log, or open `bridge.log` in the program's folder. It usually names the problem.

**Report a problem:** press the gear button and **Report a problem**. It shows the version and opens the report form for testers on GitHub. On an iPad that runs the page from the home screen, the form opens in Safari (iPadOS 17 or newer). The form needs the GitHub account that was invited as a tester. Without one, email pitbridgeapp@gmail.com and give the version. Never include a password.
The same page has **Copy troubleshooting info**: the version, Windows, the state of the games, the latest lines of the log and the browser of the screen. Your user name, the computer's name and network addresses are taken out. Read the text before you paste it into a report.

| What you see | What to do |
|---|---|
| "Windows protected your PC" | Choose More info and then Run anyway, if you downloaded the file from [Releases](../../releases) here |
| Smart App Control blocks the exe | Use the manual version |
| Microsoft Defender, another antivirus or your web browser says the file is dangerous | Do not run it yet. It can be a mistake, so compare the SHA-256 sum of the zip file with the one on the project's page on GitHub. The quick start there shows how. Report the warning there, with the name of the program that warned and what it said |
| "Python is missing" | Install Python 3.11 or later from python.org and start again |
| "MSFS: waiting for the simulator" | Start MSFS and load a flight |
| "DCS: waiting for a flight" during a mission | Check the line in `Export.lua`, see [Connect the games](#connect-the-games), and start the mission again |
| "DCS: this server does not allow programs to read the aircraft" | Nothing. The server you play on has turned it off |
| "port 8765 is already in use" | PitBridge Flight is already running, or another program uses the port. Click the icon in the taskbar, maybe behind the arrow next to the clock, and choose Close. If there is no icon, close the other program that uses the port |
| Nothing seems to happen when you start the exe | It has no window. Look for the icon behind the arrow next to the clock. If it is not there, read `bridge.log` in the program's folder |
| The settings page says that there is a mistake in `config.json` | The text says which line or setting is wrong. Correct it in Notepad and press Restart, or start over with the default settings. The old file is then kept as `config.json.bad` |
| The tablet cannot open the page | Check that "Show on the home network" is ticked on the settings page and that the address there is the same. If you said no to Windows Firewall, open "Allow an app through Windows Firewall" in Windows and tick Private for PitBridge Flight or Python |
| The tablet asks for a code | See [Pair the device](#pair-the-device) |
| Buttons at the far right of an iPad do not respond | Turn the iPad to portrait and back |
| A custom layout looks wrong | Open the editor and choose "Reset the view" |

If you need help, send `bridge.log`.
