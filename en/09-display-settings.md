# 9. Settings on the display

[← Overview](README.md) · [Deutsch](../de/09-einstellungen-display.md)

*Time: as needed · You need: just the display*

The settings open with the **gear** at the top right of the status bar, or hold the status bar for 3 seconds. If a
**settings PIN** is set, the display asks for it first (see below). Changes are saved immediately; **‹ Back** returns
to the tiles.

| Tab | Content |
|---|---|
| [**Wi-Fi**](#wi-fi) | Search, connect, forget networks, hidden network |
| [**Network**](#network) | State of Wi-Fi and LAN, IP address automatic or static |
| [**Device**](#device) | Language, colours, brightness, screensaver, night mode, bell, microphone |
| [**Time**](#time) | Time zone, summer time, time automatic or by hand |
| [**Access**](#access) | Connection to the Miniserver, password of the display |
| [**Info**](#info) | Version, serial number, system values, reboot, factory reset |

## Wi-Fi

![Wi-Fi](img/display_settings_wifi.png)

- **Search** lists the networks nearby (lock = secured, “saved” = connected before).
- Tap a network → password with the on-screen keyboard → **Connect**. For saved networks the password may stay empty.
- **Forget** deletes a saved network.
- **Add hidden network …** for networks that do not broadcast their name: type the network name (SSID) and password.

More, also about the LAN cable: [Network setup](01-network.md).

## Network

![Network](img/display_settings_network.png)

For **Wi-Fi** and **LAN** you see the connection, IP address, gateway (router), DNS and MAC address.
**IP settings …** opens the address settings:

- **Automatic (DHCP)** – the router assigns the address (default).
- **Static** – fixed address: IP address with prefix (e.g. `192.168.1.50/24`), gateway and DNS servers, **Save**.

> Caution: with wrong values the display can no longer be reached over the network. You can always change it back
> here on the display (**Automatic (DHCP)** again). A fixed address in the router is usually simpler.

## Device

![Device, upper part](img/display_settings_device.png)

This tab is long – swipe up to see the further sections.

**Display**
- **Language** – German or English; “automatic” takes the language of the Miniserver.
- **Colour scheme** – Dark, Light or Pastel.
- **Tile colours** – coloured tiles (by category) or grey.
- **Controls** – opacity of buttons and sliders on the tiles (symbols stay visible).
- **Orientation** – turn the picture when the display is mounted differently.
- **Password input (protected blocks)** – keypad or full keyboard when a block asks for a password.

**Brightness and screen**
- **Brightness** and **Screensaver brightness** with the sliders.
- **Brightness comes from** – the display (slider) or the Miniserver over **Modbus TCP**.
- **Screensaver (large clock) after** – time without touch until the large clock (or “never”).
- **Show date in the screensaver**, **Show today's calendar dates in the screensaver** – on/off.
- **Display off after** – after this time the screen goes fully dark; a touch wakes it.

![Device, lower part](img/display_settings_device2.png)

**Night mode**
In night mode everything is drawn dark and in a warm colour – pleasant in the bedroom. You can set **Colour**,
**Colour brightness** and **Brightness in night mode**; **Preview (10 s)** shows it briefly. It is switched on and
off by the Miniserver (Modbus, coil 1 – see [Modbus](05-modbus.md)), e.g. by a timer in the evening.

**Bell**
- **Sound** – choose the bell sound; upload own sounds (MP3/WAV) in the config tool under
  *Display → Maintenance → Alarm sounds (own MP3/WAV) …*.
- **Volume** with the slider, or **Volume comes from** Modbus TCP.
- **▶ Test** plays the sound.
- The Miniserver rings it over Modbus (coil 0).

**Microphone** (displays with a microphone, for the intercom)
- **Test microphone (5 s)** records briefly and shows the level, **Play recording** plays it back.

## Time

![Time](img/display_settings_time.png)

- **Time zone** – **change** opens the world map: swipe until your zone is marked, then pick a city
  (**More places in this time zone …**).
- **Use summer/winter time** – on/off; below it you see when the next change is.
- **Automatic time (internet)** – time from the internet; **Synchronize now** fetches it at once.
- Without internet: **Set date and time** by hand. With a Miniserver connected, the display takes over its time
  (“Time taken over from the Miniserver”).

## Access

![Access](img/display_settings_access.png)

**Miniserver**
- **Local network** (address in the home network) or **Remote Connect** (through the Loxone Cloud, enter the serial
  number of the Miniserver). The display keeps **both** logins: a tap on the other button fills in the stored data,
  **Test and save** switches without typing the password again.
- **IP address or name**, **User**, **Password** (empty = unchanged), **HTTPS** if needed.
- **Test and save** checks the connection; at the top it shows “Connection: connected”.

You usually set this up in the config tool ([The first page](03-first-page.md)); here on the display it also works
without a PC.

**Display password**
Changes the password of a user of the display (it also applies to SSH login): choose the user, current password, new
password (at least 6 characters) twice → **Change password**. The config tool asks for this password when connecting,
and protected blocks (e.g. a protected Nuki lock) ask for it too.

## Info

Everything about the device (no picture, because it shows real network data):
- **Version**, **Serial number**, **Device name**, hostname, IP and MAC address.
- Miniserver connection, **Modbus TCP** with port and access (“Miniserver only” or “everyone in the network”).
- CPU, RAM, storage (flash) with wear, CPU history, **Last hang**.

Buttons – each must be **tapped twice** for safety:
- **App restart** – restarts only the display application (fast).
- **Reboot** – restarts the whole device.
- **Power off** – shuts the display down; switch it on by unplugging and plugging in the power.
- **Factory reset** – back to delivery state: configuration, Miniserver login, Wi-Fi connections and settings are
  deleted, the password becomes “admin” again.
- **Open Linux desktop** (only if available) – for experts; back with the icon on the desktop.

## Settings PIN

So that nobody (e.g. children) changes the settings: in the config tool tab **Settings** → *Device* set a
**settings PIN** and transfer it. The display then asks for it before the settings. The PIN cannot be changed on
the display itself.

## Start page

If you like, the display returns to a **start page** by itself after a time without use – handy when the display
hangs in the hall and should always show the most important page.

![Start page](img/display_home_page.png)

- Press the **tab** of the page you want a little longer (almost 1 second). If a settings PIN is set, the display
  asks for it first.
- Switch on **… as start page**. If the tab is scrolled down at that moment, the display also remembers this
  position (“from this position”) and scrolls back there when it returns.
- **Return after** – time without touch from 10 seconds to 60 minutes (default 30 seconds).
- The start page shows a small house on its tab. To switch off: press the same tab for a moment again and switch
  the switch off.

When it returns, the display closes open windows of tiles. Alarm, alarm clock and door intercom stay untouched; while
the settings are open the display does not jump. After a restart it shows the start page at once. In the config
tool the same is found under **Settings** → *Display*: “Return to the start page”, start page and time.

## Alarm clock

A Loxone alarm clock block as a tile shows the next wake-up time (or a large clock). The gear opens the wake-up times
and the **alarm sound** (own MP3/WAV through the config tool: *Display → Maintenance → Alarm sounds (own MP3/WAV) …*).
If the Miniserver does not wake you, the display can ring by itself. The next wake-up time is also shown in the
screensaver.

Most of these settings can also be made in the config tool in the tab **Settings**; they are sent with
**Transfer to display**.
