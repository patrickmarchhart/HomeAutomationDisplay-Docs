# 8. Weather, calendar and more services

[← Overview](README.md) · [Deutsch](../de/08-wetter-kalender.md)

Most services fetch data from the internet – the display loads them itself, the PC does not need to run. They are added
in the config tool on the left in the tab **Plug-ins** with **Add ▾**:

![Add menu](img/tool_add_menu.png)

## Weather forecast

1. **Add ▾ → Weather forecast …**
2. Search for the place (e.g. “Graz”), choose it from the list, **OK**.
3. Drag the new tile from the plug-in list onto a page, **Transfer to display**.

Tapping the tile opens the forecast with 48 hours and 7 days. There **Change place** changes the place directly on
the display, too. The data comes from Open-Meteo (free for private use, no account).

### Pollen warning

In the same window, under **Pollen warning**, tick the pollen you are allergic to: alder, birch, grass, mugwort,
olive, ragweed. The display then shows easy levels instead of grains per m³:
**none · low · moderate · high · very high**.

- **Tile:** from "moderate" on, the warning is in the line below the name, e.g. "Sunny · Birch high".
- **Window:** section **Pollen** with today and the next 3 days, coloured from green to dark red.
- **Miniserver:** highest level today and tomorrow, level per pollen type and "data available" as Modbus inputs –
  e.g. turn the ventilation down at "high" or keep the windows from opening automatically.

The values come from the European CAMS model (Copernicus) via Open-Meteo and are fetched every hour. They exist only
in Europe and during the pollen season; outside, the window shows "No pollen data". The levels are a guide, not
medical advice.

| Tile | Whole page | Forecast |
|---|---|---|
| <img src="img/blocks/PluginForecast.png" alt="Weather tile" width="180"> | <img src="img/blocks/PluginForecast_full.png" alt="Weather whole page" width="220"> | <img src="img/blocks/PluginForecast_window.png" alt="Weather window" width="200"> |

## Calendar

### Get the link

The display reads calendars through an **iCal link** (ICS format, read only, no sign-in):

- **Google Calendar:** on the PC in the settings of the calendar → copy “Secret address in iCal format”.
- **Outlook / Microsoft 365:** Settings → Calendar → Shared calendars → Publish a calendar → ICS link.
- **iCloud:** share the calendar publicly and copy the link.

The link is a secret – whoever has it sees the dates. The tool therefore shows it as dots only.

### Create the calendar

![Calendar setup](img/tool_calendar.png)

1. **Add ▾ → Calendar …**
2. Enter a name, **Add link**, choose name and colour, paste the link. Up to 6 links.
3. **Check** loads the selected link once from the PC and shows how many dates were found.
4. **OK**, drag the tile onto a page, **Transfer to display**.

### On the display

![Calendar on the 8-inch display](img/display_calendar_8inch.png)

- The tile shows the next dates; the button **i** opens the month.
- Tapping a day opens a small window with all dates of that day; tapping a date shows its details.

![Dates of a day](img/display_calendar_day.png)

- The screensaver shows the next or running date of today (e.g. “📅 14:00 Dentist”). Switch off: on the display
  Settings → **Display** → “Show today's calendar dates in the screensaver”.

### Calendar in the home automation (rules)

A **rule** is on while a date with one of its keywords is running (searched in title, place and category).
Examples:

| Rule | Keywords | Lead time | In the Miniserver |
|---|---|---|---|
| Holiday | holiday, vacation | 0 | Operating mode “absent”, alarm system armed |
| Guests | guests, visit | 120 min | Pre-heat the guest room |
| Home office | home office (only calendar “Work”) | 30 min | Office to comfort temperature |

Each rule gives the Miniserver two inputs over **Modbus**: *on/off* and *minutes until the next date*. The Modbus IOs
are listed on the right of the window. After the transfer to the display, **Modbus in the Miniserver program …**
(menu Miniserver) writes the inputs straight into the program of the Miniserver – then use them in Loxone Config.

## Departures (Wiener Linien, ÖBB)

The next metro trains, trams, buses and trains at your station – in real time, right next to the front door.

1. **Add ▾ → Departures (Wiener Linien, ÖBB) …**
2. Choose the source – **Wiener Linien** or **ÖBB (unofficial)** –, search for the station (e.g. "Stephansplatz" or
   "Wien Hbf"), **Add station**. Up to 3 stations per tile, also mixed.
3. **Load lines** and tick the lines/directions you care about (none ticked = all).
4. Enter the **walking time to the stop**: departures you can no longer reach on foot are hidden on the tile.
   Below, choose the **shown connections** and whether the tile shows the **departure time instead of minutes**.
5. Drag the tile onto a page, **Transfer to display**.

The display asks Wiener Linien every 30 seconds and the ÖBB every minute; in between, the minutes count down by
themselves. Lines appear in their colours
(U1 red, U2 purple, U3 orange …). If a chosen line is disrupted, the tile shows **⚠ Disruption**; tapping shows all
departures with time, barrier-free vehicles (♿) and the disruption text. For ÖBB trains the window also shows the
**platform** (orange if changed) and the **delay** ("+4"); cancelled trains are struck through. Times marked * are from
the timetable, without real time.

