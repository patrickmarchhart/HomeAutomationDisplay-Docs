# 2. Display im Config-Tool finden – Geräteverwaltung

[← Übersicht](README.md) · [English](../en/02-device-management.md)

**Dauer:** 10 Minuten · **Sie brauchen:** einen Windows-PC im selben Netzwerk wie das Display,
`HomeAutomationDisplayConfig.exe` ([herunterladen](../../../releases/download/aktuell/HomeAutomationDisplayConfig.exe); läuft ohne Installation – einfach doppelklicken).
Neue Versionen meldet das Tool später selbst ([Software-Update](10-software-update.md)).

## Zuerst zwei Begriffe

- **Display**: das Gerät an der Wand.
- **Gerät** (im Config-Tool): der Eintrag für *ein* Display auf Ihrem PC – mit Name, Adresse, Seiten und
  Einstellungen. Für jedes Display gibt es genau ein Gerät. Alles wird automatisch auf dem PC gespeichert.

## 1. Config-Tool starten

![Hauptfenster](img/tool_main.png)

Oben links sehen Sie:
- die **Geräteauswahl** (Liste aller Ihrer Displays) mit dem Status-Kreis: ● = verbunden, ○ = nicht verbunden;
- die **Lupe** = *Displays suchen …*;
- daneben das Symbol für die **Geräteverwaltung**.

Ein neues Display findet das Tool oft schon von selbst und bietet es an.

## 2. Display suchen

Klicken Sie auf die **Lupe**. Das Fenster *Displays suchen* listet alle Displays im Netzwerk:

![Displays suchen](img/tool_search.png)

| Spalte | Bedeutung |
|---|---|
| Name | Name des Displays (bei einem neuen Display „Display“) |
| Hostname / Seriennummer | eindeutige Kennung (Seriennummer im MAC-Format) – steht auch am Display unter Einstellungen → Info |
| IP-Adresse | Adresse im Netzwerk |
| Version | installierte Software |
| Miniserver | mit welchem Miniserver es verbunden ist |
| Status | z. B. „in Geräteliste: Wohnzimmer“ = ist schon einem Gerät zugeordnet |

Displays aus der Geräteverwaltung fragt die Suche zusätzlich direkt an ihrer IP-Adresse ab – so erscheinen sie auch, wenn die automatische Suche über WLAN keine Antwort bekommt.

Nicht in der Liste? Unten die IP-Adresse eintragen (steht am Startbildschirm des Displays) und **Prüfen**.

## 3. Identifizieren – welches Display ist welches?

Haben Sie mehrere Displays, klicken Sie ein **Gerät** an. Das gewählte Display zeigt sofort die
**Identifizierung**: einen grün-orange blinkenden Rand mit Name, IP-Adresse und Seriennummer:

![Display wird identifiziert](img/display_identify.png)

- Die Identifizierung bleibt, solange das Gerät ausgewählt ist.
- Ein anderes Gerät wählen: Die Identifizierung wandert zu diesem Display.
- Antippen des Displays beendet die Identifizierung.

## 4. Zuordnen

- **Diesem Gerät zuordnen**: Das gefundene Display gehört zum oben gewählten Gerät (typisch beim ersten Display).
- **Als neues Gerät hinzufügen**: legt für dieses Display einen neuen Eintrag an (für das zweite, dritte … Display).

Danach fragt das Tool, ob es sich **verbinden** soll.

## 5. Verbinden und erstes Passwort

1. Benutzer **`admin`**, Passwort beim ersten Mal **`admin`**.
2. Das Tool verlangt sofort ein **neues Passwort** für das Display. Bitte notieren – ohne dieses Passwort kann
   niemand das Display mehr ändern.
3. Haken bei **Passwort merken (verschlüsselt für diesen Windows-Benutzer)**: Dann fragt das Tool nicht jedes Mal.

*Das sehen Sie jetzt:* Der Status oben zeigt „Verbunden“, der Kreis ist ●.

## 6. Die Geräteverwaltung

Das Symbol neben der Lupe (oder Menü *Display → Geräteverwaltung …*) öffnet die Liste aller Displays:

![Geräteverwaltung](img/tool_device_manager.png)

| Spalte | Bedeutung |
|---|---|
| Name, Adresse | **Doppelklick** ändert sie (eine neue Adresse trennt eine offene Verbindung) |
| Seriennummer | Kennung des Displays im MAC-Format (z. B. 00:00:4E:FF:12:34); die letzten 4 Zeichen sind die Display-ID der [Interkommunikation](05-modbus.md#netzwerk-interkommunikation) |
| Status | ● online / ○ offline; **fett** = gerade verbunden; ein drehender Kreis und der Balken darunter zeigen, dass noch geprüft wird |
| Version | installierte Software; **rot** = älter als die Version im Tool → [Software-Update](10-software-update.md) |
| Zugangsdaten | ob ein Passwort gespeichert ist |
| Letzte Übertragung | wann zuletzt an dieses Display übertragen wurde |

Die Knöpfe rechts:

| Knopf | Was er tut |
|---|---|
| **Neu …** | neues Gerät anlegen – auch ohne Display, z. B. um Seiten schon vorzubereiten |
| **Verbinden** / **Trennen** | Verbindung zum ausgewählten Display |
| **Zugangsdaten ändern …** / **löschen** | gespeichertes Passwort ändern oder vergessen |
| **Sichern …** / **Wiederherstellen …** | siehe [Sichern und Wiederherstellen](11-sichern-wiederherstellen.md) |
| **Alle aktualisieren …** | alle älteren Displays auf einmal aktualisieren |
| **Löschen …** | Gerät aus dem Tool entfernen (das Display selbst bleibt unverändert) |
| **Status aktualisieren** | alle Displays neu abfragen |

Das **ausgewählte** Display zeigt auch hier die Identifizierung.

## Gut zu wissen

- **Neue IP-Adresse?** Vergibt der Router dem Display eine neue Adresse, erkennt das Tool es an seiner Kennung und
  übernimmt die neue Adresse von selbst.
- **Display tauschen?** Siehe [Sichern und Wiederherstellen](11-sichern-wiederherstellen.md).
- **Mehrere PCs?** Jeder PC hat seine eigene Geräteliste. Mit „Nur Seiten und Einstellungen“ sichern und am anderen
  PC wiederherstellen.

Weiter mit [3. Miniserver verbinden und erste Seite](03-erste-seite.md).
