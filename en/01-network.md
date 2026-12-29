# 1. Getting the display into the network

[← Overview](README.md) · [Deutsch](../de/01-netzwerk.md)

**Time:** 5 minutes · **You need:** the display with its power supply, a network cable **or** name and password of
your Wi-Fi.

The display must be in the **same network** as your PC and your Miniserver. Only then does the config tool find it
and only then can it talk to the Miniserver. That is why this is the first step.

## 1. Switch the display on

After switching on, the app starts by itself (about one minute). A new display shows:

![Start screen of a new display](img/display_start.png)

*What you see now:* “Not set up yet” and below it the **address of this display** (IP address). If it says “no
network connection”, the display is not in the network yet.

## 2a. With a cable (LAN) – the easiest way

1. Plug the network cable into the display and the router (or a switch).
2. Wait a few seconds. The address appears on the start screen.

Nothing else is needed.

## 2b. With Wi-Fi

1. On the start screen tap **Set up network**. The settings open at the tab **Network**.
2. At the top under **Available networks** tap **Search**. The networks nearby appear with their signal strength.
3. Tap your Wi-Fi and enter the password with the on-screen keyboard.

![Wi-Fi networks on the display](img/display_settings_network2.png)

*What you see now:* your network with “connected”. **‹ Back** returns to the start screen; it now shows the
address.

Hidden networks are added with **Add hidden network …**.

## 3. Note the address – best make it fixed

You need the address (e.g. `192.168.1.24`) if the config tool does not find the display by itself.

**Recommendation:** give the display a **fixed IP address** in the router (FRITZ!Box: Home Network → Network → edit
device → “Always assign this network device the same IPv4 address”). This matters once the Miniserver talks to the
display over network intercommunication or Modbus ([Miniserver](05-modbus.md)).

You can also do this on the display: Settings → **Network** → **IP settings …** → “Static”.

![Network settings](img/display_settings_network.png)

Next: [2. Finding the display in the config tool](02-device-management.md).
