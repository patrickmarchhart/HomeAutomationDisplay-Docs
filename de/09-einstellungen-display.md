# 9. Einstellungen am Display

[← Übersicht](README.md) · [English](../en/09-display-settings.md)

*Dauer: nach Bedarf · Sie brauchen: nur das Display*

Die Einstellungen öffnen Sie mit dem **Zahnrad** oben rechts in der Statusleiste. Alternativ halten Sie die
Statusleiste 3 Sekunden gedrückt. Ist eine **Einstellungs-PIN** vergeben, fragt das Display zuerst danach (siehe
unten). Änderungen werden sofort gespeichert; **‹ Zurück** führt wieder zu den Kacheln.

| Reiter | Inhalt |
|---|---|
| [**Netzwerk**](#netzwerk) | WLAN-Netze suchen, verbinden, vergessen, verborgenes Netz; Zustand von WLAN und LAN, IP-Adresse automatisch oder fest |
| [**Anzeige**](#anzeige) | Helligkeit, Bildschirmschoner, Aussehen, Passworteingabe, Nachtmodus, Sprache |
| [**Ton**](#ton) | Klingel (Ton, Lautstärke), Mikrofon testen |
| [**Zeit**](#zeit) | Zeitzone, Sommerzeit, Uhrzeit automatisch oder von Hand |
| [**Zugang**](#zugang) | Verbindung zum Miniserver, Passwort des Displays |
| [**Info**](#info) | Version, Seriennummer, Systemwerte, Neustart, Werksreset |

## Netzwerk

![Netzwerk: WLAN-Netze](img/display_settings_network.png)

**Verfügbare Netzwerke** (ganz oben):
- **Suchen** zeigt die Funknetze in der Nähe mit Signalstärke („gesichert“ = mit Passwort, „verbunden“ = aktuelles
  Netz).
- Netz antippen → Passwort über die Bildschirmtastatur → **Verbinden**. Bei gespeicherten Netzen kann das
  Passwortfeld leer bleiben.
- **Vergessen** (im selben Fenster) löscht ein gespeichertes Netz.
- **Verborgenes Netzwerk hinzufügen …** für Netze, die ihren Namen nicht aussenden: Netzwerkname (SSID) und
  Passwort eintippen.

![Netzwerk: Zustand](img/display_settings_network2.png)

**Zustand** (nach oben wischen): Für **WLAN** und **LAN** stehen Verbindung, IP-Adresse, Gateway (Router), DNS und MAC-Adresse.
**IP-Einstellungen …** öffnet die Adresseinstellung:

- **Automatisch (DHCP)** – der Router vergibt die Adresse (Standard).
- **Statisch** – feste Adresse: IP-Adresse mit Präfix (z. B. `192.168.1.50/24`), Gateway und DNS-Server
  eintragen, **Speichern**.

> Achtung: Mit falschen Werten ist das Display danach im Netzwerk nicht mehr erreichbar. Zurückstellen können Sie
> es immer hier am Display (wieder **Automatisch (DHCP)**). Einfacher ist meist eine feste Adresse im Router.

Mehr dazu, auch zum LAN-Kabel: [Netzwerk einrichten](01-netzwerk.md).

## Anzeige

![Anzeige, oberer Teil](img/display_settings_display.png)

Dieser Reiter ist lang – nach oben wischen zeigt die weiteren Abschnitte.

**Helligkeit**
- **Helligkeit kommt aus** – **Einstellungen**: Sie stellen sie hier mit dem Schieber ein. **Miniserver**: der
  Miniserver gibt sie vor (z. B. abhängig vom Tageslicht), der Schieber ist dann gesperrt.
- **Helligkeit** – wie hell das Display im Betrieb ist.

**Bildschirmschoner**
Nach einer Zeit ohne Berührung zeigt das Display gedimmt eine große Uhr; eine Berührung holt die Kacheln zurück.
- **Helligkeit Bildschirmschoner** – wie hell die Uhr ist.
- **Bildschirmschoner (große Uhr) nach** – Zeit ohne Berührung, „nie“ schaltet ihn aus.
- **Datum im Bildschirmschoner anzeigen**, **Heutige Termine im Bildschirmschoner zeigen** – ein/aus (Termine aus
  dem [Kalender](08-wetter-kalender.md)).
- **Display aus nach** – danach wird der Bildschirm ganz dunkel; eine Berührung weckt ihn.

**Aussehen**
- **Farbschema** – **Dunkel** oder **Hell**.
- **Kachelfarben** – **Pastell** (Kacheln farbig nach Kategorie) oder **Aus (grau)**.
- **Bedienelemente** – Deckkraft der Knöpfe und Schieber auf den Kacheln; 100 % ist die Voreinstellung, Symbole
  bleiben immer sichtbar.
- **Ausrichtung** – Bild um 0°, 90°, 180° oder 270° drehen, wenn das Display anders montiert ist; das Display startet
  danach neu.

**Passworteingabe (geschützte Bausteine)**
Verlangt ein Baustein ein Passwort (z. B. ein geschütztes Tor), erscheint **Tastatur** oder **Ziffernblock**. Am
Ziffernblock wechselt „ABC“ zur Tastatur, falls das Passwort Buchstaben enthält.

![Anzeige, unterer Teil](img/display_settings_display2.png)

**Nachtmodus**
Im Nachtmodus wird alles dunkel und in einer warmen Farbe gezeichnet – angenehm im Schlafzimmer.
- **Farbe** – Farbton des Nachtmodus.
- **Farbhelligkeit** – wie kräftig die Farbe ist (links = dunkler).
- **Helligkeit im Nachtmodus** – Helligkeit des Bildschirms in der Nacht.
- **Vorschau (10 s)** – zeigt den Nachtmodus kurz.

Ein- und ausgeschaltet wird er vom Miniserver: Ausgang **Nachtmodus**, z. B. mit einer Schaltuhr (siehe
[Miniserver](05-modbus.md)).

**Sprache**
Steht hier nur zur Information. Eingestellt wird sie im Config-Tool unter **Ansicht → Sprache** – sie gilt für das
Config-Tool und alle Displays; „automatisch“ übernimmt die Sprache des Miniservers.

## Ton

![Ton](img/display_settings_sound.png)

**Klingel**
Läuten lässt sie der Miniserver: Ausgang **Klingel**, ein kurzer Impuls (siehe [Miniserver](05-modbus.md)).
- **Lautstärke kommt aus** – **Einstellungen** (Schieber) oder **Miniserver** (der Miniserver gibt sie vor).
- **Ton** – der Knopf zeigt den gewählten Klingelton; antippen klappt die Liste auf. Einen Ton antippen wählt und
  spielt ihn, die Liste klappt wieder zu. **▶ Test** spielt den Ton noch einmal.
- Eigene Töne (MP3/WAV) laden Sie im Config-Tool unter *Display → Wartung → Wecktöne (eigene MP3/WAV) …* hoch.

**Mikrofon** (bei Displays mit Mikrofon, für das Gegensprechen mit der Loxone Intercom)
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

Eine Seite mit zwei Karten; die Eingabefelder erscheinen erst, wenn Sie etwas ändern möchten.

**Miniserver**
- Die Karte zeigt den Zustand („verbunden“), die Adresse – **Lokales Netz** mit IP oder Name bzw. **Remote Connect**
  mit Seriennummer – und den Benutzer.

![Zugang – Miniserver ändern](img/display_settings_access2.png)

- **Ändern …** klappt das Formular auf: **Lokales Netz** (Adresse im Heimnetz) oder **Remote Connect** (über die
  Loxone Cloud), **IP-Adresse oder Name** bzw. Seriennummer, **HTTPS** bei Bedarf, **Benutzer**, **Passwort**
  (leer = unverändert).
- **Testen und speichern** prüft die Verbindung und speichert nur, wenn sie klappt; danach klappt das Formular zu
  und die Karte zeigt die neuen Daten. **Abbrechen** verwirft die Eingaben.
- Das Display merkt sich **beide** Zugänge: Ein Tipp auf den anderen Knopf füllt die gespeicherten Daten ein.
- Ist noch kein Miniserver eingetragen, ist das Formular gleich offen.

Meist richten Sie das im Config-Tool ein ([Die erste Seite](03-erste-seite.md)); hier am Display geht es auch ohne PC.
Bei einem anderen Miniserver richten Sie die Seiten im Config-Tool neu ein.

**Display-Passwort**
Mit diesem Passwort verbindet sich das Config-Tool mit dem Display, und geschützte Bausteine (z. B. ein geschütztes
Nuki-Schloss) fragen es ab. **Passwort ändern …** klappt das Formular auf: aktuelles Passwort, neues Passwort
(mindestens 8 Zeichen) zweimal → **Passwort ändern**.

Ohne Einstellungs-PIN kann jeder am Display diese Daten ändern – die PIN legen Sie im Config-Tool fest.

## Info

Hier steht alles zum Gerät (kein Bild, weil es echte Netzwerkdaten zeigt):
- **Version**, **Seriennummer**, **Gerätename**, Hostname, IP- und MAC-Adresse.
- Miniserver-Verbindung, **Netzwerk-Interkommunikation** mit Port und Zugriff („nur Miniserver“ oder „alle im Netz“).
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

## Display sperren und putzen

Damit beim Abwischen nichts schaltet, lässt sich das Display gegen Berührungen sperren.

| Von oben nach unten wischen | Gesperrt |
|---|---|
| ![Sperren](img/display_lock.png) | ![Putzmodus](img/display_lock_clean.png) |

1. Den Finger ganz oben in der **Statusleiste** ansetzen und nach unten wischen, etwa ein Drittel des Bildschirms.
2. Auswählen:
   - **Putzmodus (2 Minuten)** – endet von selbst, die Restzeit steht oben.
   - **Sperren bis zum Entsperren** – bleibt, bis Sie es aufheben.

**Entsperren:** mit *einem* Finger von ganz oben fast bis ganz nach unten wischen und mit **Entsperren** bestätigen. So
hebt ein Putztuch die Sperre nicht aus Versehen auf.

Wecker, Timer, Türklingel sowie Feuer-, Wasser- und Einbruchalarm erscheinen auch bei gesperrtem Display und lassen sich
bedienen. Nach einem Neustart ist das Display nicht gesperrt. Die Sperre schützt vor versehentlichen Berührungen, nicht vor
Personen – dafür gibt es die [Einstellungs-PIN](#einstellungs-pin) und das Visualisierungspasswort der Bausteine.

## Wecker

Ein Loxone-Wecker-Baustein als Kachel zeigt die nächste Weckzeit (oder eine große Uhr). Das Zahnrad öffnet die
Weckzeiten und den **Weckton** (eigene MP3/WAV über das Config-Tool: *Display → Wartung → Wecktöne (eigene MP3/WAV) …*).
Weckt der Miniserver nicht, klingelt das Display auf Wunsch selbst. Die nächste Weckzeit steht auch im
Bildschirmschoner.

Die meisten dieser Einstellungen lassen sich auch im Config-Tool im Reiter **Einstellungen** festlegen; sie werden
mit **Auf Display übertragen** gesendet.