**Shown connections:** in the dialog or on the display with the gear of the tile you choose the kinds of transport:
U-Bahn, tram, bus, S-Bahn and train – and whether the tile shows the departure time (e.g. "22:56") instead of the
minutes. Every change applies at once, there is no save button. On the display this needs the settings PIN (if set); the config tool takes the
change over at the next transfer.

Departures are shown on the display only: the plug-in has no Modbus registers and does not appear in the Miniserver
program.

**Data sources:**

- **Wiener Linien:** open data (CC BY 4.0, no account).
- **ÖBB:** departure board of the ÖBB timetable (Scotty). The ÖBB offer **no official interface** for it – the data
  is for personal information only. If the ÖBB change something, the tile shows "not reachable: ÖBB" until an update
  comes; stations of Wiener Linien keep working.

| Tile | Whole page | All departures |
|---|---|---|
| <img src="img/blocks/PluginDepartures.png" alt="Departures tile" width="180"> | <img src="img/blocks/PluginDepartures_full.png" alt="Departures whole page" width="220"> | <img src="img/blocks/PluginDepartures_window.png" alt="Departures window" width="200"> |

## PV forecast

How much power will your PV system deliver today and tomorrow? The display computes it itself from the irradiance
forecast of Open-Meteo – no inverter connection, no account.

1. **Add ▾ → PV forecast …**
2. Search for the place (e.g. “Graz”) and choose it from the list.
3. Under **Roof planes** enter every plane – up to 6, e.g. for an east-west roof:
   - **Power (kWp)** of the modules on this plane,
   - **Tilt** (0° = flat, 90° = facade),
   - **Direction** (south, south-west, west …),
   - **Losses** for cables, inverter and dirt (default 14 %).
4. Optional **Inverter**: the maximum AC power; the sum of the planes is limited to it.
5. **Preview** shows the expected kWh for today, tomorrow and the day after at once. **OK**.
6. Drag the tile onto a page, **Transfer to display**.

The tile shows the expected yield today large, tomorrow below and the course of the power over the day with a mark
for now. Tap to open **Today · Tomorrow · Day after tomorrow** with hourly bars, sum, peak, rest of the day and the
share of every roof plane. The display fetches the forecast every 30 minutes.

**Read the values:** in the window tap a bar or slide your finger over the bars – a bubble shows the hour, the power
and, with several planes, the share of every plane. On the tile itself hold your finger on the curve and drag;
releasing hides the cursor again.

**Change the roof planes on the display:** the gear of the tile opens the roof planes (settings PIN, if set). Use −
and + for power, tilt, direction and losses, tap the name to open the keyboard; **Add plane** (up to 6), the bin
removes a plane, at the bottom the inverter limit. The changes apply when the window closes – then the display
computes the forecast anew. The config tool takes them over at the next transfer; the place is set in the config
tool only.

<img src="img/blocks/PluginPvForecast_settings.png" alt="Roof planes on the display" width="260">

**Miniserver:** yield today, tomorrow, the day after and rest of today (kWh), expected power now, in 1 hour and
peak today (kW) and the age of the data are Modbus inputs (see [Modbus](05-modbus.md)) – e.g. heat the boiler only
if little sun comes tomorrow, or charge the car when the power now is enough.

The forecast is an estimate from weather data: shading, snow on the modules or an inverter that curtails are not
taken into account.

| Tile | Whole page | Forecast |
|---|---|---|
| <img src="img/blocks/PluginPvForecast.png" alt="PV tile" width="180"> | <img src="img/blocks/PluginPvForecast_full.png" alt="PV whole page" width="220"> | <img src="img/blocks/PluginPvForecast_window.png" alt="PV window" width="200"> |

## Guest Wi-Fi (QR code)

Visitors? Tap, scan with the camera of the phone, connected – without typing the password.

1. **Add ▾ → Guest Wi-Fi (QR code) …** (the config tool must be connected to the display)
2. Enter the **Wi-Fi name (SSID)** exactly as on the router, including capital letters and spaces.
3. Choose the **encryption** (WPA/WPA2/WPA3 or open) and enter the **password**.
4. If needed: **Hidden network**, **Show the password as text below the code** (for laptops without a camera) and
   **Protected** – the display then asks for the password of the display user before it shows the code.
5. **OK**, drag the tile onto a page, **Transfer to display**.

![Set up the guest Wi-Fi](img/tool_wifiqr.png)

**Or without typing: use the Wi-Fi of the display.** With this tick the code shows the Wi-Fi the display is connected to
right now. The display reads name and password anew with every tap; after a change on the router there is nothing to enter
here. Visitors then join the same network as the display, usually also the one of the Miniserver. With **Protected** the
display asks for the password first.

This is not possible if the display only has a LAN cable or the Wi-Fi asks for a user login (company Wi-Fi). The tile then
shows the reason. The tool **and** the display need version 0.129.0 or newer.

