# 8. Wetter, Kalender und weitere Dienste

[← Übersicht](README.md) · [English](../en/08-weather-calendar.md)

Die meisten Dienste holen Daten aus dem Internet – das Display lädt sie selbst, der PC muss nicht laufen. Hinzugefügt werden sie
im Config-Tool links im Reiter **Plug-ins** über **Hinzufügen ▾**:

![Menü Hinzufügen](img/tool_add_menu.png)

## Wettervorhersage

1. **Hinzufügen ▾ → Wettervorhersage …**
2. Ort suchen (z. B. „Graz“) und aus der Liste wählen, **OK**.
3. Die neue Kachel aus der Plug-in-Liste auf eine Seite ziehen, **Auf Display übertragen**.

Kachel antippen öffnet die Vorhersage mit 48 Stunden und 7 Tagen. Dort ändert **Ort ändern** den Ort auch direkt am
Display. Die Daten kommen von Open-Meteo (frei für private Nutzung, ohne Konto).

### Pollenwarnung

Im selben Fenster unter **Pollenwarnung** die Pollen anhaken, auf die Sie allergisch sind: Erle, Birke, Gräser,
Beifuß, Olive, Ragweed (Ambrosia). Das Display zeigt dann statt Pollenkörnern pro m³ verständliche Stufen:
**keine · gering · mäßig · stark · sehr stark**.

- **Kachel:** ab „mäßig“ steht die Warnung in der Zeile unter dem Namen, z. B. „Sonnig · Birke stark“.
- **Fenster:** Abschnitt **Pollen** mit heute und den nächsten 3 Tagen, farbig von Grün bis Dunkelrot.
- **Miniserver:** höchste Stufe heute und morgen, Stufe je Pollenart und „Daten vorhanden“ als Modbus-Eingänge –
  z. B. bei „stark“ die Lüftung drosseln oder die Fenster nicht automatisch öffnen.

Die Werte kommen aus dem europäischen CAMS-Modell (Copernicus) über Open-Meteo und werden stündlich geholt. Es gibt
sie nur in Europa und während der Pollensaison; außerhalb zeigt das Fenster „Keine Pollendaten“. Die Stufen sind
eine Orientierung, keine ärztliche Auskunft.

| Kachel | Ganze Seite | Vorhersage |
|---|---|---|
| <img src="img/blocks/PluginForecast.png" alt="Wetter-Kachel" width="180"> | <img src="img/blocks/PluginForecast_full.png" alt="Wetter ganze Seite" width="220"> | <img src="img/blocks/PluginForecast_window.png" alt="Wetter Fenster" width="200"> |

## Kalender

### Link holen

Das Display liest Kalender über einen **iCal-Link** (ICS-Format, nur lesen, keine Anmeldung):

- **Google Kalender:** am PC in den Einstellungen des Kalenders → „Privatadresse im iCal-Format“ kopieren.
- **Outlook / Microsoft 365:** Einstellungen → Kalender → Freigegebene Kalender → Kalender veröffentlichen → ICS-Link.
- **iCloud:** Kalender öffentlich freigeben und den Link kopieren.

Der Link ist geheim – wer ihn hat, sieht die Termine. Das Tool zeigt ihn deshalb nur als Punkte.

### Kalender anlegen

![Kalender einrichten](img/tool_calendar.png)

1. **Hinzufügen ▾ → Kalender …**
2. Namen eingeben, **Link hinzufügen**, Name und Farbe wählen, den Link einfügen. Bis zu 6 Links.
3. **Prüfen** lädt den markierten Link einmal vom PC und zeigt, wie viele Termine gefunden wurden.
4. **OK**, die Kachel auf eine Seite ziehen, **Auf Display übertragen**.

### Am Display

![Kalender am 8-Zoll-Display](img/display_calendar_8inch.png)

- Die Kachel zeigt die nächsten Termine; der Knopf **i** öffnet den Monat.
- Einen Tag antippen öffnet ein kleines Fenster mit allen Terminen dieses Tages; einen Termin antippen zeigt die
  Details.

![Termine eines Tages](img/display_calendar_day.png)

- Im Bildschirmschoner steht der nächste oder laufende Termin von heute (z. B. „📅 14:00 Zahnarzt“). Abschalten:
  am Display Einstellungen → **Anzeige** → „Heutige Termine im Bildschirmschoner zeigen“.

