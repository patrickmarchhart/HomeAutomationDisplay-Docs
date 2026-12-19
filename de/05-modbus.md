# 5. Modbus – Display und Plug-ins im Miniserver nutzen

[← Übersicht](README.md) · [English](../en/05-modbus.md)

**Dauer:** 15 Minuten · **Sie brauchen:** ein verbundenes Display mit **fester IP-Adresse**
([Netzwerk](01-netzwerk.md)), Loxone Config und einen Miniserver-Benutzer mit Administratorrechten.

## Was ist Modbus – in einem Satz

Über **Modbus TCP** fragt der Miniserver regelmäßig Werte beim Display ab (z. B. „Fenster Bad offen?“,
„Leistung der Steckdose“) und schaltet Dinge am Display (z. B. „Klingel abspielen“, „Steckdose ein“). Das Display ist
dabei ein **Modbus-Server**, der Miniserver holt sich die Werte.

Damit werden alle Geräte, die am Display hängen (Nuki, Shelly, Kalender), im Miniserver **ganz normale Ein- und
Ausgänge** – Sie verwenden sie in Loxone Config wie jeden anderen Eingang.

## Was das Display selbst anbietet (Adressen 0–9)

| Art | Adresse | Funktion |
|---|---|---|
| Ausgang (Coil) | 0 | **Klingel** – ein kurzer Impuls spielt den Klingelton |
| Ausgang (Coil) | 1 | **Nachtmodus** ein/aus |
| Ausgang (Coil) | 2 | **Display aktiv** – 0 = Bildschirm schwarz (z. B. bei Abwesenheit) |
| Wert (Register) | 0 | **Helligkeit** 0–100 % (wenn am Display „Helligkeit kommt aus: Modbus TCP“) |
| Wert (Register) | 1 | **Lautstärke der Klingel** 0–100 % |

## Plug-ins (ab Adresse 10)

Jedes Plug-in-Gerät mit Modbus bekommt beim Hinzufügen einen **festen Adressbereich** (reine Anzeigen wie
Abfahrten oder die Wettervorhersage ohne Pollen haben keinen). Ein späteres Gerät verschiebt nie die
Adressen der anderen. MQTT-Geräte (Zigbee2MQTT, Tasmota …) funktionieren genauso – siehe [MQTT](14-mqtt.md). In den **Geräteeinstellungen** (Doppelklick auf das Plug-in) sehen Sie rechts die
**Modbus-IOs**:

![Modbus-IOs einer Shelly-Steckdose](img/tool_shelly_plug.png)

| Spalte | Bedeutung |
|---|---|
| Verwenden | Haken = dieser Wert kommt in den Miniserver |
| Name | Doppelklick: eigener Name (erscheint so in Loxone Config) |
| Typ | **Coil (Befehl)** = der Miniserver schaltet · **Register** = der Miniserver liest einen Wert |
| Adresse | die Modbus-Adresse |
| Abfrage (s) | wie oft der Miniserver nachfragt |
| Live-Wert | der aktuelle Wert, wenn das Tool mit dem Display verbunden ist |

Links stellen Sie **Raum** und **Kategorie** ein; so landen die Eingänge im Miniserver gleich im richtigen Raum.
Mit „Neue Werte sofort an den Miniserver senden“ kommen Änderungen (z. B. Fenster geht auf) ohne Wartezeit an.

Alle Adressen auf einen Blick: Rechtsklick auf ein Plug-in → **Modbus-Übersicht …**

![Modbus-Übersicht](img/tool_modbus_overview.png)

## In den Miniserver übertragen – automatisch

Das Config-Tool kann die Modbus-Ein- und -Ausgänge **direkt ins Programm des Miniservers schreiben**. Sie müssen
nichts von Hand anlegen.

1. Zuerst alle Plug-ins einrichten und **Auf Display übertragen**.
2. In **Loxone Config die Verbindung zum Miniserver trennen** (wichtig – sonst überschreibt Loxone Config beim
   nächsten Speichern die Änderung).
3. Im Config-Tool Menü **Miniserver → Modbus im Miniserver-Programm …**
4. Benutzer und Passwort eines Miniserver-**Administrators** eingeben (wird nicht gespeichert).
5. Das Tool lädt das Programm (nur lesen) und zeigt, was es tun würde, z. B.:
   - „Neuer Modbus Server … mit 14 IOs“ (beim ersten Mal)
   - „IOs zum bestehenden Modbus Server hinzufügen“, „nicht mehr verwendete IOs entfernen“
   - IOs, die im Programm schon **verbunden** sind, werden **nie** gelöscht.
6. Name und **Adresse** des Modbus-Servers prüfen: DNS-Name oder IP des Displays und Port 502.
7. Haken bei **Loxone Config ist nicht mit dem Miniserver verbunden** setzen.
8. Haken bei **Miniserver danach neu starten** lassen (das neue Programm gilt erst nach dem Neustart).
9. **In den Miniserver übertragen …** – der Miniserver startet das Programm neu (ca. 1 Minute).

Vorher legt das Tool eine **Sicherung** des alten Programms an – am Miniserver und auf dem PC. Mit
**Sicherung wiederherstellen …** kommen Sie jederzeit zurück.

### Danach in Loxone Config

1. Mit dem Miniserver verbinden und **das Projekt vom Miniserver laden** (nicht die alte Datei vom PC öffnen!).
2. Unter *Peripherie → Modbus Server* finden Sie „Display …“ und darunter ein Gerät pro Plug-in, z. B.
   „Fenster Bad“ mit seinen Eingängen.
3. Die Eingänge wie gewohnt verwenden, z. B. „Fenster Bad – Fenster“ an die Fensterüberwachung.
4. Speichern.

Kommt später ein Plug-in dazu: einrichten, übertragen und die Schritte oben wiederholen – nur das Neue wird ergänzt.

## Alternative: Vorlage von Hand importieren

Menü **Display → Wartung → Loxone-Vorlage (Modbus TCP) erstellen …** speichert eine Vorlagen-Datei. In Loxone Config
importieren Sie sie als Modbus-Server-Vorlage. Das ist der klassische Weg; Raum und Kategorie müssen Sie dann selbst
setzen.

## Wenn es nicht klappt

| Problem | Lösung |
|---|---|
| Miniserver liest keine Werte | Hat das Display eine feste IP? Stimmt die Adresse des Modbus-Servers in Loxone Config? Port 502? |
| Wert bleibt 0 | Ist der Haken „Verwenden“ gesetzt und ans Display übertragen? Ist das Gerät online (Live-Wert)? |
| „Das Programm konnte nicht geändert werden“ | Meist war Loxone Config noch verbunden oder hat gespeichert – trennen und erneut versuchen |
| Nach der Übertragung fehlen IOs in Loxone Config | Projekt **vom Miniserver** laden, nicht die Datei vom PC |