Tapping the tile shows the code large, always black on white. The window closes by itself after a minute. Up to 4
Wi-Fis are possible.

> **Tip:** use a separate **guest Wi-Fi** of your router. Anyone standing in front of the display can scan the code –
> and pass the password on.

**Where is the entered password?** Only on the display. It is not in the configuration, not in a backup and not in the log.
After replacing the display the tile therefore shows **Password missing** – open the settings of the guest Wi-Fi in
the config tool and enter it once more.

| Tile | Whole page | QR code |
|---|---|---|
| <img src="img/blocks/PluginWifiQr.png" alt="Guest Wi-Fi tile" width="180"> | <img src="img/blocks/PluginWifiQr_full.png" alt="Guest Wi-Fi whole page" width="220"> | <img src="img/blocks/PluginWifiQr_window.png" alt="QR code of the guest Wi-Fi" width="200"> |

## Timer (kitchen timer)

Pasta, eggs, tea: tap, done. When the time is up, the display lets you know – even if it is dark at the moment.

1. **Add ▾ → Timer (kitchen timer) …**
2. Set the **time when tapping**: a tap on the tile starts with this time.
3. Under **Quick choice** add your own times with a name, e.g. “Soft-boiled eggs 5:00” (up to 12).
4. **OK**, drag the tile onto a page, **Transfer to display**.

![Set up a timer](img/tool_timer.png)

For several timers at the same time simply add several (up to 8), each gets its own tile.

**Use:** tapping the tile starts the timer, tapping again pauses it, once more continues it. The button **i** opens the
window:

- set minutes and seconds with − and + and press **Start**,
- while the timer is running: **Pause**, **Stop**, **+1 min**, **+5 min**,
- **quick choice** – a tap starts at once,
- **Sound and volume …** – a sound from the list, also “No sound”. This applies to this timer only and is stored on the
  display.

**When the time is up,** the display switches on, rings and shows the name large, with **+1 minute** and **Stop**. This
also works while the [display is locked](09-display-settings.md#locking-and-cleaning-the-display). After 3 minutes it stops
by itself; the tile then shows how long ago the timer expired. Alarm clock, alarms and the door bell take precedence:
while they ring, the timer is silent.

The screensaver shows the timer that ends next below the clock.

| Time is up | Screensaver |
|---|---|
| <img src="img/display_timer_ring.png" alt="Timer expired" width="260"> | <img src="img/display_timer_saver.png" alt="Timer in the screensaver" width="260"> |

**Miniserver:** as [Modbus inputs](05-modbus.md) there are “Timer running”, “Timer expired” (1 while it rings) and the
remaining time in seconds, as outputs start, stop and pause. So the light in the garden can flash when the pasta is ready,
or a push button starts the timer.

An update or restart of the display app does not interrupt running timers. After a power failure they are gone.

| Tile | Whole page | Window |
|---|---|---|
| <img src="img/blocks/PluginTimer.png" alt="Timer tile" width="180"> | <img src="img/blocks/PluginTimer_full.png" alt="Timer whole page" width="220"> | <img src="img/blocks/PluginTimer_window.png" alt="Timer window" width="200"> |

## Notification

The Miniserver sends a text, and the display shows it large in full screen – for example “The washing machine is
done” or “The mail is here”. If you like, it plays a sound first and reads the text aloud.

> **Only with network intercommunication.** Modbus cannot carry texts. You switch the connection to the Miniserver as
> described under [Network intercommunication](05-modbus.md#network-intercommunication).

1. **Add ▾ → Notification …**
2. Enter a **Name**, e.g. “Laundry”. It is shown at the top of the full screen.
3. Choose the **Display duration**: this is how long the message stays (10 s to 30 min, default 1 min). With “Until
   OK” it stays until someone taps **OK**.
4. Choose the **Sound** and the **Volume**, also “No sound”.
5. For speech output tick **Read the text aloud** and choose a **Voice**. The first time, click **Set up speech
   output**: the display downloads Piper (about 210 MB) and the voice (20–70 MB) from the internet. This takes a few
   minutes. After that the speech output works without internet.
6. **Test** plays the sound and the speech on the display.
7. **OK**, then **Transfer into Miniserver program**.

![Setting up a notification](img/tool_notify.png)

**In the Miniserver** the peer “Notification” gets two outputs:

- **Message** (text): set the text, for example with a status block. An empty text closes the message.
- **Volume** (0–100 %): sets the volume, e.g. quieter at night. At 0 the setting of the config tool applies.

**On the display** the screen switches on, the sound plays, then the speech follows. The message disappears with **OK**,
after the display duration or with an empty text. The Miniserver repeats its outputs every minute. So the same text does
not appear again once it has been acknowledged. Only a different text, or an empty text in between, counts as a new
message. Alarm clock, alarms, door bell and timer take precedence.

<img src="img/display_notify.png" alt="Notification in full screen" width="420">

For several purposes add several notifications (up to 8), each with its own sound.
