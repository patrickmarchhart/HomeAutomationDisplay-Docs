# 9. Einstellungen am Display

[← Übersicht](README.md) · [English](../en/09-display-settings.md)

*Dauer: nach Bedarf · Sie brauchen: nur das Display*

Die Einstellungen öffnen Sie mit dem **Zahnrad** oben rechts in der Statusleiste. Alternativ halten Sie die
Statusleiste 3 Sekunden gedrückt. Ist eine **Einstellungs-PIN** vergeben, fragt das Display zuerst danach (siehe
unten). Änderungen werden sofort gespeichert; **‹ Zurück** führt wieder zu den Kacheln.

| Reiter | Inhalt |
|---|---|
| [**WLAN**](#wlan) | Funknetz suchen, verbinden, vergessen, verborgenes Netz |
| [**Netzwerk**](#netzwerk) | Zustand von WLAN und LAN, IP-Adresse automatisch oder fest |
| [**Gerät**](#gerät) | Sprache, Farben, Helligkeit, Bildschirmschoner, Nachtmodus, Klingel, Mikrofon |
| [**Zeit**](#zeit) | Zeitzone, Sommerzeit, Uhrzeit automatisch oder von Hand |
| [**Zugang**](#zugang) | Verbindung zum Miniserver, Passwort des Displays |
| [**Info**](#info) | Version, Seriennummer, Systemwerte, Neustart, Werksreset |

## WLAN

![WLAN](img/display_settings_wifi.png)

- **Suchen** zeigt die Funknetze in der Nähe (Schloss = verschlüsselt, „gespeichert“ = schon einmal verbunden).
- Netz antippen → Passwort über die Bildschirmtastatur → **Verbinden**. Bei gespeicherten Netzen kann das
  Passwortfeld leer bleiben.
- **Vergessen** löscht ein gespeichertes Netz.
- **Verborgenes Netzwerk hinzufügen …** für Netze, die ihren Namen nicht aussenden: Netzwerkname (SSID) und
  Passwort eintippen.

Mehr dazu, auch zum LAN-Kabel: [Netzwerk einrichten](01-netzwerk.md).

## Netzwerk

![Netzwerk](img/display_settings_network.png)

Für **WLAN** und **LAN** stehen hier Verbindung, IP-Adresse, Gateway (Router), DNS und MAC-Adresse.
**IP-Einstellungen …** öffnet die Adresseinstellung:

- **Automatisch (DHCP)** – der Router vergibt die Adresse (Standard).
- **Statisch** – feste Adresse: IP-Adresse mit Präfix (z. B. `192.168.1.50/24`), Gateway und DNS-Server
  eintragen, **Speichern**.

> Achtung: Mit falschen Werten ist das Display danach im Netzwerk nicht mehr erreichbar. Zurückstellen können Sie
> es immer hier am Display (wieder **Automatisch (DHCP)**). Einfacher ist meist eine feste Adresse im Router.

## Gerät

![Gerät, oberer Teil](img/display_settings_device.png)

Dieser Reiter ist lang – nach unten wischen zeigt die weiteren Abschnitte.

**Anzeige**
- **Sprache** – Deutsch oder Englisch; „automatisch“ übernimmt die Sprache des Miniservers.
- **Farbschema** – Dunkel, Hell oder Pastell.
- **Kachelfarben** – farbige Kacheln (nach Kategorie) oder grau.
- **Bedienelemente** – Deckkraft der Knöpfe und Schieber auf den Kacheln (Symbole bleiben sichtbar).
- **Ausrichtung** – Bild drehen, wenn das Display anders montiert ist.
- **Passworteingabe (geschützte Bausteine)** – Ziffernblock oder volle Tastatur, wenn ein Baustein ein Passwort
  verlangt.

**Helligkeit und Bildschirm**
- **Helligkeit** und **Helligkeit Bildschirmschoner** mit den Schiebern.
- **Helligkeit kommt aus** – vom Display (Schieber) oder vom Miniserver über **Modbus TCP**.
- **Bildschirmschoner (große Uhr) nach** – Zeit ohne Berührung bis zur großen Uhr (oder „nie“).
- **Datum im Bildschirmschoner anzeigen**, **Heutige Termine im Bildschirmschoner zeigen** – ein/aus.
- **Display aus nach** – nach dieser Zeit wird der Bildschirm ganz dunkel; Berühren weckt ihn.

![Gerät, unterer Teil](img/display_settings_device2.png)

**Nachtmodus**
Im Nachtmodus wird alles dunkel und in einer warmen Farbe gezeichnet – angenehm im Schlafzimmer. Einstellbar sind
**Farbe**, **Farbhelligkeit** und **Helligkeit im Nachtmodus**; **Vorschau (10 s)** zeigt ihn kurz. Ein- und
ausgeschaltet wird er vom Miniserver (Modbus, Coil 1 – siehe [Modbus](05-modbus.md)), z. B. abends über eine
Schaltuhr.

**Klingel**
- **Ton** – Klingelton auswählen; eigene Töne (MP3/WAV) laden Sie im Config-Tool unter
  *Display → Wartung → Wecktöne (eigene MP3/WAV) …* hoch.
- **Lautstärke** mit dem Schieber, oder **Lautstärke kommt aus** Modbus TCP.
- **▶ Test** spielt den Ton.
- Läuten lässt der Miniserver über Modbus (Coil 0).

**Mikrofon** (bei Displays mit Mikrofon, für die Gegensprechanlage)
- **Mikrofon testen (5 s)** nimmt kurz auf und zeigt den Pegel, **Aufnahme abspielen** spielt sie ab.

## Zeit

![Zeit](img/display_settings_time.png)

- **Zeitzone** – **ändern** öffnet die Weltkarte: wischen, bis Ihre Zone markiert ist, dann eine Stadt wählen
  (**Weitere Orte dieser Zeitzone …**).
- **Sommer-/Winterzeit verwenden** – ein/aus; darunter steht, wann die nächste Umstellung ist.
- **Automatische Zeit (Internet)** – Uhrzeit aus dem Internet; **Jetzt synchronisieren** holt sie sofort.
- Ohne Internet: **Datum und Uhrzeit einstellen** von Hand. Ist ein Miniserver verbunden, übernimmt das Display
  dessen Uhrzeit („Uhrzeit vom Miniserver übernommen“).

## Zugang

![Zugang](img/display_settings_access.png)

**Miniserver**
- **Lokales Netz** (Adresse im Heimnetz) oder **Remote Connect** (über die Loxone Cloud, Seriennummer des
  Miniservers eintragen). Das Display merkt sich **beide** Zugänge: Ein Tipp auf den anderen Knopf füllt die
  gespeicherten Daten ein, **Testen und speichern** wechselt ohne erneute Passworteingabe.
- **IP-Adresse oder Name**, **Benutzer**, **Passwort** (leer = unverändert), **HTTPS** bei Bedarf.
- **Testen und speichern** prüft die Verbindung; oben steht „Verbindung: verbunden“.

Meist richten Sie das im Config-Tool ein ([Die erste Seite](03-erste-seite.md)); hier am Display geht es auch ohne PC.

**Display-Passwort**
Ändert das Passwort eines Benutzers des Displays (gilt auch für die SSH-Anmeldung): Benutzer wählen, aktuelles
Passwort, neues Passwort (mindestens 6 Zeichen) zweimal → **Passwort ändern**. Dieses Passwort fragt auch das
Config-Tool beim Verbinden ab, und geschützte Bausteine (z. B. ein geschütztes Nuki-Schloss) verlangen es.

## Info

Hier steht alles zum Gerät (kein Bild, weil es echte Netzwerkdaten zeigt):
- **Version**, **Seriennummer**, **Gerätename**, Hostname, IP- und MAC-Adresse.
- Miniserver-Verbindung, **Modbus TCP** mit Port und Zugriff („nur Miniserver“ oder „alle im Netz“).
- CPU, RAM, Speicher (Flash) mit Verschleiß, Verlauf der CPU-Last, **Letzter Hänger**.

Knöpfe – jeder muss zur Sicherheit **zweimal getippt** werden:
- **App-Neustart** – startet nur die Display-Anwendung neu (schnell).
- **Neustart** – startet das ganze Gerät neu.
- **Ausschalten** – fährt das Display herunter; einschalten durch Strom aus- und wieder einstecken.
- **Werksreset** – setzt das Display auf Auslieferungszustand: Konfiguration, Miniserver-Zugang, WLAN-Verbindungen
  und Einstellungen werden gelöscht, das Passwort wird wieder „admin“.
- **Linux-Desktop öffnen** (nur wenn vorhanden) – für Fachleute; zurück über das Symbol auf dem Desktop.

## Einstellungs-PIN

Damit niemand (z. B. Kinder) die Einstellungen ändert: Im Config-Tool Reiter **Einstellungen** → *Gerät* eine
**Einstellungs-PIN** vergeben und übertragen. Das Display fragt dann vor den Einstellungen danach. Am Display
selbst kann man die PIN nicht ändern.

## Startseite

Auf Wunsch kehrt das Display nach einer Zeit ohne Bedienung von selbst auf eine **Startseite** zurück – praktisch,
wenn das Display im Flur hängt und immer die wichtigste Seite zeigen soll.

![Startseite](img/display_home_page.png)

- Den **Tab** der gewünschten Seite etwas länger drücken (knapp 1 Sekunde). Ist eine Einstellungs-PIN vergeben,
  fragt das Display zuerst danach.
- **… als Startseite** einschalten. Ist der Tab gerade nach unten gescrollt, merkt sich das Display auch diese
  Stelle („ab dieser Stelle“) und scrollt beim Zurückkehren wieder dorthin.
- **Zurück nach** – Zeit ohne Berührung von 10 Sekunden bis 60 Minuten (Voreinstellung 30 Sekunden).
- Die Startseite trägt am Tab ein kleines Haus. Ausschalten: denselben Tab lange drücken und den Schalter
  ausschalten.

Beim Zurückkehren schließt das Display offene Fenster von Kacheln. Alarm, Wecker und Türsprechstelle bleiben
unberührt; sind gerade die Einstellungen offen, springt das Display nicht. Nach einem Neustart zeigt es gleich die
Startseite. Im Config-Tool steht dasselbe unter **Einstellungen** → *Display*: „Zur Startseite zurückkehren“,
Startseite und Zeit.

## Wecker

Ein Loxone-Wecker-Baustein als Kachel zeigt die nächste Weckzeit (oder eine große Uhr). Das Zahnrad öffnet die
Weckzeiten und den **Weckton** (eigene MP3/WAV über das Config-Tool: *Display → Wartung → Wecktöne (eigene MP3/WAV) …*).
Weckt der Miniserver nicht, klingelt das Display auf Wunsch selbst. Die nächste Weckzeit steht auch im
Bildschirmschoner.

Die meisten dieser Einstellungen lassen sich auch im Config-Tool im Reiter **Einstellungen** festlegen; sie werden
mit **Auf Display übertragen** gesendet.
