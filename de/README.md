# Anleitungen – Home Automation Display

[English](../en/README.md)

Schritt-für-Schritt-Anleitungen, auch für Einsteiger. Am besten in dieser Reihenfolge – jeder Schritt baut auf dem
vorigen auf.

**Neu hier?** Zuerst [Was kann das Display?](00-funktionen.md)

Alle Anleitungen in einer Datei: [Handbuch als PDF](../../../releases/download/aktuell/Handbuch-Home-Automation-Display-DE.pdf) · Windows-Programm: [Config-Tool herunterladen](../../../releases/download/aktuell/HomeAutomationDisplayConfig.exe)

## Einrichten

| Nr. | Anleitung | Worum es geht |
|---|---|---|
| 1 | [Display ins Netzwerk bringen](01-netzwerk.md) | Einschalten, LAN-Kabel oder WLAN, Adresse ablesen |
| 2 | [Display im Config-Tool finden – Geräteverwaltung](02-geraeteverwaltung.md) | Suchen, identifizieren, zuordnen, verbinden, Passwort, alle Displays verwalten |
| 3 | [Miniserver verbinden und erste Seite](03-erste-seite.md) | Loxone vorbereiten, Miniserver eintragen, erste Kachel |
| 4 | [Seiten gestalten](04-seiten-gestalten.md) | Tabs, Kacheln, Größe, Bildschirme, Vorschau |

## Geräte und Miniserver

| Nr. | Anleitung | Worum es geht |
|---|---|---|
| 5 | [Modbus und Interkommunikation](05-modbus.md) | Display und Geräte im Miniserver nutzen, automatisch ins Miniserver-Programm übertragen |
| 6 | [Nuki](06-nuki.md) | Smart Lock und Opener über Bluetooth koppeln |
| 7 | [Shelly](07-shelly.md) | BLU-Sensoren, WLAN-Steckdosen und -Relais, Dimmer, RGBW, Lampen (auch Gen1), Präsenzmelder |
| 8 | [Wetter, Kalender und weitere Dienste](08-wetter-kalender.md) | Wettervorhersage, Kalender, Gäste-WLAN als QR-Code, Timer, Benachrichtigungen mit Sprachausgabe; Kalender-Regeln für die Gebäudeautomation, Abfahrten der Wiener Linien und der ÖBB, PV-Ertragsprognose |
| 14 | [MQTT – Zigbee, Tasmota & Co.](14-mqtt.md) | Display als MQTT-Broker, Themen als Ein- und Ausgänge des Miniservers |

## Alltag

| Nr. | Anleitung | Worum es geht |
|---|---|---|
| 9 | [Einstellungen am Display](09-einstellungen-display.md) | WLAN, Helligkeit, Bildschirmschoner, Startseite, Nachtmodus, Zugang |
| 10 | [Software-Update](10-software-update.md) | Ein Display oder alle auf einmal aktualisieren |
| 11 | [Sichern und Wiederherstellen](11-sichern-wiederherstellen.md) | Backup, Export, Display tauschen |
| 12 | [Fehlerbehebung](12-fehlerbehebung.md) | Häufige Probleme und ihre Lösung |
| 13 | [Unterstützte Bausteine](13-bausteine.md) | Alle Loxone-Bausteine mit Bild und Beschreibung |

## Eigene Steuerung (PLC)

| Nr. | Anleitung | Worum es geht |
|---|---|---|
| 15 | [PLC – die eigene Steuerung im Display](15-plc.md) | Logik grafisch erstellen, simulieren, übertragen, live beobachten, Kacheln, mehrere Displays |
| 16 | [Bausteine der PLC](16-plc-bausteine.md) | Alle Bausteine der PLC mit Kurzbeschreibung |

## Kleines Wörterbuch

| Begriff | Bedeutung |
|---|---|
| **Display** | das Touch-Gerät an der Wand |
| **Config-Tool** | das Windows-Programm `HomeAutomationDisplayConfig.exe`, mit dem Sie die Displays einrichten |
| **Gerät** (im Config-Tool) | der Eintrag für ein Display auf Ihrem PC |
| **Miniserver** | die Loxone-Zentrale Ihres Hauses |
| **Loxone Config** | das Programm von Loxone, mit dem der Miniserver programmiert wird |
| **Baustein** | eine Funktion im Miniserver, z. B. Lichtsteuerung oder Jalousie |
| **Kachel** | die Fläche am Display, die einen Baustein zeigt und bedient |
| **Tab** | eine Seite am Display; man wischt zwischen den Tabs |
| **Plug-in** | ein Gerät oder Dienst, mit dem das Display selbst spricht (Nuki, Shelly, Wetter, Kalender) |
| **Modbus** | eine Sprache, mit der Miniserver und Display Werte austauschen (der Miniserver fragt ab) |
| **Netzwerk-Interkommunikation** | die zweite Sprache: Miniserver und Display schicken sich Werte gegenseitig zu; jedes Gerät ist eine **Gegenstelle** |
| **IP-Adresse** | die Adresse eines Geräts im Netzwerk, z. B. 192.168.1.24 |
| **LAN / WLAN** | Netzwerk mit Kabel / ohne Kabel |
| **Übertragen** | die Einstellungen aus dem Config-Tool ans Display schicken |
| **PLC** | die eingebaute Steuerung des Displays; führt Ihre eigene Logik aus, auch ohne Miniserver |
| **PLC-Baustein** | eine Funktion der PLC, z. B. UND, Schaltuhr oder Lichtsteuerung; auf der Zeichenfläche mit Linien verbunden |
| **Merker** | ein gespeicherter Wert, den die ganze Logik lesen und schreiben kann |
| **Simulation** | die Logik läuft zum Testen am PC statt im Display |
| **LiveView** | zeigt die Werte der Logik, die gerade im Display läuft |

Die Bilder zeigen Beispieldaten. Sie werden mit `python -m tools.guide_shots --lang de` neu erzeugt.
