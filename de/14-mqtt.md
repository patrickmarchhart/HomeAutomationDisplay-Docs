# MQTT – Zigbee, Tasmota & Co. im Miniserver

[English](../en/14-mqtt.md) · [Übersicht](README.md)

Der Loxone Miniserver kann kein MQTT. Viele Geräte sprechen es aber: **Zigbee2MQTT** (Zigbee-Sensoren und
-Lampen aller Hersteller), **Tasmota**-Steckdosen, **Shelly**, **ESPHome**, Wetterstationen, Wechselrichter …

Das Display ist dafür der **MQTT-Broker** im Heimnetz. Ein **MQTT-Gerät** im Config-Tool macht aus Themen
**Eingänge** des Miniservers und aus seinen **Ausgängen** Nachrichten – über die [Netzwerk-Interkommunikation](05-modbus.md), wie bei den
anderen Plug-ins. Ein eigener Server (z. B. Mosquitto) ist nicht nötig.

> Voraussetzung: Display mit Version 0.120.0 oder neuer (das Update öffnet auch den Port 1883 in der Firewall des
> Displays).

## 1. Broker-Zugang ablesen

Config-Tool → mit dem Display verbinden → Reiter **Geräte** → **Hinzufügen ▾ → MQTT-Gerät (Zigbee2MQTT, Tasmota …)**. Oben
im Fenster steht der **Broker des Displays**:

| Feld | Bedeutung |
|---|---|
| Adresse | IP des Displays und Port **1883** |
| Benutzer | Standard **homedisplay** |
| Passwort | wird beim ersten Mal zufällig erzeugt – **Anzeigen** / **Kopieren**, **Neues Passwort** macht ein neues |
| Geräte ohne Anmeldung zulassen | nur in einem vertrauenswürdigen Netz: dann darf jedes Gerät senden und lesen |
| Broker ein, auch ohne MQTT-Gerät | sonst startet der Broker erst, wenn ein MQTT-Gerät am Display gespeichert ist |

Benutzer und Passwort bleiben **nur am Display** – sie stehen nicht in der Konfiguration, im Export oder im Backup.

## 2. Geräte mit dem Broker verbinden

Tragen Sie Adresse, Benutzer und Passwort im Gerät ein:

| Gerät | Wo |
|---|---|
| Zigbee2MQTT | `configuration.yaml` → `mqtt: server: mqtt://<IP des Displays>:1883`, `user`, `password` |
| Tasmota | Konfiguration → MQTT konfigurieren → Host, Port 1883, Benutzer, Passwort |
| Shelly (Gen2–Gen4) | Einstellungen → MQTT → aktivieren, Server `<IP>:1883`, Benutzer, Passwort |
| ESPHome | `mqtt:` → `broker`, `username`, `password` |

Tipp: Für Shelly-WLAN-Geräte (Steckdosen, Relais, Dimmer, RGBW, auch Gen1) gibt es auch das eigene [Shelly-Plug-in](07-shelly.md) ohne MQTT.

## 3. Broker durchsuchen und Werte wählen

Sobald die Geräte senden, klicken Sie **Broker durchsuchen …**. Das Fenster zeigt alle Themen, die das Display
empfangen hat, mit dem letzten Wert. JSON-Nachrichten klappen in ihre Felder auf – haken Sie an, was der Miniserver
bekommen soll:

![Broker durchsuchen](img/tool_mqtt_topics.png)

Mit **OK** werden die Werte übernommen: Einheit und Nachkommastellen werden vorgeschlagen, Ein/Aus-Werte
(`ON`, `true`, `open` …) werden als digitaler Eingang angelegt. Bei bekannten Geräten kommt der **Schaltbefehl**
gleich mit:

| Gerät | Thema des Werts | Befehl |
|---|---|---|
| Zigbee2MQTT | `zigbee2mqtt/<Name>` → Feld `state` | `zigbee2mqtt/<Name>/set` mit `{"state":"ON"}` / `{"state":"OFF"}` |
| Tasmota | `stat/<Name>/POWER` | `cmnd/<Name>/POWER` mit `ON` / `OFF` |
| Shelly Gen2 | `<id>/status/switch:0` → Feld `output` | `<id>/command/switch:0` mit `on` / `off` |

![MQTT-Gerät mit Werten, Befehl und Miniserver-IOs](img/tool_mqtt.png)

## 4. Werte und Befehle

**Werte** (bis 16 pro Gerät) – jede Zeile wird ein Register:

| Spalte | Bedeutung |
|---|---|
| Thema | MQTT-Thema, ohne `+` und `#` |
| JSON-Feld | Pfad in der Nachricht, z. B. `temperature`, `ENERGY.Power`, `sensors[0].value`; leer = ganze Nachricht |
| Stellen | Nachkommastellen: das Register enthält Wert × 10^Stellen (21,5 °C mit 1 Stelle = 215) |
| Ein/Aus | digitaler Eingang (1/0) statt Zahl |

Solange noch keine Nachricht kam, steht das Register auf **65535**.

**Befehle** (bis 8 pro Gerät) – jede Zeile wird ein digitaler Ausgang (Coil):

| Art | Verhalten |
|---|---|
| normal | Ausgang ein → „Ein“-Nachricht, Ausgang aus → „Aus“-Nachricht |
| Impuls | nur die steigende Flanke sendet „Ein“ (z. B. `TOGGLE`) |

Dazu kommen pro Gerät zwei Register: **MQTT erreichbar** (1 = Nachricht in den letzten 10 Minuten) und
**MQTT Alter** (Sekunden seit der letzten Nachricht).

Rechts im Fenster sehen Sie die [Miniserver-IOs](05-modbus.md#die-ios-der-geräte); mit **Speichern** und dem
Übertragen ins Miniserver-Programm sind sie in Loxone Config.

## Sicherheit

- Nur im **Heimnetz** verwenden; Port 1883 nicht im Router freigeben.
- Ohne Anmeldung nur, wenn Sie allen Geräten im Netz vertrauen.
- MQTT überträgt unverschlüsselt.
- Der Broker hält alles nur im Arbeitsspeicher (höchstens 50 Clients, Nachrichten bis 64 kB, 2000 Themen); nach
  einem Neustart senden die Geräte ihre Werte neu.
