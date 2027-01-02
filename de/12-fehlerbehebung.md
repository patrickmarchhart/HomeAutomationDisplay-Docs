# 12. Fehlerbehebung

[← Übersicht](README.md) · [English](../en/12-troubleshooting.md)

| Problem | Lösung |
|---|---|
| Das Tool findet das Display nicht | Display und PC im selben Netz? In der **Geräteverwaltung** mit **Neu …** die IP-Adresse direkt eintragen. Die IP steht am Display unter Einstellungen → **Info**. |
| „Nicht verbunden“ | **Verbinden** mit Benutzer `admin` und dem Passwort des Displays. |
| Das Tool fragt bei jeder Verbindung nach dem Passwort | Beim Verbinden „Passwort merken (verschlüsselt für diesen Windows-Benutzer)“ anhaken. Gespeicherte Logins stehen in der Geräteverwaltung (Spalte *Zugangsdaten*). |
| Passwort des Displays vergessen | Wer das Display eingerichtet hat, kann das admin-Passwort zurücksetzen (siehe technische Referenz, Abschnitt *Installation*). |
| Display: „Anmeldung abgelehnt (Code …)“ | Der Miniserver lehnt Benutzer/Passwort ab. Das Display braucht das **Passwort** des Loxone-Benutzers, nicht den Zugangscode. Der Benutzer braucht das Recht für App/Visualisierung. |
| Display: „der Miniserver sperrt das Display noch … min“ | Zu viele Fehlversuche. Zugangsdaten korrigieren und warten, bis die Sperre endet. |
| Kachel zeigt „?“ / „nicht in Visualisierung“ | Den Baustein im Loxone Config für die Visualisierung freigeben und in den Miniserver speichern. |
| Nach einem Update alte Version | Version unter Einstellungen → **Info** prüfen, Update erneut ausführen ([Software-Update](10-software-update.md)). |
| Config-Tool: „Der Update-Server ist nicht erreichbar“ | Hat der PC Internet? Eine Firewall oder ein Firmennetz kann `github.com` sperren. Das Tool arbeitet auch ohne Update weiter. |
| Config-Tool: „… darf in seinem Ordner nicht schreiben“ | Die Datei liegt z. B. unter *Programme*. In einen eigenen Ordner verschieben (z. B. *Dokumente*) oder die neue Version von der [Download-Seite](../../../releases/tag/aktuell) laden. |
| Config-Tool: „Die heruntergeladene Datei ist unvollständig oder verändert“ | Es wurde nichts installiert. Später noch einmal versuchen – vielleicht wurde gerade eine neue Version veröffentlicht. |
| Config-Tool hat kein Menü **Hilfe** | Die Version ist älter als 0.125: einmal von Hand herunterladen ([Software-Update](10-software-update.md)). |
| SSH: „Schlüssel hat sich geändert“ | Nur bestätigen, wenn das Display neu aufgesetzt wurde. Sonst ist unter dieser IP vielleicht ein anderes Gerät. |
| Display nach dem Ändern der IP-Adresse nicht mehr erreichbar | Am Display Einstellungen → **Netzwerk** → **IP-Einstellungen …** → **Automatisch (DHCP)** oder die Werte korrigieren ([Einstellungen](09-einstellungen-display.md#netzwerk)). |
| Kein WLAN nach einer Neuinstallation | Am Display „Netzwerk einrichten“ → WLAN neu verbinden. |
| Kalender: „Kalender nicht lesbar“ | Link im Config-Tool mit **Prüfen** testen. Bei Google die *Privatadresse* (iCal) verwenden, nicht die öffentliche Adresse eines privaten Kalenders. |

## Nuki, Shelly, Miniserver

| Problem | Lösung |
|---|---|
| Nuki wird nicht gefunden / koppelt nicht | Näher ans Display, Knopf am Schloss 5 s drücken und gleich koppeln – siehe [Nuki](06-nuki.md) |
| Nuki-Kachel „offline“ | Bluetooth-Reichweite; Signalstärke im Fenster **i** prüfen |
| Shelly BLU zeigt keine Werte | Taste am Gerät drücken; bei verschlüsselten Geräten Schlüssel prüfen – siehe [Shelly](07-shelly.md) |
| Shelly-Steckdose nicht erreichbar | Feste Adresse prüfen, **Verbindung testen** |
| Älteres Shelly-Gerät (Gen1) wird nicht gefunden | Zuerst mit der Shelly-App ins WLAN bringen, dann **Im WLAN suchen** – siehe [Shelly](07-shelly.md#ältere-shelly-geräte-gen1) |
| Shelly-Licht geht nur ein/aus | Den SMART Aktor direkt an den Ausgang `AQ` der Lichtsteuerung anschließen – siehe [Shelly](07-shelly.md#lichtgeräte-vom-miniserver-steuern) |
| Präsenzmelder erkennt an der falschen Stelle | **Zonen und Sensoreinstellungen …**: Montagehöhe prüfen, **Neigung kalibrieren**, Zonen mit den roten Punkten abgleichen – siehe [Shelly](07-shelly.md#präsenzmelder-presence-gen4) |
| Miniserver bekommt keine Werte | Feste IP des Displays, Adresse der Gegenstelle und eigene ID des Miniservers in Loxone Config; bei Verschlüsselung dasselbe Passwort – siehe [Miniserver](05-modbus.md) |
| Nach „Display im Miniserver-Programm“ fehlt etwas in Loxone Config | Projekt **vom Miniserver** laden, nicht die alte Datei vom PC |

## PLC

| Problem | Lösung |
|---|---|
| „Auf das Display übertragen“ geht nicht | Der Editor nennt die Ursache und markiert den Baustein, z. B. einen Empfänger ohne Sender oder eine Schleife ohne Rückkopplung. Erst beheben, dann erneut übertragen. |
| „Die PLC ist mit einem anderen Config-Tool verbunden“ | Ein anderer PC hat die LiveView offen. Dort beenden oder 30 s warten. Zum reinen Zuschauen den Beobachter-Zugang nutzen (Menü PLC). |
| Display zeigt „PLC antwortet nicht“ | Bei gekoppelten Displays: Ist der Master eingeschaltet und im Netz? Sonst das Display neu starten. |
| Display zeigt „PLC überlastet“ | Die Logik braucht länger als ein Zyklus. Im Editor die Zykluszeit erhöhen (z. B. 100 ms) oder die Logik vereinfachen. |
| Schaltuhr schaltet nicht | Das Display braucht die richtige Uhrzeit (Internet bzw. Zeitserver). Ohne Uhrzeit schaltet die Schaltuhr nicht. |
| Eine PLC-Kachel fehlt in der Bausteinliste | Im Zahnrad-Fenster des Bausteins „Am Display anzeigen“ ankreuzen und die Logik übertragen. |
| Werte kommen nicht an oder die Verschlüsselung klappt nicht | Im Tool *Display → Wartung → Diagnose (Logs)* den Reiter **Interkommunikation** öffnen und **Start** drücken. Der Monitor zeigt jedes Paket mit Inhalt und bei verworfenen Paketen den Grund (z. B. „Kennwort passt nicht“, falscher Seed). Für Bluetooth-Geräte und Modbus gibt es eigene Monitore. Mit **Speichern …** als JSON sichern, mit **Laden …** wieder ansehen. |
| Der Miniserver kann ein Gerät nicht mehr schalten | Die PLC schaltet dieses Gerät; es ist dann für den Miniserver gesperrt. Den Ausgang in der Logik entfernen. |

Weitere technische Fälle (Grafik, Protokolle, Installation per SSH) klärt der Support bzw. die technische Referenz für
Entwickler.
