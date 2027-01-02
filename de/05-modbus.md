# 5. Netzwerk-Interkommunikation – Display und Geräte im Miniserver nutzen

[← Übersicht](README.md) · [English](../en/05-modbus.md)

**Dauer:** 15 Minuten · **Sie brauchen:** ein verbundenes Display mit **fester IP-Adresse**
([Netzwerk](01-netzwerk.md)), Loxone Config und einen Miniserver-Benutzer mit Administratorrechten.

## So funktioniert es

Display und Miniserver schicken sich ihre Werte gegenseitig über die **Netzwerk-Interkommunikation** von Loxone zu
(UDP, Port 61263). Damit werden alle Geräte am Display (Nuki, Shelly, Kalender …) im Miniserver **ganz normale Ein- und
Ausgänge**. Sie verwenden sie in Loxone Config wie jeden anderen Eingang, z. B. „Fenster Bad offen?“ in der
Fensterüberwachung oder „Steckdose ein“ an einem Taster.

Das Display ist eine **Gegenstelle** des Miniservers, und jedes Gerät daran ebenso – jeweils mit eigener ID:

| Gegenstelle | ID | Beispiel |
|---|---|---|
| Display | **Display-ID** = die letzten 4 Zeichen der Seriennummer | `1234` |
| Gerät oder Plug-in | Display-ID + Kennung des Geräts (in den Geräteeinstellungen) | `1234W1` |

So können mehrere Displays an einem Miniserver hängen. Die Gegenstellen heißen in Loxone Config
**„Gerätename - Raum“**, z. B. „Steckdose - Wohnküche“.

> Bis Version 0.134 gab es als zweiten Weg Modbus TCP. Ab 0.135.0 spricht das Display nur noch über die
> Netzwerk-Interkommunikation mit dem Miniserver. Das Plug-in **Modbus** für andere Geräte (TCP/RTU) gibt es weiter.

## Was das Display selbst anbietet

| Paket-ID | Art | Funktion |
|---|---|---|
| c0 | Ausgang (digital) | **Klingel** (steigende Flanke) |
| c1 | Ausgang (digital) | **Nachtmodus** ein/aus |
| c2 | Ausgang (digital) | **Display aktiv** (1 aktiv, 0 = Bildschirm schwarz, z. B. bei Abwesenheit) |
| r0 | Ausgang (analog) | **Helligkeit** 0–100 % (wenn am Display „Helligkeit kommt vom: Miniserver“) |
| r1 | Ausgang (analog) | **Lautstärke der Klingel** 0–100 % |

## Die IOs der Geräte

In den **Geräteeinstellungen** (Doppelklick auf das Gerät im Reiter **Geräte** bzw. das Plug-in im Reiter
**Plug-ins**) sehen Sie rechts die **Miniserver-IOs**. MQTT-Geräte (Zigbee2MQTT, Tasmota …) funktionieren genauso –
siehe [MQTT](14-mqtt.md).

![Miniserver-IOs einer Shelly-Steckdose](img/tool_shelly_plug.png)

| Spalte | Bedeutung |
|---|---|
| Verwenden | Haken = dieser Wert kommt in den Miniserver |
| Name | Doppelklick: eigener Name (erscheint so in Loxone Config) |
| Typ | **Befehl** = der Miniserver schaltet · **Wert** = der Miniserver bekommt einen Wert |
| Paket-ID | die Paket-ID des IOs in der Gegenstelle |
| Live-Wert | der aktuelle Wert, wenn das Tool mit dem Display verbunden ist |

Links stellen Sie **Raum** und **Kategorie** ein; so landen die Eingänge im Miniserver gleich im richtigen Raum.

Alle IOs auf einen Blick: Rechtsklick auf ein Gerät oder Plug-in → **Übersicht der Miniserver-IOs …**

![Übersicht der Miniserver-IOs](img/tool_modbus_overview.png)

## In den Miniserver übertragen – automatisch

Das Config-Tool schreibt die Gegenstellen mit ihren Ein- und Ausgängen **direkt ins Programm des Miniservers**. Sie
müssen nichts von Hand anlegen.

1. Zuerst alle Plug-ins einrichten und **Auf Display übertragen**.
2. In **Loxone Config die Verbindung zum Miniserver trennen** (wichtig – sonst überschreibt Loxone Config beim
   nächsten Speichern die Änderung).
3. Im Config-Tool Menü **Miniserver → Display im Miniserver-Programm (Netzwerk-Interkommunikation) …**
4. Benutzer und Passwort eines Miniserver-**Administrators** eingeben (wird nicht gespeichert).
5. Das Tool lädt das Programm (nur lesen) und zeigt, was es tun würde, z. B.:
   - „Neue Gegenstellen: …“ (beim ersten Mal) und „… IOs hinzufügen“
   - „IOs anpassen“: Name, Typ, Raum und Kategorie, die Sie im Config-Tool geändert haben, werden nachgezogen – auch
     zurück auf „nicht zugeordnet“.
   - IOs, deren Haken Sie entfernt haben, werden gelöscht. IOs, die im Programm schon **verbunden** sind, werden
     **nie** gelöscht – das Tool nennt sie, Sie entfernen sie bei Bedarf selbst in Loxone Config.
6. Die **Adresse** prüfen: IP (oder DNS-Name) des Displays.
7. Haken bei **Loxone Config ist nicht mit dem Miniserver verbunden** setzen.
8. Haken bei **Miniserver danach neu starten** lassen (das neue Programm gilt erst nach dem Neustart).
9. **In den Miniserver übertragen …** – der Miniserver startet das Programm neu (ca. 1 Minute).

