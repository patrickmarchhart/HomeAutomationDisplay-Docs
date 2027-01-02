# Was kann das Home Automation Display?

[← Übersicht](README.md) · [English](../en/00-features.md)

**Ihr Loxone-Zuhause auf einen Blick – direkt an der Wand, ohne Handy und ohne App.**

Licht, Beschattung, Heizung, Energie, Musik und Türschloss bedienen Sie mit einem Fingertipp auf einem Touch-Display.
Was wo angezeigt wird, legen Sie selbst fest: Im Config-Tool am PC gestalten Sie Ihre Seiten per Drag & Drop, mit
Vorschau, und übertragen sie mit einem Klick auf das Display.

**Neu:** Das Display steuert auf Wunsch auch selbst – mit der eingebauten [PLC](#ihre-eigene-steuerung--auch-ganz-ohne-miniserver),
ganz ohne Miniserver.

## Zwei Größen – eine Bedienung

| Kompakt: quadratisch, 480 × 480 | Großzügig: 8 Zoll, 1280 × 800 |
|---|---|
| ![Quadratisches Display](img/display_page.png) | ![8-Zoll-Display](img/display_page_8inch.png) |
| Passt an die Stelle eines Lichtschalters. Ideal für einzelne Räume: Licht, Jalousie, Raumklima immer griffbereit. | Die Schaltzentrale für das ganze Haus. Viel Platz für Kacheln, Energiefluss, Kalender und Wetter auf einer Seite – quer oder hochkant montiert. |

Beide Varianten verwenden dieselbe Software und dasselbe Config-Tool. Ihre Seiten passen sich der Größe an.

## Gestalten Sie Ihr Display, wie es Ihnen gefällt

Keine starre Vorlage: Sie entscheiden, was wo steht und wie es aussieht.

- **Tabs nach Ihrer Ordnung** – nach Räumen, Etagen oder Themen wie „Energie“ und „Garten“, jeder mit eigenem Namen
  und Icon. Am Display wischen Sie zwischen den Tabs.
- **Kacheln frei anordnen** – per Drag & Drop an jede Stelle, in jeder Größe, mit Einrasten an halben, drittel und
  viertel Größen. Eine Kachel darf auch die ganze Seite füllen.
- **Eigene Beschriftung** – jede Kachel bekommt den Namen, den Sie möchten, statt der Bezeichnung aus Loxone Config;
  auf Wunsch nur das Icon ohne Text.
- **Eigene Icons und Farben** – Icons aus der Bibliothek oder eigene SVG-Dateien, Kachelfarben automatisch nach
  Funktion oder individuell gewählt. Auch Lichtstimmungen und Auswahltasten lassen sich umbenennen und mit Icons
  versehen.
- **Ihr Stil** – helles oder dunkles Design, Seiten länger als der Bildschirm (einfach weiterwischen).

Die **Vorschau** im Config-Tool zeigt jede Änderung so, wie sie am Display aussehen wird – erst wenn alles passt,
übertragen Sie mit einem Klick.

| Dunkles Design | Helles Design |
|---|---|
| ![Dunkles Design](img/display_page.png) | ![Helles Design](img/display_page_light.png) |

**Jede Kachel nach Ihren Wünschen:** eigener Titel, eigenes Icon und eigene Farbe – oder Lichtstimmungen mit
eigenen Namen und Symbolen, z. B. „Kino“ statt „TV“.

| Kachel beschriften, Icon und Farbe wählen | Lichtstimmungen umbenennen und mit Icons versehen |
|---|---|
| ![Kachel-Einstellungen](img/tool_tile_dialog.png) | ![Lichtstimmungen](img/tool_mood_dialog.png) |

![Seiten gestalten im Config-Tool](img/tool_main.png)

[Seiten gestalten](04-seiten-gestalten.md)

## Alle Ihre Loxone-Bausteine – schön als Kachel

Über 50 Loxone-Bausteintypen erkennt das Display automatisch und zeigt sie als passende Kachel: ein Dimmer als
Schieberegler, die Raumregelung als Drehregler, die Jalousie mit Fensterbild, der Energiefluss als lebendige Grafik.
Ein Tipp bedient, ein **Zahnrad** oder **Knopf i** öffnet alle Details.

| Licht | Beschattung | Klima | Energie |
|---|---|---|---|
| ![Lichtsteuerung](img/blocks/LightControllerV2.png) | ![Jalousie](img/blocks/Jalousie.png) | ![Raumregelung](img/blocks/IRoomControllerV2.png) | ![Energiefluss](img/blocks/EFM.png) |

Jede Kachel darf auch eine ganze Seite füllen – zum Beispiel der Energiefluss als großes Dashboard.

![Energiefluss über die ganze Seite](img/blocks/EFM_full.png)

Alle Bausteine mit Bild: [Unterstützte Bausteine](13-bausteine.md)

## Ihre eigene Steuerung – auch ganz ohne Miniserver

**Das Display ist nicht nur Bedienung, es ist auch die Zentrale.** Mit der eingebauten **PLC** läuft Ihre eigene
Hausautomation direkt im Display: Bewegungsmelder schalten das Licht, die Schaltuhr regelt die Heizung, die
Beschattung folgt der Sonne, der Energiemanager lädt das Auto mit Ihrem Solarstrom. Einen Miniserver brauchen Sie
dafür nicht, und wenn Sie einen haben, arbeiten beide Hand in Hand.

![PLC-Editor](img/plc_editor.png)

- **Programmieren wie die Profis, so einfach wie Malen:** Bausteine aus der Palette ziehen, mit Linien verbinden,
  fertig. Wer Loxone Config kennt, fühlt sich sofort zu Hause.
- **Rund 170 Bausteine** nach dem Vorbild von Loxone: Logik und Zeitglieder, Lichtsteuerung mit Farbrad und
  Stimmungen, Beschattung mit Sonnenstandsautomatik, Raumregelung, Lüftung, Sauna, Pool, Bewässerung, Alarmanlage,
  Brandalarm, Wecker, Zähler, Energiemanager, PV-Vorhersage, Spotpreis-Optimierer, E-Mail-Versand …
- **Erst testen, dann einschalten:** Die Simulation führt Ihre Logik am PC aus, auf Wunsch im Zeitraffer. Erst wenn
  alles passt, geht sie mit einem Klick ans Display.
- **Live zuschauen und eingreifen:** Die LiveView zeigt jeden Wert, während die Logik im Display läuft. Werte lassen
  sich forcen, Parameter im laufenden Betrieb ändern, und jeder Eingriff wird protokolliert.
- **Ihre Geräte sind sofort dabei:** Shelly-Schalter, -Dimmer und -RGBW, BLU-Sensoren und -Taster, Nuki,
  Modbus-Geräte und das Display selbst stehen als Ein- und Ausgänge bereit, dazu virtuelle Ein- und Ausgänge über
  HTTP und UDP.
- **Gleich mit Kachel:** Lichtsteuerung, Raumregelung, Alarm & Co. erscheinen auf Wunsch als Kachel, genau so schön
  und bedienbar wie die Kacheln des Miniservers.
- **Läuft und läuft:** Die Logik arbeitet im festen 50-ms-Takt, auch wenn der PC aus ist. Zustände und Zählerstände
  überstehen jeden Neustart, und das Backup sichert alles mit.

| Lichtsteuerung | Einstellungen per Zahnrad | Simulation |
|---|---|---|
| ![Lichtsteuerung](img/plc_light.png) | ![Einstellungsfenster](img/plc_settings.png) | ![Simulation](img/plc_simulation.png) |

[PLC-Anleitung](15-plc.md) · [Alle Bausteine der PLC](16-plc-bausteine.md)

## Wetter und Kalender – der Tag auf einen Blick

Die Wettervorhersage für Ihren Ort und die Termine der Familie aus Google, Outlook oder iCloud erscheinen direkt am
Display. Wer Heuschnupfen hat, lässt sich zusätzlich vor Birke, Gräsern & Co. warnen – in klaren Stufen
von „gering“ bis „sehr stark“. Termine farbig nach Kalender, mit Tagesansicht. Das Display liest jeden Kalender im **ICS-Format** (iCal-Link) –
Google, Outlook/Microsoft 365, iCloud oder jeden anderen Dienst, der einen ICS-Link anbietet. Nur lesend und ohne
Anmeldung an Ihrem Kalenderkonto. Besonders praktisch: Stichwörter wie „Urlaub“ oder „Homeoffice“
schalten im Miniserver automatisch Betriebsmodi – die Heizung weiß, dass niemand zu Hause ist.

Beides passt als kleine Kachel neben andere Bausteine oder füllt eine ganze Seite – als Infobildschirm, z. B. im Vorraum.

| | Kachel | Ganze Seite |
|---|---|---|
| **Wetter** | ![Wetter als Kachel](img/blocks/PluginForecast.png) | ![Wetter über die ganze Seite](img/blocks/PluginForecast_full.png) |
| **Kalender** | ![Kalender als Kachel](img/blocks/PluginCalendar.png) | ![Kalender über die ganze Seite](img/blocks/PluginCalendar_full.png) |

Monatsansicht am 8-Zoll-Display:

![Kalender am 8-Zoll-Display](img/display_calendar_8inch.png)

[Wettervorhersage und Kalender einrichten](08-wetter-kalender.md)

## Abfahrten – nie wieder der U-Bahn nachlaufen

Wann kommt die nächste U1, wann der Zug nach Wiener Neustadt? Die Kachel zeigt die Abfahrten der Wiener Linien und
der ÖBB in Echtzeit, in den Farben der Linien, bei Zügen mit Gleis und Verspätung –
und nur die, die Sie zu Fuß noch erreichen. Störungen sehen Sie, bevor Sie aus dem Haus gehen. Über das Zahnrad
wählen Sie direkt am Display, welche Verkehrsmittel erscheinen – nur U-Bahn, nur Züge oder alles.

| Kachel | Alle Abfahrten |
|---|---|
| ![Abfahrten als Kachel](img/blocks/PluginDepartures_full.png) | ![Alle Abfahrten mit Störung](img/blocks/PluginDepartures_window.png) |

[Abfahrten einrichten](08-wetter-kalender.md#abfahrten-wiener-linien-öbb)

## Timer – die Eieruhr an der Wand

Mit nassen Händen einmal antippen, und die Zeit läuft. Eigene Zeiten wie „Eier weich“ oder „Nudeln“ starten mit einem
Tipp. Ist die Zeit um, geht das Display an und läutet – und auf Wunsch blinkt über den Miniserver auch das Licht.

| Kachel | Schnellwahl | Zeit ist um |
|---|---|---|
| ![Timer als Kachel](img/blocks/PluginTimer_full.png) | ![Timer mit Schnellwahl](img/blocks/PluginTimer_window.png) | ![Zeit ist um](img/display_timer_ring.png) |

[Timer einrichten](08-wetter-kalender.md#timer-eieruhr)

## Benachrichtigung – der Miniserver meldet sich

„Die Waschmaschine ist fertig“: Der Miniserver schickt einen Text, das Display zeigt ihn im Vollbild, spielt einen Ton
und liest ihn auf Wunsch vor – mit einer Stimme, die offline am Display spricht. OK tippen oder die eingestellte Zeit
abwarten, und die Meldung ist weg. Nur mit Netzwerk-Interkommunikation.

<img src="img/display_notify.png" alt="Benachrichtigung im Vollbild" width="420">

[Benachrichtigung einrichten](08-wetter-kalender.md#benachrichtigung)

## Gäste-WLAN – scannen statt abtippen

Besuch fragt nach dem WLAN? Die Kachel antippen, das Handy hinhalten, fertig. Das Passwort liegt nur am Display.

| Kachel | QR-Code |
|---|---|
| ![Gäste-WLAN als Kachel](img/blocks/PluginWifiQr_full.png) | ![QR-Code des Gäste-WLANs](img/blocks/PluginWifiQr_window.png) |

[Gäste-WLAN einrichten](08-wetter-kalender.md#gäste-wlan-qr-code)

## PV-Prognose – wissen, wann die Sonne liefert

Wie viel Strom liefert Ihre PV-Anlage heute, morgen und übermorgen? Das Display rechnet es aus der
Strahlungsprognose für bis zu 6 Dachflächen aus – Ost-West-Dach inklusive – und zeigt den Verlauf über den Tag. Die
Werte gehen auch an den Miniserver: Boiler, Wärmepumpe oder Wallbox laufen dann, wenn die Sonne scheint.

| Kachel | Prognose |
|---|---|
| ![PV-Prognose als Kachel](img/blocks/PluginPvForecast_full.png) | ![Prognose mit Stundenbalken](img/blocks/PluginPvForecast_window.png) |

[PV-Prognose einrichten](08-wetter-kalender.md#pv-prognose)

## MQTT – Zigbee, Tasmota & Co. im Miniserver

Zigbee-Sensoren, Tasmota-Steckdosen, ESPHome-Bastelprojekte: Das Display ist ihr MQTT-Broker und reicht die Werte
als Eingänge an den Miniserver weiter – und schaltet die Geräte über seine Ausgänge. Die Themen findet das
Config-Tool per „Broker durchsuchen“, bekannte Geräte bekommen den Schaltbefehl gleich dazu.

![MQTT-Gerät im Config-Tool](img/tool_mqtt.png)

[MQTT einrichten](14-mqtt.md)

## Die Haustür im Griff – Nuki direkt am Display

Nuki Smart Lock und Nuki Opener verbinden sich per Bluetooth direkt mit dem Display – ohne Bridge. Zusperren,
aufsperren, Tür öffnen, Akkustand sehen. Und weil der Zustand auch im Miniserver ankommt, kann z. B. „Haus
verlassen“ automatisch prüfen, ob abgesperrt ist.

Auch der **Miniserver steuert Schloss und Opener über die Netzwerk-Interkommunikation** – das Display ist dabei die Brücke:

| | Ausgänge (Miniserver schaltet) | Eingänge (Miniserver liest) |
|---|---|---|
| **Smart Lock** | Zusperren, Aufsperren, Tür öffnen | Schlosszustand, Türsensor, Akku, letzte Aktion und Auslöser, Fehler |
| **Opener** | Ring to Open ein/aus, Tür öffnen, Daueröffnung ein/aus | Zustand, Ring to Open, Daueröffnung, Akku, letzte Aktion, Fehler |

So sperrt z. B. „Haus verlassen“ die Tür automatisch zu, oder die Klingel öffnet tagsüber für den Paketdienst. Das
Config-Tool trägt die Ein- und Ausgänge auf Wunsch gleich ins Miniserver-Programm ein ([Miniserver](05-modbus.md)).

| Nuki Smart Lock | Nuki Opener |
|---|---|
| ![Nuki](img/blocks/PluginNuki.png) | ![Nuki Opener](img/blocks/PluginNukiOpener.png) |

[Nuki einrichten](06-nuki.md)

## Shelly-Sensoren ohne Zusatzhardware

Das Display ist gleichzeitig ein Empfänger für Shelly-Geräte: BLU-Fenster- und Bewegungssensoren, Temperatur,
Taster, WLAN-Steckdosen und Relais mit Strommessung, Dimmer, RGBW-Geräte und Lampen sowie der
Radar-Präsenzmelder – ältere Gen1-Geräte ebenso wie Gen2 bis Gen4. Alles landet als Eingang im Miniserver – so
erweitern Sie Ihr Loxone-System günstig und ohne Verkabelung. Änderungen kommen sofort an.

| Fenster- und Türsensor (Bluetooth) | Steckdose mit Strommessung (WLAN) |
|---|---|
| ![Shelly BLU Tür/Fenster](img/tool_shelly_sensor.png) | ![Shelly-Steckdose](img/tool_shelly_plug.png) |

Der Miniserver liest und schaltet alles über die **Netzwerk-Interkommunikation** – das Display ist die Brücke:

| Gerät | Ausgänge (Miniserver schaltet) | Eingänge (Miniserver liest) |
|---|---|---|
| **BLU-Sensoren** (Tür/Fenster, Bewegung, H&T, Taster) | – | Fensterkontakt, Bewegung, Neigung, Temperatur, Feuchte, Helligkeit, Tastendrücke, Akku, Online |
| **WLAN-Steckdose / Relais** | Ein/Aus | Schaltzustand, Leistung, Spannung, Strom, Energie, Temperatur, Fehler |
| **Lichtgeräte** (Dimmer, RGB, RGBW, Tunable White, Bulbs) | Dimmer Aktor 0–100 %, SMART Aktor der Lichtsteuerung (Farbe, Farbtemperatur, Überblendzeit) | Zustand, Helligkeit, Online |
| **Radar-Präsenzmelder** | – | Anwesenheit gesamt und je Zone, Zahl der Personen, Helligkeitsstufe, Online |
| **Wetterstation** | – | Temperatur, Feuchte, Luftdruck, Wind, Böen, Windrichtung, Regen, UV, Helligkeit, Taupunkt |

Das Config-Tool trägt die Ein- und Ausgänge auf Wunsch gleich ins Miniserver-Programm ein
([Miniserver](05-modbus.md)).

**Radar-Präsenzmelder Shelly Presence Gen4:** Anders als ein klassischer Bewegungsmelder erkennt das Radar
Personen auch, wenn sie ruhig auf dem Sofa sitzen oder am Schreibtisch arbeiten. Neben der Hauptzone legen Sie bis
zu vier eigene Zonen fest – z. B. Sofa, Esstisch, Schreibtisch – und zeichnen sie im Config-Tool einfach mit der
Maus ein, passend zur Montageposition. Der Miniserver erhält Anwesenheit je Zone, die Zahl der Personen und die
Helligkeit: Licht und Heizung reagieren genau dort, wo jemand ist.

![Präsenzzonen im Config-Tool](img/tool_presence_zones.png)

[Shelly einrichten](07-shelly.md)

## Ruhig, wenn Sie es nicht brauchen

Nach einer einstellbaren Zeit ohne Bedienung wechselt das Display in einen Bildschirmschoner mit großer, gut
lesbarer Uhr und Datum – auch auf Distanz. Ein Tipp, und die Seite ist wieder da.

Auf Wunsch kehrt das Display nach einer Weile von selbst zu Ihrer **Startseite** zurück – festgelegt mit einem
längeren Druck auf den Tab ([Startseite](09-einstellungen-display.md#startseite)).

Zum Abwischen gibt es den **Putzmodus**: von oben nach unten wischen, und das Display reagiert zwei Minuten lang nicht auf
Berührungen ([Display sperren und putzen](09-einstellungen-display.md#display-sperren-und-putzen)).

| Quadratisch | 8 Zoll |
|---|---|
| ![Bildschirmschoner](img/display_screensaver.png) | ![Bildschirmschoner 8 Zoll](img/display_screensaver_8inch.png) |

## Nachtmodus – angenehm im Schlafzimmer

Abends wird das ganze Display dunkel und warm: Seiten, Kacheln und Uhr erscheinen in einer gedämpften Farbe Ihrer
Wahl, z. B. Bernstein, mit eigener, sehr niedriger Helligkeit. Kein grelles Weiß im Schlaf- oder Kinderzimmer – und
trotzdem bleibt alles lesbar und bedienbar.

Den Nachtmodus schaltet Ihr Miniserver: über eine Schaltuhr, mit „Gute Nacht“ oder wenn das Licht ausgeht – über
die Netzwerk-Interkommunikation, ohne zusätzliche Verkabelung. Farbe, Farbhelligkeit und Helligkeit stellen Sie am Display ein; **Vorschau
(10 s)** zeigt sofort das Ergebnis. [Einstellungen am Display](09-einstellungen-display.md) ·
[Miniserver](05-modbus.md)

| Tag | Nacht |
|---|---|
| ![Seite am Tag](img/display_page_8inch.png) | ![Dieselbe Seite im Nachtmodus](img/display_night_8inch.png) |

## Wecker – sanft geweckt, vom Haus mitgedacht

Der Loxone-Wecker wird zur Kachel am Nachttisch-Display: eine große Uhr mit Datum und nächster Weckzeit. Das
Zahnrad öffnet Weckzeiten, Weckton und Schlummern.

- **Standardwecker mit einem Tipp** – der Knopf oben rechts schaltet den Standardwecker (Touch Nightlight) ein oder
  aus und zeigt seine Uhrzeit.
- **Ihr eigener Weckton** – eigene MP3- oder WAV-Dateien über das Config-Tool.
- **Zuverlässig** – weckt der Miniserver nicht, klingelt das Display auf Wunsch selbst.
- **Im Blick** – die nächste Weckzeit steht auch im Bildschirmschoner, die Nacht über.
- **Mehr als ein Wecker** – weil es ein Loxone-Baustein ist, kann der Weckruf in Ihrer Loxone-Programmierung auch die
  Jalousien öffnen, das Licht langsam aufdimmen oder das Bad vorheizen.

| Große Uhr | Im Nachtmodus | Einstellungen |
|---|---|---|
| ![Wecker mit großer Uhr](img/display_alarmclock.png) | ![Wecker im Nachtmodus](img/display_alarmclock_night.png) | ![Wecker-Einstellungen](img/blocks/AlarmClock_window.png) |

[Wecker](09-einstellungen-display.md#wecker)

## Immer informiert

Das Herz-Symbol in der Statusleiste zeigt Meldungen des Miniservers (z. B. „Fenster offen“) und den Zustand aller
Geräte: Batterie schwach, Gerät offline. So bemerken Sie Probleme, bevor sie stören.

![Meldungen](img/display_status.png)

## Verbindet sich nahtlos mit dem Miniserver

Alles, was das Display weiß und kann – Nuki, Shelly, Kalender, Wetter, Helligkeit, Nachtmodus – steht dem Miniserver
über die **Loxone Netzwerk-Interkommunikation** zur Verfügung, in beide Richtungen, auf Wunsch verschlüsselt. Jedes Gerät eine eigene Gegenstelle mit dem Namen „Gerät - Raum“ – Shelly-Lichter sogar als
echte Smartaktoren. Das Config-Tool trägt die Ein- und Ausgänge auf Wunsch **automatisch in Ihr Miniserver-Programm**
ein und hält Namen, Räume und Kategorien dort aktuell. Kein Abtippen von Adressen.

Ändert sich ein Wert – ein Fenster geht auf, das Nuki sperrt, ein Termin beginnt –, schickt das Display ihn **sofort
und direkt** an den Miniserver, ohne auf die nächste Abfrage zu warten. So reagiert Ihre Loxone-Programmierung ohne
Verzögerung.

![Übersicht der Miniserver-IOs](img/tool_modbus_overview.png)

[Netzwerk-Interkommunikation und Miniserver](05-modbus.md)

## Ein Programm für alle Displays

Das Config-Tool findet die Displays im Netzwerk von selbst. Mehrere Displays, Updates für alle auf einmal,
Backup und Wiederherstellung – alles an einem Ort. Neue Versionen findet das Programm selbst und aktualisiert sich auf
Wunsch mit einem Klick.

![Geräteverwaltung](img/tool_device_manager.png)

[Geräteverwaltung](02-geraeteverwaltung.md) · [Seiten gestalten](04-seiten-gestalten.md) · [Software-Update](10-software-update.md)

## Sicherheit – auch bei der Bedienung

Geschützte Bausteine wie die Alarmanlage oder die Zutrittskontrolle (NFC Code Touch) fragen vor dem Schalten nach
dem Visualisierungspasswort des Miniservers. So wird nichts aus Versehen oder von Unbefugten scharf- oder
unscharfgeschaltet.

Die Eingabe wählen Sie selbst: ein großer **Ziffernblock** wie bei einer klassischen Alarmzentrale oder die volle
**Tastatur** für Passwörter mit Buchstaben. Mit „ABC“ wechseln Sie jederzeit vom Ziffernblock zur Tastatur.
[Einstellungen am Display](09-einstellungen-display.md)

| Alarmanlage | Ziffernblock | Tastatur |
|---|---|---|
| ![Alarmanlage](img/blocks/Alarm.png) | ![Ziffernblock](img/display_password_keypad.png) | ![Tastatur](img/display_password_keyboard.png) |

Auch das Display selbst ist geschützt: Zugang nur mit Passwort, Einstellungen am Display mit PIN, Updates
verschlüsselt und signiert, eine Firewall nur für das Nötigste. Die Steuerung läuft lokal in Ihrem Heimnetz – ohne
Cloud-Konto.

## Das Wichtigste auf einen Blick

| | |
|---|---|
| **Displays** | 480 × 480 (quadratisch) und 8 Zoll 1280 × 800 (quer oder hochkant) |
| **Miniserver** | Loxone Miniserver Gen 1 und Gen 2, lokal oder über Remote Connect |
| **Bausteine** | über 50 Loxone-Bausteintypen als Kachel – Licht, Beschattung, Klima, Energie, Alarm, Audio, Intercom … ([Liste mit Bildern](13-bausteine.md)) |
| **Eigene Steuerung (PLC)** | Logik direkt im Display, mit oder ohne Miniserver: rund 170 Bausteine nach dem Vorbild von Loxone, grafischer Editor, Simulation am PC, LiveView mit Eingriffen, Kacheln für die PLC-Bausteine, mehrere Displays ([Anleitung](15-plc.md)) |
| **Gestaltung** | freie Anordnung der Kacheln, beliebig viele Tabs, Seiten länger als der Bildschirm, eigene Symbole, Farben, hell/dunkel |
| **Am Display** | Bildschirmschoner mit großer Uhr, Nachtmodus, Wecker, Klingel, Meldungen des Miniservers |
| **Geräte direkt am Display** | Nuki Smart Lock und Opener (Bluetooth), Shelly BLU-Sensoren, Shelly WLAN-Steckdosen, -Relais, -Dimmer, -RGBW und -Lampen (Gen1 bis Gen4) und Radar-Präsenzmelder (Presence Gen4), Bambu-Lab-3D-Drucker, MQTT-Broker für Zigbee2MQTT, Tasmota, Shelly, ESPHome … |
| **Dienste aus dem Internet** | Wettervorhersage mit Pollenwarnung (Open-Meteo), Abfahrten der Wiener Linien und der ÖBB (inoffiziell) in Echtzeit, PV-Ertragsprognose für bis zu 6 Dachflächen, Kalender im ICS-Format, nur lesend (Google, Outlook, iCloud …) |
| **Miniserver-Anbindung** | Netzwerk-Interkommunikation in beide Richtungen, auf Wunsch verschlüsselt, Änderungen werden sofort übertragen; das Config-Tool schreibt die Ein-/Ausgänge **automatisch ins Miniserver-Programm** |
| **Verwaltung** | Displays im Netzwerk finden und identifizieren, mehrere Displays, Updates für alle auf einmal, Config-Tool aktualisiert sich selbst, Backup und Wiederherstellung |
| **Sicherheit** | Visualisierungspasswort für Alarm & Co. per Ziffernblock oder Tastatur, Passwort für den Zugang, Einstellungs-PIN, verschlüsselte und signierte Updates, Firewall |
| **Sprachen** | Deutsch und Englisch (automatisch wie der Miniserver) |
