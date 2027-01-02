# 9. Settings on the display

[← Overview](README.md) · [Deutsch](../de/09-einstellungen-display.md)

*Time: as needed · You need: just the display*

The settings open with the **gear** at the top right of the status bar, or hold the status bar for 3 seconds. If a
**settings PIN** is set, the display asks for it first (see below). Changes are saved immediately; **‹ Back** returns
to the tiles.

| Tab | Content |
|---|---|
| [**Network**](#network) | Search, connect, forget Wi-Fi networks, hidden network; state of Wi-Fi and LAN, IP address automatic or static |
| [**Display**](#display) | Brightness, screensaver, appearance, password input, night mode, language |
| [**Sound**](#sound) | Bell (sound, volume), microphone test |
| [**Time**](#time) | Time zone, summer time, time automatic or by hand |
| [**Access**](#access) | Connection to the Miniserver, password of the display |
| [**Info**](#info) | Version, serial number, system values, reboot, factory reset |

## Network

![Network: Wi-Fi networks](img/display_settings_network.png)

**Available networks** (at the top):
- **Search** lists the networks nearby with their signal strength (“secured” = with password, “connected” = current
  network).
- Tap a network → password with the on-screen keyboard → **Connect**. For saved networks the password may stay empty.
- **Forget** (in the same window) deletes a saved network.
- **Add hidden network …** for networks that do not broadcast their name: type the network name (SSID) and password.

![Network: state](img/display_settings_network2.png)

**State** (swipe up): for **Wi-Fi** and **LAN** you see the connection, IP address, gateway (router), DNS and MAC
address. **IP settings …** opens the address settings:

- **Automatic (DHCP)** – the router assigns the address (default).
- **Static** – fixed address: IP address with prefix (e.g. `192.168.1.50/24`), gateway and DNS servers, **Save**.

> Caution: with wrong values the display can no longer be reached over the network. You can always change it back
> here on the display (**Automatic (DHCP)** again). A fixed address in the router is usually simpler.

More, also about the LAN cable: [Network setup](01-network.md).

## Display

![Display, upper part](img/display_settings_display.png)

This tab is long – swipe up to see the further sections.

**Brightness**
- **Brightness comes from** – **Settings**: you set it here with the slider. **Miniserver**: the Miniserver sets it
  (e.g. depending on daylight); the slider is locked then.
- **Brightness** – how bright the display is in operation.

**Screensaver**
After a time without touch the display shows a large clock, dimmed; a touch brings back the tiles.
- **Screensaver brightness** – how bright the clock is.
- **Screensaver (large clock) after** – time without touch, “never” switches it off.
- **Show date in the screensaver**, **Show today's calendar dates in the screensaver** – on/off (dates from the
  [calendar](08-weather-calendar.md)).
- **Display off after** – then the screen turns completely dark; a touch wakes it.

**Appearance**
- **Colour scheme** – **Dark** or **Light**.
- **Tile colours** – **Pastel** (tiles coloured by category) or **Off (grey)**.
- **Controls** – opacity of the buttons and sliders on the tiles; 100 % is the default, symbols always stay visible.
- **Orientation** – turn the picture by 0°, 90°, 180° or 270° when the display is mounted differently; the display
  restarts afterwards.

**Password input (protected blocks)**
When a block asks for a password (e.g. a protected gate), the **Keyboard** or the **Keypad** appears. On the keypad
“ABC” switches to the keyboard if the password contains letters.

![Display, lower part](img/display_settings_display2.png)

**Night mode**
In night mode everything is drawn dark and in a warm colour – pleasant in the bedroom.
- **Colour** – tint of the night mode.
- **Colour brightness** – how strong the colour is (left = darker).
- **Brightness in night mode** – brightness of the screen at night.
- **Preview (10 s)** – shows the night mode briefly.

The Miniserver switches it on and off: output **Night mode**, e.g. with a timer (see [Miniserver](05-modbus.md)).

**Language**
Shown here for information only. It is set in the config tool under **View → Language** – it applies to the config
tool and all displays; “automatic” takes the language of the Miniserver.

## Sound

![Sound](img/display_settings_sound.png)

**Bell**
The Miniserver rings it: output **Bell**, a short pulse (see [Miniserver](05-modbus.md)).
- **Volume comes from** – **Settings** (slider) or **Miniserver** (the Miniserver sets it).
- **Sound** – the button shows the chosen bell sound; a tap opens the list. Tapping a sound chooses and plays it,
  the list closes again. **▶ Test** plays the sound once more.
- Upload own sounds (MP3/WAV) in the config tool under *Display → Maintenance → Alarm sounds (own MP3/WAV) …*.

**Microphone** (displays with a microphone, for talking with the Loxone Intercom)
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

One page with two cards; the input fields only appear when you want to change something.

**Miniserver**
- The card shows the state (“connected”), the address – **Local network** with IP or name, or **Remote Connect**
  with the serial number – and the user.

![Access – change the Miniserver](img/display_settings_access2.png)

- **Change …** opens the form: **Local network** (address in the home network) or **Remote Connect** (through the
  Loxone Cloud), **IP address or name** or serial number, **HTTPS** if needed, **User**, **Password**
  (empty = unchanged).
- **Test and save** checks the connection and saves only if it works; then the form closes and the card shows the
  new data. **Cancel** discards the input.
- The display keeps **both** logins: a tap on the other button fills in the stored data.
- If no Miniserver is set up yet, the form is open right away.

You usually set this up in the config tool ([The first page](03-first-page.md)); here on the display it also works
without a PC. With another Miniserver, set up the pages again in the config tool.

**Display password**
The config tool connects to the display with this password, and protected blocks (e.g. a protected Nuki lock) ask
for it. **Change password …** opens the form: current password, new password (at least 8 characters) twice →
**Change password**.

Without a settings PIN anyone at the display can change these data – you set the PIN in the config tool.

## Info

Everything about the device (no picture, because it shows real network data):
- **Version**, **Serial number**, **Device name**, hostname, IP and MAC address.
- Miniserver connection, **network intercommunication** with port and access (“Miniserver only” or “everyone in the network”).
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

## Locking and cleaning the display

So that nothing switches while you wipe the screen, the display can be locked against touches.

| Wipe from the top down | Locked |
|---|---|
| ![Lock](img/display_lock.png) | ![Cleaning mode](img/display_lock_clean.png) |

1. Put your finger on the **status bar** at the very top and wipe down, about a third of the screen.
2. Choose:
   - **Cleaning mode (2 minutes)** – ends by itself, the remaining time is shown at the top.
   - **Lock until unlocked** – stays until you end it.

**Unlock:** wipe with *one* finger from the very top almost to the bottom and confirm with **Unlock**. This way a cloth
does not end the lock by accident.

Alarm clock, timer, door intercom and fire, water and intrusion alarms appear on a locked display too and can be used.
After a restart the display is not locked. The lock protects against accidental touches, not against people – for that there are
the [settings PIN](#settings-pin) and the visualization password of the blocks.

## Alarm clock

A Loxone alarm clock block as a tile shows the next wake-up time (or a large clock). The gear opens the wake-up times
and the **alarm sound** (own MP3/WAV through the config tool: *Display → Maintenance → Alarm sounds (own MP3/WAV) …*).
If the Miniserver does not wake you, the display can ring by itself. The next wake-up time is also shown in the
screensaver.

Most of these settings can also be made in the config tool in the tab **Settings**; they are sent with
**Transfer to display**.
