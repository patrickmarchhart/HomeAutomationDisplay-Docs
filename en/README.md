# Guides – Home Automation Display

[Deutsch](../de/README.md)

Step-by-step guides, also for beginners. Best followed in this order – each step builds on the previous one.

**New here?** Start with [What can the display do?](00-features.md)

All guides in one file: [manual as PDF](../../../releases/download/aktuell/Manual-Home-Automation-Display-EN.pdf) · Windows program: [download the config tool](../../../releases/download/aktuell/HomeAutomationDisplayConfig.exe)

## Setting up

| No. | Guide | What it covers |
|---|---|---|
| 1 | [Getting the display into the network](01-network.md) | Switch on, LAN cable or Wi-Fi, read the address |
| 2 | [Finding the display in the config tool – device management](02-device-management.md) | Search, identify, assign, connect, password, manage all displays |
| 3 | [Connecting the Miniserver and the first page](03-first-page.md) | Prepare Loxone, enter the Miniserver, first tile |
| 4 | [Designing pages](04-designing-pages.md) | Tabs, tiles, size, screens, preview |

## Devices and Miniserver

| No. | Guide | What it covers |
|---|---|---|
| 5 | [Modbus and intercommunication](05-modbus.md) | Use the display and devices in the Miniserver, transfer them into the Miniserver program automatically |
| 6 | [Nuki](06-nuki.md) | Pair Smart Lock and Opener over Bluetooth |
| 7 | [Shelly](07-shelly.md) | BLU sensors, Wi-Fi plugs and relays, dimmers, RGBW, bulbs (Gen1 too), presence sensors |
| 8 | [Weather, calendar and more services](08-weather-calendar.md) | Weather forecast, calendar, guest Wi-Fi as a QR code, timer, notifications with speech output; calendar rules for the home automation, departures of Wiener Linien and the ÖBB, PV yield forecast |
| 14 | [MQTT – Zigbee, Tasmota & co.](14-mqtt.md) | Display as MQTT broker, topics as inputs and outputs of the Miniserver |

## Everyday use

| No. | Guide | What it covers |
|---|---|---|
| 9 | [Settings on the display](09-display-settings.md) | Wi-Fi, brightness, screensaver, start page, night mode, access |
| 10 | [Software update](10-software-update.md) | Update one display or all at once |
| 11 | [Backup and restore](11-backup-restore.md) | Backup, export, replacing a display |
| 12 | [Troubleshooting](12-troubleshooting.md) | Common problems and their solution |
| 13 | [Supported blocks](13-blocks.md) | Every Loxone block with picture and description |

## Own controller (PLC)

| No. | Guide | What it covers |
|---|---|---|
| 15 | [PLC – your own controller inside the display](15-plc.md) | Build logic graphically, simulate, transfer, watch live, tiles, several displays |
| 16 | [PLC blocks](16-plc-blocks.md) | Every block of the PLC with a short description |

## Small glossary

| Term | Meaning |
|---|---|
| **Display** | the touch device on the wall |
| **Config tool** | the Windows program `HomeAutomationDisplayConfig.exe` that sets up the displays |
| **Device** (in the config tool) | the entry for one display on your PC |
| **Miniserver** | the Loxone controller of your home |
| **Loxone Config** | Loxone's program for programming the Miniserver |
| **Block** | a function in the Miniserver, e.g. lighting controller or blinds |
| **Tile** | the area on the display that shows and operates a block |
| **Tab** | a page of the display; you swipe between tabs |
| **Plug-in** | a device or service the display talks to itself (Nuki, Shelly, weather, calendar) |
| **Modbus** | one language Miniserver and display use to exchange values (the Miniserver polls) |
| **Network intercommunication** | the second language: Miniserver and display send each other values; every device is a **peer** |
| **IP address** | the address of a device in the network, e.g. 192.168.1.24 |
| **LAN / Wi-Fi** | network with / without a cable |
| **Transfer** | send the settings from the config tool to the display |
| **PLC** | the built-in controller of the display; runs your own logic, even without a Miniserver |
| **PLC block** | a function of the PLC, e.g. AND, schedule or lighting controller; connected with lines on the drawing area |
| **Memory flag** | a stored value that the whole logic can read and write |
| **Simulation** | the logic runs on the PC for testing instead of in the display |
| **LiveView** | shows the values of the logic that is running in the display |

The pictures show example data. They are recreated with `python -m tools.guide_shots --lang en`.
