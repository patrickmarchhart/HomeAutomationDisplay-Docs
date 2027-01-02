# 5. Network intercommunication – using the display and devices in the Miniserver

[← Overview](README.md) · [Deutsch](../de/05-modbus.md)

**Time:** 15 minutes · **You need:** a connected display with a **fixed IP address** ([Network](01-network.md)),
Loxone Config and a Miniserver user with administrator rights.

## How it works

Display and Miniserver send each other their values over the Loxone **network intercommunication** (UDP, port 61263).
This way every device connected to the display (Nuki, Shelly, calendar …) becomes **ordinary inputs and outputs** in
the Miniserver. You use them in Loxone Config like any other input, e.g. “bathroom window open?” in the window
monitoring or “plug on” on a push button.

The display is a **peer** of the Miniserver, and so is every device connected to it – each with its own ID:

| Peer | ID | Example |
|---|---|---|
| Display | **display ID** = the last 4 characters of the serial number | `1234` |
| Device or plug-in | display ID + part of the device (in the device settings) | `1234W1` |

So several displays can work with one Miniserver. In Loxone Config the peers are called **“device name - room”**,
e.g. “Plug - Kitchen”.

> Up to version 0.134 Modbus TCP was a second way. From 0.135.0 the display talks to the Miniserver only over the
> network intercommunication. The plug-in **Modbus** for other devices (TCP/RTU) stays.

## What the display itself offers

| Packet ID | Kind | Function |
|---|---|---|
| c0 | output (digital) | **bell** (rising edge) |
| c1 | output (digital) | **night mode** on/off |
| c2 | output (digital) | **display active** (1 active, 0 = black screen, e.g. when nobody is home) |
| r0 | output (analog) | **brightness** 0–100 % (when on the display “Brightness comes from: Miniserver”) |
| r1 | output (analog) | **bell volume** 0–100 % |

## The IOs of the devices

The **device settings** (double-click the device in the tab **Devices** or the plug-in in the tab **Plug-ins**) show
the **Miniserver IOs** on the right. MQTT devices (Zigbee2MQTT, Tasmota …) work the same way – see [MQTT](14-mqtt.md).

![Miniserver IOs of a Shelly plug](img/tool_shelly_plug.png)

| Column | Meaning |
|---|---|
| Use | ticked = this value goes to the Miniserver |
| Name | double-click: own name (appears like this in Loxone Config) |
| Type | **Command** = the Miniserver switches · **Value** = the Miniserver gets a value |
| Packet ID | the packet ID of the IO in the peer |
| Live value | the current value while the tool is connected to the display |

On the left you set **room** and **category**; the inputs then land in the right room in the Miniserver.

All IOs at a glance: right-click a device or plug-in → **Overview of the Miniserver IOs …**

![Overview of the Miniserver IOs](img/tool_modbus_overview.png)

## Transfer into the Miniserver – automatically

The config tool writes the peers with their inputs and outputs **straight into the program of the Miniserver**. You do
not have to create anything by hand.

1. First set up all plug-ins and **Transfer to display**.
2. In **Loxone Config disconnect from the Miniserver** (important – otherwise Loxone Config overwrites the change at
   its next save).
3. In the config tool menu **Miniserver → Display in the Miniserver program (network intercommunication) …**
4. Enter user and password of a Miniserver **administrator** (not stored).
5. The tool loads the program (read only) and shows what it would do, e.g.:
   - “New peers: …” (the first time) and “Add … IOs”
   - “Adjust IOs”: name, type, room and category you changed in the config tool are taken over – also back to “not
     assigned”.
   - IOs you unticked are deleted. IOs already **connected** in the program are **never** deleted – the tool lists
     them, remove them yourself in Loxone Config if needed.
6. Check the **address**: IP (or DNS name) of the display.
7. Tick **Loxone Config is not connected to the Miniserver**.
8. Keep **Restart the Miniserver afterwards** ticked (the new program applies only then).
9. **Transfer to the Miniserver …** – the Miniserver restarts its program (about 1 minute).

Before that the tool makes a **backup** of the old program – on the Miniserver and on the PC. **Restore a backup …**
brings you back at any time.

### Afterwards in Loxone Config

1. Connect to the Miniserver and **load the project from the Miniserver** (do not open the old file on the PC!).
2. Under *Periphery → Network Intercommunication* you find the display and below it one peer per device, e.g.
   “Window - Bathroom” with its inputs.
3. Use the inputs as usual, e.g. “Window” in the window monitoring.
4. Save.

If a device is added later: set it up, transfer and repeat the steps above – only the new parts are added.

## Encryption

The peers can talk **encrypted**, like two Miniservers. Whether a peer is encrypted is set in **Loxone Config** – the
display recognises it by itself. In the config tool you switch the encryption on and enter the password.

1. In **Loxone Config** switch on **Encryption** for every peer that should be encrypted and enter a password. Save
   into the Miniserver.
2. In the config tool under **Settings → Miniserver connection** tick **Encrypted** and enter the same password at
   **Encryption password**.
   It applies to the display and all devices without an own password.
3. **Own password per device** (optional): in the **device settings** of the device at **Encryption password**.
   Empty means: the password of the display. With the tick **Encrypted** in the device settings a single device
   can talk unencrypted (tick off) while the display encrypts.
4. **Transfer to display.** The passwords stay on the display. The tool shows a stored password only hidden as
   ●●●●●●●●; to change it, just type a new one, **Delete** removes it.
5. Open **Display in the Miniserver program …** once. The tool shows which peers are encrypted. Encryption and
   passwords of the peers in Loxone Config stay as they are.

**Switching:** switch encryption of a peer on or off in Loxone Config and save – the display follows by itself.
Without the tick **Encrypted** the display talks to all peers unencrypted; the password stays stored.

Good to know:

- Unencrypted peers keep working next to them – you can encrypt single devices.
- Display and Miniserver keep a shared counter per peer. If a packet gets lost, they agree again within about a
  second; the display then sends its values once more at once.
- A wrong password is reported by the Miniserver in its system status and by the display in its log (“encrypted
  packet not readable”).

## Good to know

- The Miniserver needs an **own ID** below *Network Intercommunication*. If none is set, the config tool enters one
  when transferring.
- Shelly light devices get real **smart actuator outputs** (RGBW, single channel, tunable white). Connect output
  `AQ` of the light controller directly – no memory flag needed here.
- The Miniserver sends changed values at once and repeats them every minute. The display reports every few minutes;
  the online state of each peer shows whether it is reachable.
- The amount of data is small: a packet has less than 100 bytes. A display with about 15 devices (among them a weather
  station) came to about 0.5 packets per second in a measurement, roughly 4 MB a day in both directions. Most of it
  are constantly changing values such as wind and brightness and the repetition of the Miniserver every minute. The
  repetition can be changed per output in Loxone Config.

## If it does not work

| Problem | Solution |
|---|---|
| No values | Does the Miniserver have an own ID? Is the address of the peer right (fixed IP of the display)? |
| Encrypted peer: no values | Same password in Loxone Config and in the config tool (at the display or the device)? Transferred? |
| A value stays 0 | Is “Use” ticked and transferred to the display? Is the device online (live value)? |
| “The program could not be changed” | Usually Loxone Config was still connected or saved – disconnect and try again |
| IOs missing in Loxone Config after the transfer | Load the project **from the Miniserver**, not the file from the PC |
