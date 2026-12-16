# 13. Supported blocks

[← Overview](README.md) · [Deutsch](../de/13-bausteine.md)

The display shows these Loxone blocks as tiles and operates them. The pictures come from the simulated Miniserver (example names, without Loxone symbols); on the real display you see your names and symbols. The column **Settings / info** shows the window of a block; below it you see how it opens: with the **gear** (settings), the **button i** (info) or by a **tap** on the tile. Every tile can also fill the whole page (template “1 tile” or drag it larger in the editor) – it then shows more controls.

- [Light and switches](#light-and-switches)
- [Shading, windows and gates](#shading-windows-and-gates)
- [Heating, climate and ventilation](#heating-climate-and-ventilation)
- [Energy](#energy)
- [Security and access](#security-and-access)
- [Audio and media](#audio-and-media)
- [Values and displays](#values-and-displays)
- [Time and sequences](#time-and-sequences)
- [Other](#other)
- [Plug-ins and services of the display](#plug-ins-and-services-of-the-display)

## Light and switches

| Block | Tile | Whole page | Settings / info |
|---|---|---|---|
| **Switch**<br>`Switch`<br>On/off with a large symbol and a toggle switch. Tap to switch. | <img src="img/blocks/Switch.png" alt="Switch" width="180"> | <img src="img/blocks/Switch_full.png" alt="Switch" width="220"> | – (tap switches directly) |
| **Push button**<br>`Pushbutton`<br>Round push button: hold = on, release = off (e.g. bell, pulse). | <img src="img/blocks/Pushbutton.png" alt="Push button" width="180"> | <img src="img/blocks/Pushbutton_full.png" alt="Push button" width="220"> | – (tap switches directly) |
| **Dimmer**<br>`Dimmer`<br>Brightness in % with a bar. Tap switches on/off, a long press shows the slider. | <img src="img/blocks/Dimmer.png" alt="Dimmer" width="180"> | <img src="img/blocks/Dimmer_full.png" alt="Dimmer" width="220"> | – (tap switches directly) |
| **Lighting control**<br>`LightControllerV2`<br>Lighting controller with moods as buttons, brightness and on/off. Gear: every lighting circuit, favourites, colours. | <img src="img/blocks/LightControllerV2.png" alt="Lighting control" width="180"> | <img src="img/blocks/LightControllerV2_full.png" alt="Lighting control" width="220"> | <img src="img/blocks/LightControllerV2_window.png" alt="Lighting control" width="200"><br><sub>opens with ⚙ gear</sub> |
| **Central lighting**<br>`CentralLightController`<br>All lighting controllers: “2 of 5 on”, buttons “All on” / “All off”. Button i: each lighting controller. | <img src="img/blocks/CentralLightController.png" alt="Central lighting" width="180"> | <img src="img/blocks/CentralLightController_full.png" alt="Central lighting" width="220"> | <img src="img/blocks/CentralLightController_window.png" alt="Central lighting" width="200"><br><sub>opens with button ⓘ</sub> |
| **Staircase light switch**<br>`StairwayLS`<br>Stairway light with remaining time and bar. Tap retriggers, buttons on/off. | <img src="img/blocks/StairwayLS.png" alt="Staircase light switch" width="180"> | <img src="img/blocks/StairwayLS_full.png" alt="Staircase light switch" width="220"> | <img src="img/blocks/StairwayLS_window.png" alt="Staircase light switch" width="200"><br><sub>opens with button ⓘ</sub> |
| **Multifunction switch**<br>`MultifunctionSW`<br>Multifunction switch like the stairway light: remaining time, permanently on or off. | <img src="img/blocks/MultifunctionSW.png" alt="Multifunction switch" width="180"> | <img src="img/blocks/MultifunctionSW_full.png" alt="Multifunction switch" width="220"> | <img src="img/blocks/MultifunctionSW_window.png" alt="Multifunction switch" width="200"><br><sub>opens with button ⓘ</sub> |
| **Slider**<br>`Slider`<br>Value large with − / + and a slider across the full width (e.g. colour temperature). | <img src="img/blocks/Slider.png" alt="Slider" width="180"> | <img src="img/blocks/Slider_full.png" alt="Slider" width="220"> | – (tap switches directly) |

## Shading, windows and gates

| Block | Tile | Whole page | Settings / info |
|---|---|---|---|
| **Shading**<br>`Jalousie`<br>Window with blinds, roller shutter, curtain or awning, position in %. ▲ / ▼, automatic, shade. Tap ▲ / ▼ to move fully up/down (while moving: stop), hold to move as long as pressed. | <img src="img/blocks/Jalousie.png" alt="Shading" width="180"> | <img src="img/blocks/Jalousie_full.png" alt="Shading" width="220"> | – (tap switches directly) |
| **Central shading**<br>`CentralJalousie`<br>All shading devices at a glance with small windows, ▲ Auto ▼ for all. | <img src="img/blocks/CentralJalousie.png" alt="Central shading" width="180"> | <img src="img/blocks/CentralJalousie_full.png" alt="Central shading" width="220"> | <img src="img/blocks/CentralJalousie_window.png" alt="Central shading" width="200"><br><sub>opens with button ⓘ</sub> |
| **Window**<br>`Window`<br>Window drive with opening width. ▲ / ▼ fully open/closed, hold = move while pressed. | <img src="img/blocks/Window.png" alt="Window" width="180"> | <img src="img/blocks/Window_full.png" alt="Window" width="220"> | <img src="img/blocks/Window_window.png" alt="Window" width="200"><br><sub>opens with button ⓘ</sub> |
| **Central window**<br>`CentralWindow`<br>All windows: “All closed” / “n open”, open/close all. | <img src="img/blocks/CentralWindow.png" alt="Central window" width="180"> | <img src="img/blocks/CentralWindow_full.png" alt="Central window" width="220"> | <img src="img/blocks/CentralWindow_window.png" alt="Central window" width="200"><br><sub>opens with button ⓘ</sub> |
| **Gate**<br>`Gate`<br>Gate with opening in %, ▲ / ▼, ■ stop while moving. | <img src="img/blocks/Gate.png" alt="Gate" width="180"> | <img src="img/blocks/Gate_full.png" alt="Gate" width="220"> | <img src="img/blocks/Gate_window.png" alt="Gate" width="200"><br><sub>opens with button ⓘ</sub> |
| **Central gate**<br>`CentralGate`<br>All gates: state and open/close/stop all. | <img src="img/blocks/CentralGate.png" alt="Central gate" width="180"> | <img src="img/blocks/CentralGate_full.png" alt="Central gate" width="220"> | <img src="img/blocks/CentralGate_window.png" alt="Central gate" width="200"><br><sub>opens with button ⓘ</sub> |
| **Window monitor**<br>`WindowMonitor`<br>Window monitoring: “All closed” or “2 open · 1 tilted”. Button i: list of all windows and doors. | <img src="img/blocks/WindowMonitor.png" alt="Window monitor" width="180"> | <img src="img/blocks/WindowMonitor_full.png" alt="Window monitor" width="220"> | <img src="img/blocks/WindowMonitor_window.png" alt="Window monitor" width="200"><br><sub>opens with button ⓘ</sub> |

## Heating, climate and ventilation

| Block | Tile | Whole page | Settings / info |
|---|---|---|---|
| **Room control**<br>`IRoomControllerV2`<br>Room controller: mode, target temperature on the arc with − / +, actual temperature. Gear: schedule, mode, temperatures. | <img src="img/blocks/IRoomControllerV2.png" alt="Room control" width="180"> | <img src="img/blocks/IRoomControllerV2_full.png" alt="Room control" width="220"> | <img src="img/blocks/IRoomControllerV2_window.png" alt="Room control" width="200"><br><sub>opens with ⚙ gear</sub> |
| **Air conditioner**<br>`AcControl`<br>Air conditioner with the mode in colour (cooling blue, heating orange), target temperature, on/off. | <img src="img/blocks/AcControl.png" alt="Air conditioner" width="180"> | <img src="img/blocks/AcControl_full.png" alt="Air conditioner" width="220"> | <img src="img/blocks/AcControl_window.png" alt="Air conditioner" width="200"><br><sub>opens with ⚙ gear</sub> |
| **Climate controller (US)**<br>`ClimateControllerUS`<br>Climate controller (US): heat/cool/auto/off, fan, rooms with demand. | <img src="img/blocks/ClimateControllerUS.png" alt="Climate controller (US)" width="180"> | <img src="img/blocks/ClimateControllerUS_full.png" alt="Climate controller (US)" width="220"> | <img src="img/blocks/ClimateControllerUS_window.png" alt="Climate controller (US)" width="200"><br><sub>opens with ⚙ gear</sub> |
| **Ventilation**<br>`Ventilation`<br>Ventilation: intensity in %, reason (humidity, CO₂, timer). Button i: values and timer. | <img src="img/blocks/Ventilation.png" alt="Ventilation" width="180"> | <img src="img/blocks/Ventilation_full.png" alt="Ventilation" width="220"> | <img src="img/blocks/Ventilation_window.png" alt="Ventilation" width="200"><br><sub>opens with button ⓘ</sub> |
| **Sauna**<br>`Sauna`<br>Sauna: temperature, humidity, state. Switch on, timer, switch off. | <img src="img/blocks/Sauna.png" alt="Sauna" width="180"> | <img src="img/blocks/Sauna_full.png" alt="Sauna" width="220"> | <img src="img/blocks/Sauna_window.png" alt="Sauna" width="200"><br><sub>opens with ⚙ gear</sub> |
| **Pool**<br>`PoolController`<br>Pool: water temperature, running cycle, remaining time. Button i: target temperature, cover, cycles. | <img src="img/blocks/PoolController.png" alt="Pool" width="180"> | <img src="img/blocks/PoolController_full.png" alt="Pool" width="220"> | <img src="img/blocks/PoolController_window.png" alt="Pool" width="200"><br><sub>opens with button ⓘ</sub> |

## Energy

| Block | Tile | Whole page | Settings / info |
|---|---|---|---|
| **Meter**<br>`Meter`<br>Meter: power large, “Today x kWh”, feed-in green, storage with charge. Button i: day, week, month, year; chart button: history. | <img src="img/blocks/Meter.png" alt="Meter" width="180"> | <img src="img/blocks/Meter_full.png" alt="Meter" width="220"> | <img src="img/blocks/Meter_window.png" alt="Meter" width="200"><br><sub>opens with button ⓘ</sub> |
| **Energy flow monitor**<br>`EFM`<br>Energy flow monitor: grid, PV, storage and loads as circles with their power. | <img src="img/blocks/EFM.png" alt="Energy flow monitor" width="180"> | <img src="img/blocks/EFM_full.png" alt="Energy flow monitor" width="220"> | <img src="img/blocks/EFM_window.png" alt="Energy flow monitor" width="200"><br><sub>opens with ⚙ gear</sub> |
| **Energy monitor**<br>`Fronius`<br>Energy monitor: production, consumption, grid, battery. Button i: values and yields. | <img src="img/blocks/Fronius.png" alt="Energy monitor" width="180"> | <img src="img/blocks/Fronius_full.png" alt="Energy monitor" width="220"> | <img src="img/blocks/Fronius_window.png" alt="Energy monitor" width="200"><br><sub>opens with button ⓘ</sub> |
| **Energy manager**<br>`EnergyManager2`<br>Energy manager: self-consumption in %. Button i: loads with auto/on/off and priority. | <img src="img/blocks/EnergyManager2.png" alt="Energy manager" width="180"> | <img src="img/blocks/EnergyManager2_full.png" alt="Energy manager" width="220"> | <img src="img/blocks/EnergyManager2_window.png" alt="Energy manager" width="200"><br><sub>opens with button ⓘ</sub> |
| **PV forecast**<br>`PvProductionForecast`<br>PV forecast for today and tomorrow in kWh, button i: bar chart. | <img src="img/blocks/PvProductionForecast.png" alt="PV forecast" width="180"> | <img src="img/blocks/PvProductionForecast_full.png" alt="PV forecast" width="220"> | <img src="img/blocks/PvProductionForecast_window.png" alt="PV forecast" width="200"><br><sub>opens with button ⓘ</sub> |
| **Spot price optimizer**<br>`SpotPriceOptimizer`<br>Spot price: current electricity price in colour, optimisation running until …; button i: price history today. | <img src="img/blocks/SpotPriceOptimizer.png" alt="Spot price optimizer" width="180"> | <img src="img/blocks/SpotPriceOptimizer_full.png" alt="Spot price optimizer" width="220"> | <img src="img/blocks/SpotPriceOptimizer_window.png" alt="Spot price optimizer" width="200"><br><sub>opens with button ⓘ</sub> |
| **Wallbox**<br>`Wallbox2`<br>Wallbox: charging status, charge/pause. Button i: charging session, mode, recent sessions. | <img src="img/blocks/Wallbox2.png" alt="Wallbox" width="180"> | <img src="img/blocks/Wallbox2_full.png" alt="Wallbox" width="220"> | <img src="img/blocks/Wallbox2_window.png" alt="Wallbox" width="200"><br><sub>opens with button ⓘ</sub> |
| **Wallbox manager**<br>`WallboxManager`<br>Wallbox manager: allocated power with bar, reason of the limit. | <img src="img/blocks/WallboxManager.png" alt="Wallbox manager" width="180"> | <img src="img/blocks/WallboxManager_full.png" alt="Wallbox manager" width="220"> | <img src="img/blocks/WallboxManager_window.png" alt="Wallbox manager" width="200"><br><sub>opens with button ⓘ</sub> |
| **Load manager**<br>`LoadManager`<br>Load manager: power, “Available x kW” or locked loads (red). | <img src="img/blocks/LoadManager.png" alt="Load manager" width="180"> | <img src="img/blocks/LoadManager_full.png" alt="Load manager" width="220"> | <img src="img/blocks/LoadManager_window.png" alt="Load manager" width="200"><br><sub>opens with button ⓘ</sub> |
| **Operating hours**<br>`Hourcounter`<br>Operating hours: runtime, running (green), maintenance due (red). | <img src="img/blocks/Hourcounter.png" alt="Operating hours" width="180"> | <img src="img/blocks/Hourcounter_full.png" alt="Operating hours" width="220"> | <img src="img/blocks/Hourcounter_window.png" alt="Operating hours" width="200"><br><sub>opens with button ⓘ</sub> |

## Security and access

| Block | Tile | Whole page | Settings / info |
|---|---|---|---|
| **Burglar alarm**<br>`Alarm`<br>Burglar alarm: disarmed / armed / ALARM. Buttons arm, arm delayed, disarm (with password if protected). | <img src="img/blocks/Alarm.png" alt="Burglar alarm" width="180"> | <img src="img/blocks/Alarm_full.png" alt="Burglar alarm" width="220"> | <img src="img/blocks/Alarm_window.png" alt="Burglar alarm" width="200"><br><sub>opens with ⚙ gear</sub> |
| **Central alarm**<br>`CentralAlarm`<br>All burglar alarms: “2 of 3 armed”, arm/disarm together. | <img src="img/blocks/CentralAlarm.png" alt="Central alarm" width="180"> | <img src="img/blocks/CentralAlarm_full.png" alt="Central alarm" width="220"> | <img src="img/blocks/CentralAlarm_window.png" alt="Central alarm" width="200"><br><sub>opens with button ⓘ</sub> |
| **Fire and water alarm**<br>`SmokeAlarm`<br>Fire and water alarm: “All OK” or alarm with detectors; mute, acknowledge. Full screen on alarm. | <img src="img/blocks/SmokeAlarm.png" alt="Fire and water alarm" width="180"> | <img src="img/blocks/SmokeAlarm_full.png" alt="Fire and water alarm" width="220"> | <img src="img/blocks/SmokeAlarm_window.png" alt="Fire and water alarm" width="200"><br><sub>opens with button ⓘ</sub> |
| **Access**<br>`NfcCodeTouch`<br>Access (NFC Code Touch): button e.g. “Open door”, access history. | <img src="img/blocks/NfcCodeTouch.png" alt="Access" width="180"> | <img src="img/blocks/NfcCodeTouch_full.png" alt="Access" width="220"> | <img src="img/blocks/NfcCodeTouch_window.png" alt="Access" width="200"><br><sub>opens with button ⓘ</sub> |
| **Intercom**<br>`Intercom`<br>Door intercom: ringing, door opener. Full screen with live image when someone rings. | <img src="img/blocks/Intercom.png" alt="Intercom" width="180"> | <img src="img/blocks/Intercom_full.png" alt="Intercom" width="220"> | – |
| **Intercom**<br>`IntercomV2`<br>Intercom Gen 2: live video, talk and listen, door opener, history. | <img src="img/blocks/IntercomV2.png" alt="Intercom" width="180"> | <img src="img/blocks/IntercomV2_full.png" alt="Intercom" width="220"> | <img src="img/blocks/IntercomV2_window.png" alt="Intercom" width="200"><br><sub>opens with button ⓘ</sub> |
| **Presence**<br>`PresenceDetector`<br>Presence: present / no presence / locked. Button i: present for 15 min/1 h/4 h, deactivate. | <img src="img/blocks/PresenceDetector.png" alt="Presence" width="180"> | <img src="img/blocks/PresenceDetector_full.png" alt="Presence" width="220"> | <img src="img/blocks/PresenceDetector_window.png" alt="Presence" width="200"><br><sub>opens with button ⓘ</sub> |
| **Central presence**<br>`CentralPresence`<br>All presence detectors: “n active”, tapping opens each one. | <img src="img/blocks/CentralPresence.png" alt="Central presence" width="180"> | <img src="img/blocks/CentralPresence_full.png" alt="Central presence" width="220"> | <img src="img/blocks/CentralPresence_window.png" alt="Central presence" width="200"><br><sub>opens with button ⓘ</sub> |
| **Emergency alarm**<br>`AalEmergency`<br>Emergency call: ready / alarm. Call for help, acknowledge, deactivate. | <img src="img/blocks/AalEmergency.png" alt="Emergency alarm" width="180"> | <img src="img/blocks/AalEmergency_full.png" alt="Emergency alarm" width="220"> | <img src="img/blocks/AalEmergency_window.png" alt="Emergency alarm" width="200"><br><sub>opens with button ⓘ</sub> |
| **Smart alarm**<br>`AalSmartAlarm`<br>Smart alarm: like the emergency call, with pre-alarm and test alarm. | <img src="img/blocks/AalSmartAlarm.png" alt="Smart alarm" width="180"> | <img src="img/blocks/AalSmartAlarm_full.png" alt="Smart alarm" width="220"> | <img src="img/blocks/AalSmartAlarm_window.png" alt="Smart alarm" width="200"><br><sub>opens with button ⓘ</sub> |

## Audio and media

| Block | Tile | Whole page | Settings / info |
|---|---|---|---|
| **Audio player**<br>`AudioZoneV2`<br>Audio player: cover, title, ⏮ ⏯ ⏭, volume. Button “★ Favorites”: stations and lists. | <img src="img/blocks/AudioZoneV2.png" alt="Audio player" width="180"> | <img src="img/blocks/AudioZoneV2_full.png" alt="Audio player" width="220"> | – |
| **Central audio**<br>`CentralAudioZone`<br>All audio players: “1 of 4 playing”, play/pause all. | <img src="img/blocks/CentralAudioZone.png" alt="Central audio" width="180"> | <img src="img/blocks/CentralAudioZone_full.png" alt="Central audio" width="220"> | <img src="img/blocks/CentralAudioZone_window.png" alt="Central audio" width="200"><br><sub>opens with button ⓘ</sub> |
| **Media controller**<br>`Remote`<br>Media controller: active mode, volume. Button i: modes, key pad. | <img src="img/blocks/Remote.png" alt="Media controller" width="180"> | <img src="img/blocks/Remote_full.png" alt="Media controller" width="220"> | <img src="img/blocks/Remote_window.png" alt="Media controller" width="200"><br><sub>opens with button ⓘ</sub> |

## Values and displays

| Block | Tile | Whole page | Settings / info |
|---|---|---|---|
| **Analogue value**<br>`InfoOnlyAnalog`<br>Value with the unit from Loxone (e.g. 21.4 °C). With statistics: chart button. | <img src="img/blocks/InfoOnlyAnalog.png" alt="Analogue value" width="180"> | <img src="img/blocks/InfoOnlyAnalog_full.png" alt="Analogue value" width="220"> | <img src="img/blocks/InfoOnlyAnalog_window.png" alt="Analogue value" width="200"><br><sub>opens with ⚙ gear</sub> |
| **Digital value**<br>`InfoOnlyDigital`<br>State with text and colour from Loxone (e.g. window open/closed). | <img src="img/blocks/InfoOnlyDigital.png" alt="Digital value" width="180"> | <img src="img/blocks/InfoOnlyDigital_full.png" alt="Digital value" width="220"> | <img src="img/blocks/InfoOnlyDigital_window.png" alt="Digital value" width="200"><br><sub>opens with ⚙ gear</sub> |
| **Status display**<br>`TextState`<br>Text of the block large (e.g. “Washing machine done”), display only. | <img src="img/blocks/TextState.png" alt="Status display" width="180"> | <img src="img/blocks/TextState_full.png" alt="Status display" width="220"> | – (tap switches directly) |
| **Text input**<br>`TextInput`<br>Tap the text, change it with the on-screen keyboard, “Send”. | <img src="img/blocks/TextInput.png" alt="Text input" width="180"> | <img src="img/blocks/TextInput_full.png" alt="Text input" width="220"> | <img src="img/blocks/TextInput_window.png" alt="Text input" width="200"><br><sub>opens with ⚙ gear</sub> |
| **Value selector**<br>`ValueSelector`<br>Value large with − / + (e.g. fan level, scene). | <img src="img/blocks/ValueSelector.png" alt="Value selector" width="180"> | <img src="img/blocks/ValueSelector_full.png" alt="Value selector" width="220"> | – (tap switches directly) |
| **Radio buttons**<br>`Radio`<br>Radio buttons / step selection: active step, buttons right on the tile. | <img src="img/blocks/Radio.png" alt="Radio buttons" width="180"> | <img src="img/blocks/Radio_full.png" alt="Radio buttons" width="220"> | – (tap switches directly) |

## Time and sequences

| Block | Tile | Whole page | Settings / info |
|---|---|---|---|
| **Timer**<br>`Daytimer`<br>Schedule: “active” / “inactive”. Gear: view and change the switching times per day. | <img src="img/blocks/Daytimer.png" alt="Timer" width="180"> | <img src="img/blocks/Daytimer_full.png" alt="Timer" width="220"> | <img src="img/blocks/Daytimer_window.png" alt="Timer" width="200"><br><sub>opens with ⚙ gear</sub> |
| **Alarm clock**<br>`AlarmClock`<br>Alarm clock: next alarm time or a large clock. Gear: alarm times, sound, snooze. | <img src="img/blocks/AlarmClock.png" alt="Alarm clock" width="180"> | <img src="img/blocks/AlarmClock_full.png" alt="Alarm clock" width="220"> | <img src="img/blocks/AlarmClock_window.png" alt="Alarm clock" width="200"><br><sub>opens with ⚙ gear</sub> |
| **Pulse at time**<br>`PulseAt`<br>Pulse at time: “Daily 22:00”, “Trigger now”, change the time. | <img src="img/blocks/PulseAt.png" alt="Pulse at time" width="180"> | <img src="img/blocks/PulseAt_full.png" alt="Pulse at time" width="220"> | <img src="img/blocks/PulseAt_window.png" alt="Pulse at time" width="200"><br><sub>opens with button ⓘ</sub> |
| **Irrigation**<br>`Irrigation`<br>Irrigation: start/stop zones, duration per zone. | <img src="img/blocks/Irrigation.png" alt="Irrigation" width="180"> | <img src="img/blocks/Irrigation_full.png" alt="Irrigation" width="220"> | <img src="img/blocks/Irrigation_window.png" alt="Irrigation" width="200"><br><sub>opens with button ⓘ</sub> |

## Other

| Block | Tile | Whole page | Settings / info |
|---|---|---|---|
| **Touch display**<br>`TouchDisplayController`<br>Touch Pure: display on/off, night mode, brightness, volume. | <img src="img/blocks/TouchDisplayController.png" alt="Touch display" width="180"> | <img src="img/blocks/TouchDisplayController_full.png" alt="Touch display" width="220"> | <img src="img/blocks/TouchDisplayController_window.png" alt="Touch display" width="200"><br><sub>opens with button ⓘ</sub> |
| **Wall display**<br>`WallDisplayController`<br>Wall display: do not disturb, night mode, brightness, volumes. | <img src="img/blocks/WallDisplayController.png" alt="Wall display" width="180"> | <img src="img/blocks/WallDisplayController_full.png" alt="Wall display" width="220"> | <img src="img/blocks/WallDisplayController_window.png" alt="Wall display" width="200"><br><sub>opens with button ⓘ</sub> |

## Plug-ins and services of the display

| Block | Tile | Whole page | Settings / info |
|---|---|---|---|
| **Nuki lock**<br>Nuki smart lock over Bluetooth (see [Nuki](06-nuki.md)): state, door sensor, battery; buttons Lock, Unlock, Open door. Button i shows connection and signal strength. | <img src="img/blocks/PluginNuki.png" alt="Nuki lock" width="180"> | <img src="img/blocks/PluginNuki_full.png" alt="Nuki lock" width="220"> | <img src="img/blocks/PluginNuki_window.png" alt="Nuki lock" width="200"><br><sub>opens with button ⓘ</sub> |
| **Nuki Opener**<br>Nuki Opener at the intercom (see [Nuki](06-nuki.md#nuki-opener-intercom)): state and when it last rang; buttons Open door, Ring to Open, Continuous mode. Button i shows rings, connection and signal strength. | <img src="img/blocks/PluginNukiOpener.png" alt="Nuki Opener" width="180"> | <img src="img/blocks/PluginNukiOpener_full.png" alt="Nuki Opener" width="220"> | <img src="img/blocks/PluginNukiOpener_window.png" alt="Nuki Opener" width="200"><br><sub>opens with button ⓘ</sub> |
| **Weather forecast**<br>Weather for a place (Open-Meteo, see [Weather and calendar](08-weather-calendar.md)): now, next hours, next days. Tap to open the forecast for 48 hours and 7 days. | <img src="img/blocks/PluginForecast.png" alt="Weather forecast" width="180"> | <img src="img/blocks/PluginForecast_full.png" alt="Weather forecast" width="220"> | <img src="img/blocks/PluginForecast_window.png" alt="Weather forecast" width="200"><br><sub>opens with a tap</sub> |
| **Calendar**<br>Dates from an iCal calendar (Google, Outlook, Nextcloud …, see [Weather and calendar](08-weather-calendar.md#calendar)): the next dates, today's highlighted. Tap a date for details, button i opens the month with a day view. | <img src="img/blocks/PluginCalendar.png" alt="Calendar" width="180"> | <img src="img/blocks/PluginCalendar_full.png" alt="Calendar" width="220"> | <img src="img/blocks/PluginCalendar_window.png" alt="Calendar" width="200"><br><sub>opens with button ⓘ</sub> |
| **Bambu Lab 3D printer**<br>Bambu Lab 3D printer in the local network: progress, remaining time and end, layer, nozzle and bed, filaments in the AMS. Button i shows details and the buttons Pause, Stop, Light and Live image. To control it the printer needs “LAN only” and developer mode; without them the tile only shows. | <img src="img/blocks/PluginBambu.png" alt="Bambu Lab 3D printer" width="180"> | <img src="img/blocks/PluginBambu_full.png" alt="Bambu Lab 3D printer" width="220"> | <img src="img/blocks/PluginBambu_window.png" alt="Bambu Lab 3D printer" width="200"><br><sub>opens with button ⓘ</sub> |
