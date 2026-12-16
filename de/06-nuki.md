# 6. Nuki Smart Lock koppeln

[← Übersicht](README.md) · [English](../en/06-nuki.md)

**Dauer:** 10 Minuten · **Sie brauchen:** ein verbundenes Display in Bluetooth-Reichweite des Schlosses (am besten
wenige Meter, ohne dicke Wände dazwischen), das Nuki-Schloss.

Das Display spricht **direkt über Bluetooth** mit dem Schloss – ohne Nuki Bridge und ohne Internet. Eine vorhandene
Bridge oder die Nuki-App funktionieren weiter. Bis zu **4 Schlösser** pro Display.

## 1. Schloss suchen

1. Im Config-Tool links den Reiter **Plug-ins** öffnen.
2. **Hinzufügen ▾ → Geräte → Nuki Schloss / Opener …**
3. **Suchen** klicken. Das *Display* sucht jetzt mit seinem Bluetooth (ca. 12 Sekunden).

## 2. Kopplungsmodus und Koppeln

1. Am Schloss den **Knopf 5 Sekunden drücken**, bis der Leuchtring dauerhaft leuchtet.
2. Das Schloss in der Liste auswählen, einen **Namen** vergeben (z. B. „Haustür“).
3. Smart Lock Ultra: den **Sicherheits-PIN** eintragen.
4. **Koppeln** – innerhalb von 30 Sekunden.

![Nuki koppeln](img/tool_nuki_pair.png)

*Das sehen Sie jetzt:* „Gekoppelt.“ In der Nuki-App erscheint das Display als App „Home Display …“.

Die Zahl in dBm ist die Signalstärke: −50 ist sehr gut, unter −80 schwach. Bei schwachem Signal fragt das Tool, ob
Sie Schloss und Display näher zusammenbringen können.

## 3. Übertragen und Kachel

1. Die neue Nuki-Kachel aus der Plug-in-Liste auf eine Seite ziehen.
2. **Auf Display übertragen**.

Die Kachel zeigt den Zustand (zugesperrt, aufgesperrt, Motor blockiert …), die Batterie und – falls vorhanden – den
Türsensor. Knöpfe: **Zusperren**, **Aufsperren**, **Tür öffnen**. Der Knopf **i** zeigt Details wie die
Signalstärke.

| Kachel | Ganze Seite | Fenster **i** |
|---|---|---|
| <img src="img/blocks/PluginNuki.png" alt="Nuki-Kachel" width="180"> | <img src="img/blocks/PluginNuki_full.png" alt="Nuki ganze Seite" width="220"> | <img src="img/blocks/PluginNuki_window.png" alt="Nuki Fenster" width="200"> |

## 4. Einstellungen und Schutz

Doppelklick auf das Schloss in der Plug-in-Liste öffnet die **Geräteeinstellungen**:

![Nuki-Einstellungen](img/tool_nuki_settings.png)

- **Geschützt – Passwort des Display-Benutzers**: Vor jedem Befehl am Display wird das Passwort des Loxone-Benutzers des Displays abgefragt – wie
  bei der Alarmanlage. Empfohlen für Haustüren.
- Rechts die **Modbus-IOs**: Zustand, Batterie, Tür offen … als Eingänge für den Miniserver, und Befehle (Zusperren,
  Aufsperren) als Ausgänge. Übertragen in den Miniserver: [Modbus](05-modbus.md).

## Nuki Opener (Gegensprechanlage)

Der Opener wird genauso gekoppelt (Knopf 5 s, in der Suche als „Opener“ angezeigt). Tragen Sie den
**Sicherheits-PIN** des Openers ein – dann erkennt das Display, wenn es klingelt („Geläutet um …“).
Die Kachel hat die Knöpfe **Tür öffnen**, **Ring to Open** und **Dauermodus**.

| Kachel | Ganze Seite | Fenster **i** |
|---|---|---|
| <img src="img/blocks/PluginNukiOpener.png" alt="Opener-Kachel" width="180"> | <img src="img/blocks/PluginNukiOpener_full.png" alt="Opener ganze Seite" width="220"> | <img src="img/blocks/PluginNukiOpener_window.png" alt="Opener Fenster" width="200"> |

## Entfernen

Rechtsklick → **Entfernen …**. Das Display löscht dabei seinen Schlüssel; erst dann verschwindet das Schloss aus der
Konfiguration. In der Nuki-App können Sie den Eintrag „Home Display …“ ebenfalls löschen.

## Probleme

| Problem | Lösung |
|---|---|
| Schloss wird nicht gefunden | Näher ans Display? Bluetooth im Schloss eingeschaltet (Nuki-App → Einstellungen)? |
| Koppeln schlägt fehl | Kopplungsmodus abgelaufen – Knopf erneut 5 s drücken und gleich **Koppeln** klicken |
| Kachel „offline“ | Reichweite: Display näher ans Schloss, oder Signalstärke im Fenster **i** prüfen |
