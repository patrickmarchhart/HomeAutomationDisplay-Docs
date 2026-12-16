# 6. Pairing a Nuki Smart Lock

[← Overview](README.md) · [Deutsch](../de/06-nuki.md)

**Time:** 10 minutes · **You need:** a connected display within Bluetooth range of the lock (best a few metres,
without thick walls in between), the Nuki lock.

The display talks to the lock **directly over Bluetooth** – without a Nuki Bridge and without the internet. An
existing bridge or the Nuki app keep working. Up to **4 locks** per display.

## 1. Search for the lock

1. In the config tool open the tab **Plug-ins** on the left.
2. **Add ▾ → Devices → Nuki lock / opener …**
3. Click **Search**. The *display* now searches with its Bluetooth (about 12 seconds).

## 2. Pairing mode and pairing

1. Press the **button of the lock for 5 seconds** until the light ring stays on.
2. Select the lock in the list and give it a **name** (e.g. “Front door”).
3. Smart Lock Ultra: enter the **security PIN**.
4. **Pair** – within 30 seconds.

![Pair Nuki](img/tool_nuki_pair.png)

*What you see now:* “Paired.” In the Nuki app the display appears as the app “Home Display …”.

The number in dBm is the signal strength: −50 is very good, below −80 weak. With a weak signal the tool asks you to
bring lock and display closer together.

## 3. Transfer and tile

1. Drag the new Nuki tile from the plug-in list onto a page.
2. **Transfer to display**.

The tile shows the state (locked, unlocked, motor blocked …), the battery and – if present – the door sensor.
Buttons: **Lock**, **Unlock**, **Open door**. The button **i** shows details such as the signal strength.

| Tile | Whole page | Window **i** |
|---|---|---|
| <img src="img/blocks/PluginNuki.png" alt="Nuki tile" width="180"> | <img src="img/blocks/PluginNuki_full.png" alt="Nuki whole page" width="220"> | <img src="img/blocks/PluginNuki_window.png" alt="Nuki window" width="200"> |

## 4. Settings and protection

Double-click the lock in the plug-in list to open the **device settings**:

![Nuki settings](img/tool_nuki_settings.png)

- **Protected – password of the display user**: before every command on the display the password of the display's Loxone user is asked for – like
  with the burglar alarm. Recommended for front doors.
- On the right the **Modbus IOs**: state, battery, door open … as inputs for the Miniserver, and commands (lock,
  unlock) as outputs. Transfer into the Miniserver: [Modbus](05-modbus.md).

## Nuki Opener (intercom)

The Opener is paired the same way (button 5 s, shown as “Opener” in the search). Enter the **security PIN** of the
Opener – then the display recognises when someone rings (“Rang at …”). The tile has the buttons **Open door**,
**Ring to Open** and **Continuous mode**.

| Tile | Whole page | Window **i** |
|---|---|---|
| <img src="img/blocks/PluginNukiOpener.png" alt="Opener tile" width="180"> | <img src="img/blocks/PluginNukiOpener_full.png" alt="Opener whole page" width="220"> | <img src="img/blocks/PluginNukiOpener_window.png" alt="Opener window" width="200"> |

## Remove

Right-click → **Remove …**. The display deletes its key first; only then does the lock leave the configuration. You
can also delete the entry “Home Display …” in the Nuki app.

## Problems

| Problem | Solution |
|---|---|
| The lock is not found | Closer to the display? Bluetooth switched on in the lock (Nuki app → settings)? |
| Pairing fails | Pairing mode expired – press the button for 5 s again and click **Pair** right away |
| Tile “offline” | Range: move the display closer to the lock, or check the signal strength in the window **i** |
