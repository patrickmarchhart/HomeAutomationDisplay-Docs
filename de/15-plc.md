# 15. PLC – die eigene Steuerung im Display

[← Übersicht](README.md) · [English](../en/15-plc.md)

Das Display kann mehr als anzeigen: Mit der **PLC** (englisch für speicherprogrammierbare Steuerung) läuft Ihre
eigene Logik direkt im Display. Bewegungsmelder schalten das Licht, die Schaltuhr steuert die Heizung, die
Beschattung fährt nach dem Sonnenstand. Dafür ist kein Miniserver nötig.

Sie programmieren grafisch im Config-Tool. Bausteine aus der Palette ziehen Sie auf die Zeichenfläche und verbinden
sie mit Linien, wie in Loxone Config. Rund 170 Bausteine stehen bereit ([alle Bausteine](16-plc-bausteine.md)), von UND/ODER über Zeitglieder bis zur
Lichtsteuerung, Raumregelung, Alarmanlage und zum Energiemanager. Viele davon zeigt das Display auch gleich als
Kachel an, die man bedienen kann.

![PLC-Editor](img/plc_editor.png)

> **Mit oder ohne Miniserver:** Die PLC läuft allein oder neben einem Miniserver. Auf einer Seite können Kacheln
> des Miniservers und der PLC nebeneinander stehen. Das Display weiß selbst, wohin ein Fingertipp gehört.