### Kalender in der Gebäudeautomation (Regeln)

Eine **Regel** ist ein, solange ein Termin mit einem ihrer Stichwörter läuft (gesucht in Titel, Ort und Kategorie).
Beispiele:

| Regel | Stichwörter | Vorlauf | Im Miniserver |
|---|---|---|---|
| Urlaub | Urlaub, Ferien | 0 | Betriebsmodus „Abwesend“, Alarmanlage scharf |
| Gäste | Gäste, Besuch | 120 min | Gästezimmer vorheizen |
| Homeoffice | Homeoffice (nur Kalender „Arbeit“) | 30 min | Büro auf Komfort-Temperatur |

Jede Regel liefert dem Miniserver zwei Eingänge über **Modbus**: *ein/aus* und *Minuten bis zum nächsten Termin*.
Rechts im Fenster stehen die Modbus-IOs. Nach dem Übertragen ans Display schreibt **Modbus im Miniserver-Programm …**
(Menü Miniserver) die Eingänge direkt ins Programm des Miniservers – danach im Loxone Config verwenden.

## Abfahrten (Wiener Linien, ÖBB)

Die nächsten U-Bahnen, Straßenbahnen, Busse und Züge Ihrer Station – in Echtzeit, direkt neben der Haustür.

1. **Hinzufügen ▾ → Abfahrten (Wiener Linien, ÖBB) …**
2. Quelle wählen – **Wiener Linien** oder **ÖBB (inoffiziell)** –, Station suchen (z. B. „Stephansplatz“ oder
   „Wien Hbf“), **Station hinzufügen**. Bis zu 3 Stationen pro Kachel, auch gemischt.
3. **Linien laden** und die Linien/Richtungen anhaken, die Sie interessieren (nichts angehakt = alle).
4. **Gehzeit zur Station** eintragen: Abfahrten, die Sie zu Fuß nicht mehr erreichen, blendet die Kachel aus.
   Darunter wählen Sie die **angezeigten Verbindungen** und ob die Kachel die **Abfahrtszeit statt Minuten** zeigt.
5. Die Kachel auf eine Seite ziehen, **Auf Display übertragen**.

Das Display fragt die Wiener Linien alle 30 Sekunden ab, die ÖBB jede Minute; dazwischen zählen die Minuten selbst
herunter. Linien erscheinen in ihren
Farben (U1 rot, U2 violett, U3 orange …). Bei einer Störung einer gewählten Linie steht **⚠ Störung** auf der Kachel;
antippen zeigt alle Abfahrten mit Uhrzeit, barrierefreie Fahrzeuge (♿) und den Störungstext. Bei Zügen der ÖBB
stehen zusätzlich **Gleis** (orange bei Gleiswechsel) und **Verspätung** („+4“); ausfallende Züge sind durchgestrichen.
Mit * markierte Zeiten sind laut Fahrplan, ohne Echtzeit.

**Angezeigte Verbindungen:** Im Dialog oder am Display über das Zahnrad der Kachel wählen Sie die Verkehrsmittel:
U-Bahn, Straßenbahn, Bus, S-Bahn und Zug – und ob die Kachel die Abfahrtszeit (z. B. „22:56“) statt der Minuten
zeigt. Jede Änderung gilt sofort, ein Speichern ist nicht nötig. Am Display ist dafür die Einstellungs-PIN nötig (falls gesetzt); das
Konfigurationstool übernimmt die Änderung beim nächsten Übertragen.

Die Abfahrten sind eine reine Anzeige auf dem Display: Das Plug-in hat keine Modbus-Register und erscheint nicht im
Miniserver-Programm.

**Datenquellen:**

- **Wiener Linien:** offene Daten (CC BY 4.0, ohne Konto).
- **ÖBB:** Abfahrtstafel des ÖBB-Fahrplans (Scotty). Die ÖBB bieten dafür **keine offizielle Schnittstelle** an – die
  Daten dienen nur der persönlichen Information. Ändern die ÖBB etwas, zeigt die Kachel „nicht erreichbar: ÖBB“, bis
  ein Update kommt; Stationen der Wiener Linien laufen unabhängig davon weiter.

