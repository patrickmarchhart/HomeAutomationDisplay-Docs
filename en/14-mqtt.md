# MQTT – Zigbee, Tasmota & co. in the Miniserver

[Deutsch](../de/14-mqtt.md) · [Overview](README.md)

The Loxone Miniserver does not speak MQTT. Many devices do: **Zigbee2MQTT** (Zigbee sensors and lamps of every
brand), **Tasmota** plugs, **Shelly**, **ESPHome**, weather stations, inverters …

The display is the **MQTT broker** of the home network for them. An **MQTT device** in the config tool turns topics
into **inputs** of the Miniserver and its **outputs** into messages – over the [network intercommunication](05-modbus.md), like the other
plug-ins. No extra server (e.g. Mosquitto) is needed.

> Requires display version 0.120.0 or newer (the update also opens port 1883 in the firewall of the display).

## 1. Read the broker login

Config tool → connect to the display → tab **Devices** → **Add ▾ → MQTT device (Zigbee2MQTT, Tasmota …)**. At the top of the
window is the **broker of the display**:

| Field | Meaning |
|---|---|
| Address | IP of the display and port **1883** |
| User | default **homedisplay** |
| Password | made at random the first time – **Show** / **Copy**, **New password** makes a new one |
| Allow devices without login | only in a trusted network: every device may then send and read |
| Broker on, also without an MQTT device | otherwise the broker starts once an MQTT device is saved on the display |

User and password stay **on the display only** – they are not in the configuration, the export or the backup.

## 2. Connect devices to the broker

Enter address, user and password in the device:

| Device | Where |
|---|---|
| Zigbee2MQTT | `configuration.yaml` → `mqtt: server: mqtt://<IP of the display>:1883`, `user`, `password` |
| Tasmota | Configuration → Configure MQTT → host, port 1883, user, password |
| Shelly (Gen2–Gen4) | Settings → MQTT → enable, server `<IP>:1883`, user, password |
| ESPHome | `mqtt:` → `broker`, `username`, `password` |

Tip: for Shelly Wi-Fi devices (plugs, relays, dimmers, RGBW, Gen1 too) there is also the own [Shelly plug-in](07-shelly.md) without MQTT.

## 3. Search the broker and pick values

As soon as the devices send, click **Search the broker …**. The window shows every topic the display has received
with its last value. JSON messages unfold into their fields – tick what the Miniserver should get:

![Search the broker](img/tool_mqtt_topics.png)

**OK** takes the values over: unit and decimals are suggested, on/off values (`ON`, `true`, `open` …) become a
digital input. For well-known devices the **switch command** comes along:

| Device | Topic of the value | Command |
|---|---|---|
| Zigbee2MQTT | `zigbee2mqtt/<name>` → field `state` | `zigbee2mqtt/<name>/set` with `{"state":"ON"}` / `{"state":"OFF"}` |
| Tasmota | `stat/<name>/POWER` | `cmnd/<name>/POWER` with `ON` / `OFF` |
| Shelly Gen2 | `<id>/status/switch:0` → field `output` | `<id>/command/switch:0` with `on` / `off` |

![MQTT device with values, command and Miniserver IOs](img/tool_mqtt.png)

## 4. Values and commands

**Values** (up to 16 per device) – each row becomes a register:

| Column | Meaning |
|---|---|
| Topic | MQTT topic, without `+` and `#` |
| JSON field | path in the message, e.g. `temperature`, `ENERGY.Power`, `sensors[0].value`; empty = whole message |
| Decimals | the register holds value × 10^decimals (21.5 °C with 1 decimal = 215) |
| On/off | digital input (1/0) instead of a number |

Until the first message arrives the register reads **65535**.

**Commands** (up to 8 per device) – each row becomes a digital output (coil):

| Kind | Behaviour |
|---|---|
| normal | output on → "on" message, output off → "off" message |
| Pulse | only the rising edge sends "on" (e.g. `TOGGLE`) |

Each device also has two registers: **MQTT reachable** (1 = a message within the last 10 minutes) and **MQTT age**
(seconds since the last message).

On the right of the window are the [Miniserver IOs](05-modbus.md#the-ios-of-the-devices); after saving and the transfer
into the Miniserver program they are in Loxone Config.

## Security

- Use it only in the **home network**; do not open port 1883 in the router.
- Without login only if you trust every device in the network.
- MQTT is not encrypted.
- The broker keeps everything in memory only (at most 50 clients, messages up to 64 kB, 2000 topics); after a
  restart the devices send their values again.
