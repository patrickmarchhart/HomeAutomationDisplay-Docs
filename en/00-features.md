# What can the Home Automation Display do?

[← Overview](README.md) · [Deutsch](../de/00-funktionen.md)

**Your Loxone home at a glance – right on the wall, no phone, no app.**

Control lights, shading, heating, energy, music and the door lock with one tap on a touch display. You decide what
appears where: in the config tool on your PC you design your pages by drag & drop, with a preview, and send them to
the display with one click.

**New:** if you want, the display also controls your home itself – with the built-in
[PLC](#your-own-controller--even-without-a-miniserver), no Miniserver needed.

## Two sizes – one way to use it

| Compact: square, 480 × 480 | Spacious: 8 inch, 1280 × 800 |
|---|---|
| ![Square display](img/display_page.png) | ![8-inch display](img/display_page_8inch.png) |
| Fits where a light switch would be. Ideal for single rooms: lights, blinds and room climate always at hand. | The control centre for the whole house. Plenty of room for tiles, energy flow, calendar and weather on one page – mounted in landscape or portrait. |

Both versions run the same software and use the same config tool. Your pages adapt to the size.

## Design your display your way

No rigid template: you decide what goes where and how it looks.

- **Tabs in your order** – by room, floor or topic such as "Energy" and "Garden", each with its own name and icon.
  On the display you swipe between the tabs.
- **Arrange tiles freely** – drag & drop to any place, in any size, snapping to halves, thirds and quarters. A tile
  can also fill the whole page.
- **Your own labels** – give each tile the name you want instead of the one from Loxone Config; or show just the icon
  without text.
- **Your own icons and colours** – icons from the library or your own SVG files, tile colours automatically by
  function or chosen individually. Lighting moods and selection buttons can be renamed and given icons too.
- **Your style** – light or dark design, pages longer than the screen (just keep swiping).

The **preview** in the config tool shows every change as it will look on the display – once everything is right,
send it with one click.

| Dark design | Light design |
|---|---|
| ![Dark design](img/display_page.png) | ![Light design](img/display_page_light.png) |

**Every tile the way you want it:** your own title, icon and colour – or lighting moods with your own names and
symbols, e.g. "Cinema" instead of "TV".

| Label a tile, choose icon and colour | Rename lighting moods and give them icons |
|---|---|
| ![Tile settings](img/tool_tile_dialog.png) | ![Lighting moods](img/tool_mood_dialog.png) |

![Designing pages in the config tool](img/tool_main.png)

[Designing pages](04-designing-pages.md)

## All your Loxone blocks – beautifully as tiles

The display recognises more than 50 Loxone block types automatically and shows each as a fitting tile: a dimmer as
a slider, the room controller as a dial, the blind with a window picture, the energy flow as a live graphic. A tap
operates it, a **gear** or **button i** opens all details.

| Light | Shading | Climate | Energy |
|---|---|---|---|
| ![Lighting controller](img/blocks/LightControllerV2.png) | ![Blind](img/blocks/Jalousie.png) | ![Room controller](img/blocks/IRoomControllerV2.png) | ![Energy flow](img/blocks/EFM.png) |

Any tile can also fill a whole page – for example the energy flow as a large dashboard.

![Energy flow over the whole page](img/blocks/EFM_full.png)

All blocks with pictures: [Supported blocks](13-blocks.md)

## Your own controller – even without a Miniserver

**The display is not only for operating, it is the brain as well.** With the built-in **PLC**, your own home
automation runs right inside the display: motion detectors switch the light, the schedule controls the heating, the
shading follows the sun, the energy manager charges the car with your solar power. You don't need a Miniserver for
this, and if you have one, both work hand in hand.

![PLC editor](img/plc_editor.png)

- **Program like a pro, as easy as drawing:** drag blocks from the palette, connect them with lines, done. If you know
  Loxone Config, you'll feel at home right away.
- **About 170 blocks** modelled on Loxone: logic and timers, lighting controller with colour wheel and moods, shading
  with sun position automatic, room controller, ventilation, sauna, pool, irrigation, burglar alarm, fire alarm,
  alarm clock, meters, energy manager, PV forecast, spot price optimizer, e-mail …
- **Test first, then switch on:** the simulation runs your logic on the PC, in fast motion if you like. Only when
  everything fits does it go to the display with one click.
- **Watch live and intervene:** LiveView shows every value while the logic runs in the display. Force values, change
  parameters during operation, and every intervention is logged.
- **Your devices are ready right away:** Shelly switches, dimmers and RGBW, BLU sensors and buttons, Nuki, Modbus
  devices and the display itself are available as inputs and outputs, plus virtual inputs and outputs over HTTP and
  UDP.
- **Tile included:** lighting controller, room controller, alarm & co. appear as a tile if you want, just as
  beautiful and easy to use as the tiles of the Miniserver.
- **Runs and runs:** the logic works in a fixed 50 ms cycle, even when the PC is off. States and meter readings
  survive every restart, and the backup saves everything.

| Lighting controller | Settings via the gear | Simulation |
|---|---|---|
| ![Lighting controller](img/plc_light.png) | ![Settings window](img/plc_settings.png) | ![Simulation](img/plc_simulation.png) |

[PLC guide](15-plc.md) · [All PLC blocks](16-plc-blocks.md)

## Weather and calendar – your day at a glance

The weather forecast for your location and the family's appointments from Google, Outlook or iCloud appear right on
the display. If you have hay fever, you can also be warned of birch, grass and more – in clear levels from "low"
to "very high". Appointments coloured by calendar, with a day view. The display reads any calendar in **ICS format** (iCal link) –
Google, Outlook/Microsoft 365, iCloud or any other service that offers an ICS link. Read-only and without signing in
to your calendar account. Especially handy: keywords such as "holiday" or "home office"
switch operating modes in the Miniserver automatically – the heating knows nobody is home.

Both fit as a small tile next to other blocks or fill a whole page – as an information screen, e.g. in the hallway.

| | Tile | Whole page |
|---|---|---|
| **Weather** | ![Weather as a tile](img/blocks/PluginForecast.png) | ![Weather over the whole page](img/blocks/PluginForecast_full.png) |
| **Calendar** | ![Calendar as a tile](img/blocks/PluginCalendar.png) | ![Calendar over the whole page](img/blocks/PluginCalendar_full.png) |

Month view on the 8-inch display:

![Calendar on the 8-inch display](img/display_calendar_8inch.png)

[Set up weather forecast and calendar](08-weather-calendar.md)

## Departures – never chase the metro again

When is the next U1, when the train to Wiener Neustadt? The tile shows the departures of Wiener Linien and the ÖBB in
real time, in the colours of the lines, for trains with platform and delay – and
only those you can still reach on foot. You see disruptions before you leave the house. With the gear you choose
right on the display which kinds of transport appear – only the U-Bahn, only trains or everything.

| Tile | All departures |
|---|---|
| ![Departures as a tile](img/blocks/PluginDepartures_full.png) | ![All departures with a disruption](img/blocks/PluginDepartures_window.png) |

[Set up departures](08-weather-calendar.md#departures-wiener-linien-öbb)

## Timer – the kitchen timer on the wall

One tap with wet hands and the time is running. Your own times such as “Soft-boiled eggs” or “Pasta” start with one tap.
When the time is up, the display switches on and rings – and if you like, the Miniserver flashes the light, too.

| Tile | Quick choice | Time is up |
|---|---|---|
| ![Timer as a tile](img/blocks/PluginTimer_full.png) | ![Timer with quick choice](img/blocks/PluginTimer_window.png) | ![Time is up](img/display_timer_ring.png) |

[Set up a timer](08-weather-calendar.md#timer-kitchen-timer)

## Notification – the Miniserver speaks up

“The washing machine is done”: the Miniserver sends a text, the display shows it in full screen, plays a sound and, if
you like, reads it aloud – with a voice that speaks offline on the display. Tap OK or wait for the set time, and the
message is gone. Only with network intercommunication.

<img src="img/display_notify.png" alt="Notification in full screen" width="420">

[Set up a notification](08-weather-calendar.md#notification)

## Guest Wi-Fi – scan instead of typing

Visitors ask for the Wi-Fi? Tap the tile, hold up the phone, done. The password lies only on the display.

| Tile | QR code |
|---|---|
| ![Guest Wi-Fi as a tile](img/blocks/PluginWifiQr_full.png) | ![QR code of the guest Wi-Fi](img/blocks/PluginWifiQr_window.png) |

[Set up the guest Wi-Fi](08-weather-calendar.md#guest-wi-fi-qr-code)

## PV forecast – know when the sun delivers

How much power will your PV system deliver today, tomorrow and the day after? The display computes it from the
irradiance forecast for up to 6 roof planes – east-west roofs included – and shows the course over the day. The
values go to the Miniserver as well: boiler, heat pump or wallbox run when the sun shines.

| Tile | Forecast |
|---|---|
| ![PV forecast as a tile](img/blocks/PluginPvForecast_full.png) | ![Forecast with hourly bars](img/blocks/PluginPvForecast_window.png) |

[Set up the PV forecast](08-weather-calendar.md#pv-forecast)

## MQTT – Zigbee, Tasmota & co. in the Miniserver

Zigbee sensors, Tasmota plugs, ESPHome projects: the display is their MQTT broker and passes the values on to the
Miniserver as inputs – and switches the devices with its outputs. The config tool finds the topics with "Search the
broker", well-known devices get their switch command along.

![MQTT device in the config tool](img/tool_mqtt.png)

[Set up MQTT](14-mqtt.md)

## The front door under control – Nuki on the display

Nuki Smart Lock and Nuki Opener connect directly to the display over Bluetooth – no bridge needed. Lock, unlock,
open the door, see the battery level. And because the state also reaches the Miniserver, "leaving home" can, for
example, check automatically that the door is locked.

The **Miniserver also controls lock and opener over the network intercommunication** – the display is the bridge:

| | Outputs (the Miniserver switches) | Inputs (the Miniserver reads) |
|---|---|---|
| **Smart Lock** | lock, unlock, open the door | lock state, door sensor, battery, last action and trigger, error |
| **Opener** | ring to open on/off, open the door, continuous mode on/off | state, ring to open, continuous mode, battery, last action, error |

So "leaving home" can lock the door automatically, or the doorbell opens for the parcel service during the day. The
config tool can write the inputs and outputs straight into the Miniserver program ([Miniserver](05-modbus.md)).

| Nuki Smart Lock | Nuki Opener |
|---|---|
| ![Nuki](img/blocks/PluginNuki.png) | ![Nuki Opener](img/blocks/PluginNukiOpener.png) |

[Set up Nuki](06-nuki.md)

## Shelly sensors without extra hardware

The display is also a receiver for Shelly devices: BLU window and motion sensors, temperature, buttons, Wi-Fi plugs
and relays with power metering, dimmers, RGBW devices and bulbs, and the radar presence sensor – older Gen1
devices as well as Gen2 to Gen4. Everything arrives as an input in the Miniserver – an
inexpensive way to extend your Loxone system without new wiring. Changes arrive immediately.

| Window and door sensor (Bluetooth) | Plug with power metering (Wi-Fi) |
|---|---|
| ![Shelly BLU door/window](img/tool_shelly_sensor.png) | ![Shelly plug](img/tool_shelly_plug.png) |

The Miniserver reads and switches everything over the **network intercommunication** – the display is the bridge:

| Device | Outputs (the Miniserver switches) | Inputs (the Miniserver reads) |
|---|---|---|
| **BLU sensors** (door/window, motion, H&T, button) | – | window contact, motion, tilt, temperature, humidity, brightness, button presses, battery, online |
| **Wi-Fi plug / relay** | on/off | switch state, power, voltage, current, energy, temperature, error |
| **Light devices** (dimmer, RGB, RGBW, tunable white, bulbs) | dimmer actuator 0–100 %, SMART actuator of the light controller (colour, colour temperature, fading time) | state, brightness, online |
| **Radar presence sensor** | – | presence overall and per zone, number of people, brightness level, online |
| **Weather station** | – | temperature, humidity, air pressure, wind, gusts, wind direction, rain, UV, brightness, dew point |

The config tool can write the inputs and outputs straight into the Miniserver program ([Miniserver](05-modbus.md)).

**Radar presence sensor Shelly Presence Gen4:** unlike a classic motion detector, the radar also detects people
sitting still on the sofa or working at the desk. Besides the main zone you define up to four zones of your own –
e.g. sofa, dining table, desk – and simply draw them with the mouse in the config tool, matching the mounting
position. The Miniserver gets presence per zone, the number of people and the brightness: lights and heating react
exactly where someone is.

![Presence zones in the config tool](img/tool_presence_zones.png)

[Set up Shelly](07-shelly.md)

## Quiet when you don't need it

After a time without use that you choose, the display switches to a screensaver with a large, easy-to-read clock
and date – readable from across the room. One tap and the page is back.

If you like, the display returns to your **start page** by itself after a while – chosen with a longer press on the
tab ([Start page](09-display-settings.md#start-page)).

For wiping the screen there is the **cleaning mode**: wipe from the top down and the display ignores touches for two
minutes ([Locking and cleaning the display](09-display-settings.md#locking-and-cleaning-the-display)).

| Square | 8 inch |
|---|---|
| ![Screensaver](img/display_screensaver.png) | ![Screensaver 8 inch](img/display_screensaver_8inch.png) |

## Night mode – easy on the eyes in the bedroom

In the evening the whole display turns dark and warm: pages, tiles and clock appear in a subdued colour of your
choice, e.g. amber, with their own, very low brightness. No glaring white light in the bedroom or children's room –
and everything stays readable and usable.

Your Miniserver switches night mode: with a timer, with "good night" or when the lights go off – over the
network intercommunication, without extra wiring. You set colour, colour brightness and brightness on the display; **Preview (10 s)** shows the
result immediately. [Settings on the display](09-display-settings.md) · [Miniserver](05-modbus.md)

| Day | Night |
|---|---|
| ![Page by day](img/display_page_8inch.png) | ![The same page in night mode](img/display_night_8inch.png) |

## Alarm clock – woken gently, with the house thinking along

The Loxone alarm clock becomes a tile on the bedside display: a large clock with the date and the next wake time.
The gear opens wake times, wake-up sound and snooze.

- **Default alarm with one tap** – the button at the top right switches the default alarm (Touch Nightlight) on or
  off and shows its time.
- **Your own wake-up sound** – your own MP3 or WAV files through the config tool.
- **Reliable** – if the Miniserver does not wake you, the display can ring by itself.
- **In view** – the next wake time is also shown in the screensaver, all night long.
- **More than an alarm clock** – because it is a Loxone block, your Loxone programming can let the alarm also open
  the blinds, dim the light up slowly or preheat the bathroom.

| Large clock | In night mode | Settings |
|---|---|---|
| ![Alarm clock with the large clock](img/display_alarmclock.png) | ![Alarm clock in night mode](img/display_alarmclock_night.png) | ![Alarm clock settings](img/blocks/AlarmClock_window.png) |

[Alarm clock](09-display-settings.md#alarm-clock)

## Always informed

The heart icon in the status bar shows Miniserver messages (e.g. "window open") and the state of all devices:
battery low, device offline. You notice problems before they get in the way.

![Messages](img/display_status.png)

## Works hand in hand with the Miniserver

Everything the display knows and does – Nuki, Shelly, calendar, weather, brightness, night mode – is available to
the Miniserver over the **Loxone network intercommunication**, in both directions, encrypted if you like. Every device is a peer of its own named “device - room” – Shelly lights even as real smart
actuators. If you like, the config tool enters the inputs and outputs **into your Miniserver program automatically**
and keeps names, rooms and categories there up to date. No typing in addresses.

When a value changes – a window opens, the Nuki locks, an appointment starts – the display sends it to the
Miniserver **immediately and directly**, without waiting for the next poll. Your Loxone programming reacts without
delay.

![Overview of the Miniserver IOs](img/tool_modbus_overview.png)

[Network intercommunication and Miniserver](05-modbus.md)

## One program for all displays

The config tool finds the displays on the network by itself. Several displays, updates for all of them at once,
backup and restore – all in one place. The program finds new versions by itself and updates itself with one click if you
want.

![Device management](img/tool_device_manager.png)

[Device management](02-device-management.md) · [Designing pages](04-designing-pages.md) · [Software update](10-software-update.md)

## Security – down to every tap

Secured blocks such as the alarm system or the access control (NFC Code Touch) ask for the Miniserver's
visualisation password before they switch. Nothing gets armed or disarmed by accident or by unauthorised people.

You choose how to enter it: a large **digit keypad**, like a classic alarm panel, or the full **keyboard** for
passwords with letters. "ABC" switches from the keypad to the keyboard at any time.
[Settings on the display](09-display-settings.md)

| Alarm system | Keypad | Keyboard |
|---|---|---|
| ![Alarm system](img/blocks/Alarm.png) | ![Keypad](img/display_password_keypad.png) | ![Keyboard](img/display_password_keyboard.png) |

The display itself is protected too: access only with a password, display settings protected by a PIN, encrypted
and signed updates, a firewall that allows only what is needed. Control runs locally on your home network – no cloud
account.

## Key facts

| | |
|---|---|
| **Displays** | 480 × 480 (square) and 8 inch 1280 × 800 (landscape or portrait) |
| **Miniserver** | Loxone Miniserver Gen 1 and Gen 2, local or via Remote Connect |
| **Blocks** | more than 50 Loxone block types as tiles – light, shading, climate, energy, alarm, audio, intercom … ([list with pictures](13-blocks.md)) |
| **Own controller (PLC)** | logic right in the display, with or without a Miniserver: about 170 blocks modelled on Loxone, graphical editor, simulation on the PC, LiveView with interventions, tiles for the PLC blocks, several displays ([guide](15-plc.md)) |
| **Design** | free arrangement of tiles, any number of tabs, pages longer than the screen, own icons, colours, light/dark |
| **On the display** | screensaver with a large clock, night mode, alarm clock, doorbell, Miniserver messages |
| **Devices directly on the display** | Nuki Smart Lock and Opener (Bluetooth), Shelly BLU sensors, Shelly Wi-Fi plugs, relays, dimmers, RGBW devices and bulbs (Gen1 to Gen4) and radar presence sensors (Presence Gen4), Bambu Lab 3D printers, MQTT broker for Zigbee2MQTT, Tasmota, Shelly, ESPHome … |
| **Internet services** | weather forecast with pollen warning (Open-Meteo), real-time departures of Wiener Linien and the ÖBB (unofficial), PV yield forecast for up to 6 roof planes, calendar in ICS format, read-only (Google, Outlook, iCloud …) |
| **Miniserver connection** | network intercommunication in both directions, encrypted if you like, changes are sent immediately; the config tool writes the inputs/outputs **into the Miniserver program automatically** |
| **Management** | find and identify displays on the network, several displays, updates for all at once, config tool updates itself, backup and restore |
| **Security** | visualisation password for alarm & co. via keypad or keyboard, password for access, settings PIN, encrypted and signed updates, firewall |
| **Languages** | German and English (automatically like the Miniserver) |