| Kachel | Ganze Seite | Alle Abfahrten |
|---|---|---|
| <img src="img/blocks/PluginDepartures.png" alt="Abfahrten-Kachel" width="180"> | <img src="img/blocks/PluginDepartures_full.png" alt="Abfahrten ganze Seite" width="220"> | <img src="img/blocks/PluginDepartures_window.png" alt="Abfahrten Fenster" width="200"> |

## PV-Prognose

Wie viel Strom liefert Ihre PV-Anlage heute und morgen? Das Display rechnet es aus der Strahlungsprognose von
Open-Meteo selbst aus – ohne Wechselrichter-Anbindung, ohne Konto.

1. **Hinzufügen ▾ → PV-Prognose …**
2. Ort suchen (z. B. „Graz“) und aus der Liste wählen.
3. Unter **Dachflächen** jede Fläche eintragen – bis zu 6, z. B. bei einem Ost-West-Dach:
   - **Leistung (kWp)** der Module auf dieser Fläche,
   - **Neigung** (0° = flach, 90° = Fassade),
   - **Ausrichtung** (Süd, Südwest, West …),
   - **Verluste** für Kabel, Wechselrichter und Verschmutzung (Standard 14 %).
4. Optional **Wechselrichter**: die maximale AC-Leistung; die Summe der Flächen wird darauf begrenzt.
5. **Vorschau** zeigt sofort die erwarteten kWh für heute, morgen und übermorgen. **OK**.
6. Die Kachel auf eine Seite ziehen, **Auf Display übertragen**.

Die Kachel zeigt den erwarteten Ertrag heute groß, morgen darunter und den Verlauf der Leistung über den Tag mit
einer Markierung für jetzt. Antippen öffnet **Heute · Morgen · Übermorgen** mit Stundenbalken, Summe, Spitze,
Rest des Tages und dem Anteil jeder Dachfläche. Das Display holt die Prognose alle 30 Minuten.

**Werte ablesen:** Im Fenster einen Balken antippen oder mit dem Finger darüberfahren – eine Blase zeigt die Stunde,
die Leistung und bei mehreren Flächen den Anteil jeder Fläche. Auf der Kachel selbst den Finger auf der Kurve
gedrückt halten und ziehen; loslassen blendet den Cursor wieder aus.

**Dachflächen am Display ändern:** Das Zahnrad der Kachel öffnet die Dachflächen (Einstellungs-PIN, falls gesetzt).
Mit − und + stellen Sie Leistung, Neigung, Ausrichtung und Verluste ein, antippen des Namens öffnet die Tastatur;
**Fläche hinzufügen** (bis zu 6), der Papierkorb entfernt eine Fläche, unten die Grenze des Wechselrichters.
Die Änderungen gelten beim Schließen des Fensters – dann rechnet das Display die Prognose neu. Das Config-Tool
übernimmt sie beim nächsten Übertragen; den Ort stellen Sie nur im Config-Tool ein.

<img src="img/blocks/PluginPvForecast_settings.png" alt="Dachflächen am Display" width="260">

**Miniserver:** Ertrag heute, morgen, übermorgen und Rest heute (kWh), erwartete Leistung jetzt, in 1 Stunde und
Spitze heute (kW) sowie das Alter der Daten gibt es als Modbus-Eingänge (siehe [Modbus](05-modbus.md)) – z. B. den
Boiler erst aufheizen, wenn morgen wenig Sonne kommt, oder das Auto laden, wenn die Leistung jetzt reicht.

Die Prognose ist eine Schätzung aus Wetterdaten: Verschattung, Schnee auf den Modulen oder ein Wechselrichter,
der abregelt, sind nicht berücksichtigt.

| Kachel | Ganze Seite | Prognose |
|---|---|---|
| <img src="img/blocks/PluginPvForecast.png" alt="PV-Kachel" width="180"> | <img src="img/blocks/PluginPvForecast_full.png" alt="PV ganze Seite" width="220"> | <img src="img/blocks/PluginPvForecast_window.png" alt="PV Fenster" width="200"> |

## Gäste-WLAN (QR-Code)

Besuch da? Antippen, mit der Handykamera scannen, verbunden – ohne Abtippen des Passworts.