## Inhalt
1. [Der Editor im Überblick](#1-der-editor-im-überblick)
2. [Bausteine einfügen und verbinden](#2-bausteine-einfügen-und-verbinden)
3. [Eingänge und Ausgänge](#3-eingänge-und-ausgänge)
4. [Einstellungen eines Bausteins – das Zahnrad](#4-einstellungen-eines-bausteins--das-zahnrad)
5. [Merker, Konstanten, Betriebsmodi und Feiertage](#5-merker-konstanten-betriebsmodi-und-feiertage)
6. [Seiten und eigene Logikblöcke](#6-seiten-und-eigene-logikblöcke)
7. [Testen in der Simulation](#7-testen-in-der-simulation)
8. [Übertragen und LiveView](#8-übertragen-und-liveview)
9. [Kacheln der PLC am Display](#9-kacheln-der-plc-am-display)
10. [Mehrere Displays, Sichern, frühere Versionen](#10-mehrere-displays-sichern-frühere-versionen)
11. [Beispiel: Flurlicht mit Bewegungsmelder und Schaltuhr](#11-beispiel-flurlicht-mit-bewegungsmelder-und-schaltuhr)
12. [Häufige Fragen](#12-häufige-fragen)

## 1. Der Editor im Überblick

Im Hauptfenster des Config-Tools öffnet der Tab **„PLC-Editor“** den Editor:

| Bereich | Wozu |
|---|---|
| **Palette** (links) | alle Bausteine nach Gruppen: Logik, Zeiten, Zähler, Berechnung, Regelung, Beleuchtung, Beschattung, Bedienung, Anzeige, Klima, Energie, Pool und Garten, Sicherheit, Zeitfunktionen, Text … Dazu Geräte, Merker, Konstanten, Betriebsmodi und virtuelle Ein-/Ausgänge |
| **Zeichenfläche** (Mitte) | hier bauen Sie die Logik; oben die Seiten als Tabs |
| **Eigenschaften** (rechts oben) | Name, Raum, Kategorie und Parameter des gewählten Bausteins, sonst die Einstellungen der Logik (Name, Zykluszeit, Ort) |
| **Ein- und Ausgänge** (rechts unten) | alle Eingänge und Ausgänge der Logik mit ihrem aktuellen Wert |
| **Werkzeugleiste** (oben) | Neu, Öffnen, Speichern, Rückgängig, Simulation, Auf das Display übertragen, Vom Display lesen, LiveView, Eingriffsprotokoll |

Fahren Sie mit der Maus über einen Baustein oder einen Anschluss: Ein Tooltip erklärt, was er tut.

## 2. Bausteine einfügen und verbinden

1. **Baustein aus der Palette** auf die Zeichenfläche ziehen.
2. Vom **Ausgang** (rechts am Baustein) eine Linie zu einem **Eingang** (links) ziehen.
3. Nicht verbundene Eingänge sind **Parameter**. Ihren Wert tragen Sie in den Eigenschaften ein, zum Beispiel die
   Zeit eines Treppenlichts.

Die Farbe eines Anschlusses zeigt seinen Typ: grün = Ein/Aus, orange = Zahl, blau = ganze Zahl, violett = Zeit.
Zahlen und Ein/Aus wandelt die PLC beim Verbinden selbst um, wie Loxone: Eine Zahl ungleich 0 ist „Ein“.

Mehrere Bausteine markieren Sie mit einem Rahmen, dann können Sie sie verschieben, kopieren (Strg+C/Strg+V) oder
löschen (Entf). Strg+Z macht jeden Schritt rückgängig.

## 3. Eingänge und Ausgänge

Die Logik braucht Werte von außen und schaltet etwas. Dafür gibt es:

- **Geräte** (Palette „Geräte“): alles, was das Display kennt. Shelly-Schalter, -Dimmer und -RGBW-Geräte,
  BLU-Sensoren und -Taster, Nuki, Modbus-Geräte und das Display selbst (Helligkeit, Nachtmodus, Klingel …). Jedes
  Gerät bringt seine Kanäle mit; ziehen Sie den Kanal auf die Zeichenfläche.
- **Ein- und Ausgänge der Logik**: frei benannte Werte, die Sie in der Simulation von Hand setzen können.
- **Virtuelle Ein-/Ausgänge** (HTTP und UDP): Andere Systeme senden Werte an das Display oder empfangen sie von
  ihm, zum Beispiel ein Wechselrichter, ein Skript oder ein zweites Haus.

> Ein Gerät, das die PLC schaltet, ist für Schreibzugriffe des Miniservers über Modbus gesperrt. So kämpfen nicht
> zwei Steuerungen um dasselbe Licht.

## 4. Einstellungen eines Bausteins – das Zahnrad

Bausteine mit eigenen Einstellungen zeigen oben rechts ein **Zahnrad**. Ein Klick öffnet das Einstellungsfenster,
etwa für die Lasten des Energiemanagers, die Fenster der Fensterüberwachung, die Zonen der Bewässerung oder die
Texte einer Statusanzeige. **OK** übernimmt die Änderung, **Abbrechen** verwirft sie.

![Einstellungsfenster des Energiemanagers](img/plc_settings.png)

Die **Lichtsteuerung** hat ein eigenes, großes Fenster: bis zu 18 Lichtkreise (Schalter, Dimmer, RGBW, Tunable
White), Stimmungen mit Farbrad und Vorschau, Automatik nach Bewegung und Betriebsmodus, Präsenzsimulation und
Tageslicht.

![Lichtsteuerung](img/plc_light.png)

## 5. Merker, Konstanten, Betriebsmodi und Feiertage

- **Merker** speichern einen Wert und machen ihn überall in der Logik verfügbar. Das erste Einfügen legt den Merker
  an, jedes weitere Einfügen setzt einen Verweis auf ihn.
- **Konstanten** sind feste Werte mit Namen, zum Beispiel „Komforttemperatur“. Ändern Sie die Konstante, ändert
  sich der Wert überall.
- **Betriebsmodi** gelten für das ganze Haus: Urlaub, Arbeitstag, Feiertag und eigene Modi wie „Party“ oder
  „Homeoffice“, mit Kalender. Die Feiertage für Deutschland oder Österreich sind schon eingetragen; eigene Tage
  kommen dazu. Schaltuhren nutzen an Feiertagen ihre Schaltzeiten für Feiertage.

![Betriebsmodi und Feiertage](img/plc_modes.png)

Jede Gruppe hat in der Palette ein **„+“**, mit dem Sie einen neuen Eintrag anlegen.

## 6. Seiten und eigene Logikblöcke

- **Seiten:** Mit „+“ neben den Tabs legen Sie Seiten an, etwa eine pro Raum. Eine Linie zu einer anderen Seite
  ziehen Sie über deren Tab: Nach kurzer Zeit wechselt die Seite, und Sie lassen die Linie dort los. Der Editor
  setzt dann ein Verbinderpaar.
- **Eigene Logikblöcke:** Markieren Sie mehrere Bausteine und wählen Sie „Als Logikbaustein zusammenfassen“ (Strg+G, auch per Rechtsklick).
  Der neue Block erscheint in der Palette unter „Eigene Bausteine“ und lässt sich beliebig oft einsetzen. Ein
  Doppelklick öffnet ihn; eine Änderung gilt für alle Exemplare. Logikblöcke lassen sich exportieren und in einer
  anderen Logik wieder importieren.

## 7. Testen in der Simulation

**Simulation** startet die Logik auf Ihrem PC, ganz ohne Display. Eingänge schalten Sie in der Liste rechts per
Häkchen oder Zahl. Jede Linie zeigt ihren Wert, aktive Ein/Aus-Linien sind kräftig grün. Mit „1 ×“ daneben lassen
Sie die Zeit schneller laufen, etwa um eine Schaltuhr oder ein Treppenlicht zu testen.

![Simulation](img/plc_simulation.png)

Während der Simulation ist die Logik gesperrt. Ein zweiter Klick auf **Simulation** beendet sie.

## 8. Übertragen und LiveView

1. Display oben im Config-Tool wählen.
2. **„Auf das Display übertragen“**: Der Editor prüft die Logik und schickt sie an das Display. Dort läuft sie sofort
   und auch nach einem Neustart weiter, ganz ohne PC.
3. **LiveView** zeigt die Werte der laufenden Logik im Display, wie die Simulation. Sie können eingreifen:
   - **Forcen** hält einen Eingang oder Ausgang fest, bis Sie das wieder aufheben.
   - **Einmalig setzen** wirkt genau einen Zyklus.
   - **Parameter** ändern Sie, während die Logik läuft.

   Alle aktiven Eingriffe stehen unten rechts und lassen sich mit einem Klick aufheben.
4. Das **Eingriffsprotokoll** zeigt, wer wann was geändert hat (PC und Benutzer).

„Vom Display lesen“ holt die Logik, die gerade im Display läuft, in den Editor.

> Es kann immer nur **ein** Config-Tool mit der PLC verbunden sein. Für reines Zuschauen gibt es einen eigenen
> Zugang (Menü PLC → „Beobachter-Zugang …“).

## 9. Kacheln der PLC am Display

Viele Bausteine haben eine **Kachel**: Schalter, Dimmer, Lichtsteuerung, Beschattung, Tor, Schaltuhr, Raumregelung,
Sauna, Pool, Alarmanlage, Wecker, Energiemanager, PV-Vorhersage und viele mehr. Sie sehen genauso aus und bedienen
sich genauso wie die Kacheln der Miniserver-Bausteine ([Liste mit Bildern](13-bausteine.md)).

1. Im Zahnrad-Fenster des Bausteins **„Am Display anzeigen“** ankreuzen, dazu Raum und Kategorie wählen.
2. Im Tab **„Visualisierung“** steht der Baustein in der Bausteinliste unter **„PLC“**.
3. Ziehen Sie ihn auf eine Seite und übertragen Sie die Seiten wie gewohnt ([Seiten gestalten](04-seiten-gestalten.md)).

Räume und Kategorien verwalten Sie im Editor mit „Räume …“ und „Kategorien …“. „Tabs je Raum“ legt auf einen
Klick eine Seite pro Raum an.

## 10. Mehrere Displays, Sichern, frühere Versionen

- **Mehrere Displays:** Ein Display ist der **Master**: Dort läuft die Logik mit allen Geräten. Weitere Displays
  koppeln Sie im Menü PLC → „Displays koppeln …“. Sie zeigen und bedienen die Kacheln des Masters und stellen der
  Logik ihr eigenes Display zur Verfügung (Helligkeit, Nachtmodus, Klingel …). Die Verbindung ist verschlüsselt.
- **Sichern:** Das Backup des Displays (Geräteverwaltung → **Sichern …** → vollständiges Backup) enthält die Logik, die gespeicherten
  Werte, geänderte Schaltzeiten und auf Wunsch die Statistik ([Sichern und Wiederherstellen](11-sichern-wiederherstellen.md)).
- **Frühere Versionen:** Jede übertragene Logik hebt das Config-Tool auf, die letzten zehn je Display. Menü PLC →
  „Frühere Versionen …“ öffnet eine davon im Editor.
- **Gespeicherte Werte:** Zustände wie Schalter, Helligkeit, Position der Beschattung, Zählerstände oder
  Betriebsstunden bleiben über einen Neustart oder Stromausfall erhalten.

## 11. Beispiel: Flurlicht mit Bewegungsmelder und Schaltuhr

Ziel: Nachts schaltet der Bewegungsmelder das Flurlicht für 3 Minuten ein, der Taster jederzeit.

1. Aus „Geräte“ den Kanal des **Bewegungsmelders** (z. B. Shelly BLU Motion) und des **Tasters** auf die
   Zeichenfläche ziehen. Den Schaltkanal der **Lampe** als Ausgang daneben setzen.
2. Aus „Bedienung“ die **Schaltuhr** einfügen. Die Schaltzeiten stellen Sie später am Display ein, zum Beispiel
   täglich 22:00 bis 6:00.
3. Aus „Logik“ ein **UND** einfügen: Bewegungsmelder an IN1, Ausgang Q der Schaltuhr an IN2.
4. Aus „Beleuchtung“ den **Treppenlichtschalter** einfügen: UND an TRG, Taster an ON, Q an die Lampe. Den
   Parameter T auf 3 min stellen.
5. **Simulation** starten, Bewegungsmelder und Schaltuhr anhaken: Das Licht geht an und nach 3 Minuten aus.
6. **Auf das Display übertragen**. Fertig.

Mit „Am Display anzeigen“ beim Treppenlichtschalter und bei der Schaltuhr bekommen Sie beide als Kachel: Licht von
Hand schalten und die Nachtzeiten direkt am Display ändern.

## 12. Häufige Fragen

**Brauche ich einen Miniserver?** Nein. Die PLC läuft allein. Mit einem Miniserver arbeiten beide nebeneinander.

**Was passiert bei einem Stromausfall?** Das Display startet neu, die Logik läuft mit den gespeicherten Werten
weiter. Schaltuhren schalten erst, wenn die Uhrzeit wieder stimmt.

**Läuft die Logik, wenn der PC aus ist?** Ja. Der PC wird nur zum Programmieren gebraucht.

**Wie schnell ist die PLC?** Die Logik läuft im festen Takt, normal alle 50 ms (einstellbar 10 bis 500 ms).

**Verhalten sich die Bausteine wie bei Loxone?** Die Bausteine folgen der öffentlichen Beschreibung von Loxone. Nur
die Datenquellen aus dem Internet sind eigene: aWATTar für Spotpreise, Open-Meteo für Wetter und PV-Vorhersage, Ihr
eigener Mailserver für E-Mails.

**Die Logik wird nicht übertragen.** Der Editor zeigt die Ursache, zum Beispiel einen offenen Eingang ohne Quelle,
eine Schleife oder ein anderes Config-Tool, das gerade verbunden ist. Mehr in der
[Fehlerbehebung](12-fehlerbehebung.md#plc).