Vorher legt das Tool eine **Sicherung** des alten Programms an – am Miniserver und auf dem PC. Mit
**Sicherung wiederherstellen …** kommen Sie jederzeit zurück.

### Danach in Loxone Config

1. Mit dem Miniserver verbinden und **das Projekt vom Miniserver laden** (nicht die alte Datei vom PC öffnen!).
2. Unter *Peripherie → Netzwerk-Interkommunikation* finden Sie das Display und darunter eine Gegenstelle pro Gerät,
   z. B. „Fenster - Bad“ mit seinen Eingängen.
3. Die Eingänge wie gewohnt verwenden, z. B. „Fenster“ an die Fensterüberwachung.
4. Speichern.

Kommt später ein Gerät dazu: einrichten, übertragen und die Schritte oben wiederholen – nur das Neue wird ergänzt.

## Verschlüsselung

Die Gegenstellen können **verschlüsselt** sprechen, wie zwischen zwei Miniservern. Ob eine Gegenstelle verschlüsselt
ist, legen Sie in **Loxone Config** fest – das Display erkennt es selbst. Im Config-Tool schalten Sie die
Verschlüsselung ein und geben das Kennwort ein.

1. In **Loxone Config** bei jeder Gegenstelle, die verschlüsselt sein soll, **Verschlüsselung** einschalten und ein
   Kennwort eintragen. Ins Miniserver-Programm speichern.
2. Im Config-Tool unter **Einstellungen → Miniserver-Verbindung** **Verschlüsselt** anhaken und bei **Kennwort
   Verschlüsselung** dasselbe Kennwort eingeben. Es gilt für das Display und alle Geräte ohne eigenes Kennwort.
3. **Eigenes Kennwort pro Gerät** (optional): in den **Geräteeinstellungen** des Geräts bei **Kennwort
   Verschlüsselung**. Leer bedeutet: das Kennwort des Displays. Mit dem Haken **Verschlüsselt** in den
   Geräteeinstellungen lässt sich ein einzelnes Gerät unverschlüsselt betreiben (Haken aus), während das Display
   verschlüsselt.
4. **Auf Display übertragen.** Die Kennwörter bleiben auf dem Display. Ein gespeichertes Kennwort zeigt das Tool nur
   verdeckt als ●●●●●●●● an; zum Ändern einfach ein neues eintippen, **Löschen** entfernt es.
5. Einmal **Display im Miniserver-Programm …** aufrufen. Das Tool zeigt, welche Gegenstellen verschlüsselt sind. Die
   Verschlüsselung und die Kennwörter der Gegenstellen in Loxone Config bleiben dabei unverändert.

**Umschalten:** Verschlüsselung in Loxone Config bei einer Gegenstelle aus- oder einschalten und speichern – das
Display folgt von selbst. Ohne den Haken **Verschlüsselt** spricht das Display mit allen Gegenstellen unverschlüsselt;
das Kennwort bleibt gespeichert.

Gut zu wissen:

- Unverschlüsselte Gegenstellen laufen daneben normal weiter – Sie können einzelne Geräte verschlüsseln.
- Display und Miniserver zählen pro Gegenstelle einen gemeinsamen Zähler mit. Geht ein Paket verloren, gleichen sie
  sich in etwa einer Sekunde neu ab; das Display schickt dann seine Werte gleich noch einmal.
- Ein falsches Kennwort meldet der Miniserver im Systemstatus, das Display in seinem Log („encrypted packet not
  readable“).

## Gut zu wissen

- Der Miniserver braucht unter *Netzwerk-Interkommunikation* eine **eigene ID**. Ist keine gesetzt, trägt das
  Config-Tool beim Übertragen eine ein.
- Lichtgeräte von Shelly bekommen echte **Smartaktor-Ausgänge** (RGBW, Einzelkanal, Tunable White). Sie verbinden
  den Ausgang `AQ` der Lichtsteuerung direkt damit – ein Merker ist hier nicht nötig.
- Der Miniserver schickt geänderte Werte sofort und wiederholt sie jede Minute. Das Display meldet sich alle paar
  Minuten; der Online-Status jeder Gegenstelle zeigt, ob es erreichbar ist.
- Die Datenmenge ist gering: Ein Paket hat unter 100 Byte. Ein Display mit rund 15 Geräten (darunter eine
  Wetterstation) kam in einer Messung auf etwa 0,5 Pakete pro Sekunde, also rund 4 MB am Tag in beide Richtungen.
  Den größten Teil machen sich ständig ändernde Werte wie Wind und Helligkeit und die minütliche Wiederholung des
  Miniservers aus. Die Wiederholung lässt sich in Loxone Config pro Ausgang ändern.

## Wenn es nicht klappt

| Problem | Lösung |
|---|---|
| Keine Werte | Hat der Miniserver eine eigene ID? Stimmt die Adresse der Gegenstelle (feste IP des Displays)? |
| Verschlüsselte Gegenstelle: keine Werte | Gleiches Kennwort in Loxone Config und im Config-Tool (beim Display oder beim Gerät)? Übertragen? |
| Wert bleibt 0 | Ist der Haken „Verwenden“ gesetzt und ans Display übertragen? Ist das Gerät online (Live-Wert)? |
| „Das Programm konnte nicht geändert werden“ | Meist war Loxone Config noch verbunden oder hat gespeichert – trennen und erneut versuchen |
| Nach der Übertragung fehlen IOs in Loxone Config | Projekt **vom Miniserver** laden, nicht die Datei vom PC |