1. **Hinzufügen ▾ → Gäste-WLAN (QR-Code) …** (das Config-Tool muss mit dem Display verbunden sein)
2. **WLAN-Name (SSID)** genau wie am Router eintragen, auch Groß-/Kleinschreibung und Leerzeichen.
3. **Verschlüsselung** wählen (WPA/WPA2/WPA3 oder offen) und das **Passwort** eingeben.
4. Wenn nötig: **Verstecktes Netz**, **Passwort auch als Text beim Code anzeigen** (für Laptops ohne Kamera) und
   **Geschützt** – dann fragt das Display vor dem Anzeigen nach dem Passwort des Display-Benutzers.
5. **OK**, die Kachel auf eine Seite ziehen, **Auf Display übertragen**.

![Gäste-WLAN einrichten](img/tool_wifiqr.png)

**Oder ohne Eintippen: WLAN des Displays verwenden.** Mit diesem Häkchen zeigt der Code das WLAN, mit dem das Display
gerade verbunden ist. Name und Passwort liest das Display bei jedem Antippen neu; nach einer Änderung am Router müssen Sie
hier nichts nachtragen. Besucher kommen damit in dasselbe Netz wie das Display, meist also auch zum Miniserver. Mit
**Geschützt** fragt das Display vorher nach dem Passwort.

Das geht nicht, wenn das Display nur am LAN-Kabel hängt oder das WLAN eine Benutzeranmeldung verlangt (Firmen-WLAN). Die
Kachel zeigt dann den Grund. Tool **und** Display brauchen Version 0.129.0 oder neuer.

Antippen der Kachel zeigt den Code groß, immer schwarz auf weiß. Das Fenster schließt nach einer Minute von selbst.
Bis zu 4 WLANs sind möglich.

> **Tipp:** Verwenden Sie ein eigenes **Gäste-WLAN** Ihres Routers. Jeder, der vor dem Display steht, kann den Code
> scannen – und das Passwort weitergeben.

**Wo liegt das eingegebene Passwort?** Nur am Display. Es steht nicht in der Konfiguration, nicht in einer Sicherung und nicht im
Protokoll. Nach dem Tausch des Displays zeigt die Kachel deshalb **Passwort fehlt** – dann im Config-Tool die
Einstellungen des Gäste-WLANs öffnen und es einmal neu eingeben.

| Kachel | Ganze Seite | QR-Code |
|---|---|---|
| <img src="img/blocks/PluginWifiQr.png" alt="Kachel Gäste-WLAN" width="180"> | <img src="img/blocks/PluginWifiQr_full.png" alt="Gäste-WLAN ganze Seite" width="220"> | <img src="img/blocks/PluginWifiQr_window.png" alt="QR-Code des Gäste-WLANs" width="200"> |

## Timer (Eieruhr)

Nudeln, Eier, Tee: Antippen, fertig. Ist die Zeit um, meldet sich das Display – auch wenn es gerade dunkel ist.

1. **Hinzufügen ▾ → Timer (Eieruhr) …**
2. **Zeit beim Antippen** einstellen: Mit dieser Zeit startet ein Tipp auf die Kachel.
3. Unter **Schnellwahl** eigene Zeiten mit Namen anlegen, z. B. „Eier weich 5:00“ (bis zu 12).
4. **OK**, die Kachel auf eine Seite ziehen, **Auf Display übertragen**.

![Timer einrichten](img/tool_timer.png)

Für mehrere Timer gleichzeitig fügen Sie einfach mehrere hinzu (bis zu 8), jeder bekommt seine eigene Kachel.

**Bedienen:** Antippen der Kachel startet den Timer, noch einmal hält ihn an, noch einmal setzt ihn fort. Der Knopf
**i** öffnet das Fenster:

- Minuten und Sekunden mit − und + einstellen und **Start**,
- während der Timer läuft: **Pausieren**, **Stopp**, **+1 min**, **+5 min**,
- **Schnellwahl** – ein Tipp startet sofort,
- **Ton und Lautstärke …** – ein Klang aus der Liste, auch „Kein Ton“. Das gilt nur für diesen Timer und bleibt am
  Display gespeichert.

