# Guides – Home Automation Display

[Deutsch](../de/README.md)

Step-by-step guides, also for beginners. Best followed in this order – each step builds on the previous one.

**New here?** Start with [What can the display do?](00-features.md)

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
| 5 | [Modbus](05-modbus.md) | Use the display and plug-ins in the Miniserver, transfer them into the Miniserver program automatically |
| 6 | [Nuki](06-nuki.md) | Pair Smart Lock and Opener over Bluetooth |
| 7 | [Shelly](07-shelly.md) | BLU sensors, Wi-Fi plugs and presence sensors |
| 8 | [Weather forecast, calendar, departures and PV forecast](08-weather-calendar.md) | Set up services, calendar rules for the home automation, departures of Wiener Linien and the ÖBB, PV yield forecast |
| 14 | [MQTT – Zigbee, Tasmota & co.](14-mqtt.md) | Display as MQTT broker, topics as inputs and outputs of the Miniserver |

## Everyday use

| No. | Guide | What it covers |
|---|---|---|
| 9 | [Settings on the display](09-display-settings.md) | Wi-Fi, brightness, screensaver, night mode, access |
| 10 | [Software update](10-software-update.md) | Update one display or all at once |
| 11 | [Backup and restore](11-backup-restore.md) | Backup, export, replacing a display |
| 12 | [Troubleshooting](12-troubleshooting.md) | Common problems and their solution |
| 13 | [Supported blocks](13-blocks.md) | Every Loxone block with picture and description |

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
| **Modbus** | the language Miniserver and display use to exchange values |
| **IP address** | the address of a device in the network, e.g. 192.168.1.24 |
| **LAN / Wi-Fi** | network with / without a cable |
| **Transfer** | send the settings from the config tool to the display |

The pictures show example data. They are recreated with `python -m tools.guide_shots --lang en`.