**Wenn die Zeit um ist,** geht das Display an, läutet und zeigt groß den Namen, dazu **+1 Minute** und **Stopp**. Das
klappt auch bei [gesperrtem Display](09-einstellungen-display.md#display-sperren-und-putzen). Nach 3 Minuten hört es von
selbst auf; die Kachel zeigt dann, wie lange der Timer schon abgelaufen ist. Wecker, Alarme und die Türklingel haben
Vorrang: Solange sie läuten, schweigt der Timer.

Im Bildschirmschoner steht unter der Uhr der Timer, der als Nächstes abläuft.

| Zeit ist um | Bildschirmschoner |
|---|---|
| <img src="img/display_timer_ring.png" alt="Timer abgelaufen" width="260"> | <img src="img/display_timer_saver.png" alt="Timer im Bildschirmschoner" width="260"> |

**Miniserver:** Als [Modbus-Eingänge](05-modbus.md) gibt es „Timer läuft“, „Timer abgelaufen“ (1, solange er läutet) und
die Restzeit in Sekunden, als Ausgänge Start, Stopp und Pause. So blinkt zum Beispiel das Licht im Garten, wenn die
Nudeln fertig sind, oder ein Taster startet den Timer.

Ein Update oder Neustart der Display-App unterbricht laufende Timer nicht. Nach einem Stromausfall sind sie gelöscht.

| Kachel | Ganze Seite | Fenster |
|---|---|---|
| <img src="img/blocks/PluginTimer.png" alt="Timer-Kachel" width="180"> | <img src="img/blocks/PluginTimer_full.png" alt="Timer ganze Seite" width="220"> | <img src="img/blocks/PluginTimer_window.png" alt="Timer-Fenster" width="200"> |

## Benachrichtigung

Der Miniserver schickt einen Text, und das Display zeigt ihn groß im Vollbild – zum Beispiel „Die Waschmaschine ist
fertig“ oder „Die Post ist da“. Auf Wunsch spielt es vorher einen Ton und liest den Text vor.

> **Nur mit Netzwerk-Interkommunikation.** Modbus kann keine Texte übertragen. Die Verbindung zum Miniserver stellen Sie
> um, wie unter [Netzwerk-Interkommunikation](05-modbus.md#netzwerk-interkommunikation) beschrieben.

1. **Hinzufügen ▾ → Benachrichtigung …**
2. **Name** vergeben, z. B. „Waschküche“. Er steht oben im Vollbild.
3. **Anzeigedauer** wählen: So lange bleibt die Meldung stehen (10 s bis 30 min, Voreinstellung 1 min). Mit „Bis OK“
   bleibt sie, bis jemand **OK** tippt.
4. **Ton** und **Lautstärke** wählen, auch „Kein Ton“.
5. Für die Sprachausgabe **Text vorlesen** anhaken und eine **Stimme** wählen. Beim ersten Mal **Sprachausgabe
   einrichten** klicken: Das Display lädt Piper (etwa 210 MB) und die Stimme (20–70 MB) aus dem Internet. Das dauert
   einige Minuten. Danach funktioniert die Sprachausgabe ohne Internet.
6. **Testen** spielt Ton und Sprache am Display ab.
7. **OK**, dann **In Miniserver-Programm übertragen**.

![Benachrichtigung einrichten](img/tool_notify.png)

**Im Miniserver** bekommt die Gegenstelle „Benachrichtigung“ zwei Ausgänge:

- **Meldung** (Text): Den Text zum Beispiel mit einem Status-Baustein setzen. Ein leerer Text schließt die Meldung.
- **Lautstärke** (0–100 %): Gibt die Lautstärke vor, etwa leiser in der Nacht. Bei 0 gilt die Einstellung im
  Config-Tool.

**Am Display** geht das Bild an, der Ton spielt, danach kommt die Sprache. Die Meldung verschwindet mit **OK**, nach der
Anzeigedauer oder mit einem leeren Text. Der Miniserver wiederholt seine Ausgänge jede Minute. Derselbe Text erscheint
deshalb nicht noch einmal, sobald er bestätigt ist. Erst ein anderer Text, oder ein leerer Text dazwischen, gilt als neue
Meldung. Wecker, Alarme, Türklingel und Timer haben Vorrang.

<img src="img/display_notify.png" alt="Benachrichtigung im Vollbild" width="420">

Für mehrere Zwecke fügen Sie mehrere Benachrichtigungen hinzu (bis zu 8), jede mit eigenem Ton.
