# 7. Shelly-Geräte einbinden

[← Übersicht](README.md) · [English](../en/07-shelly.md)

**Dauer:** 5–10 Minuten pro Gerät · **Sie brauchen:** ein verbundenes Display, das im **WLAN** oder LAN ist, und
das Shelly-Gerät in Bluetooth-Reichweite.

Shelly-Geräte haben **keine eigene Kachel**. Das Display liest und schaltet sie und gibt alles per **Modbus** an den
Miniserver weiter ([Modbus](05-modbus.md)). In Loxone Config verwenden Sie sie dann wie jeden anderen Eingang oder
Ausgang.

Es gibt drei Arten:

| Art | Beispiele | Wie das Display sie erreicht |
|---|---|---|
| **Shelly BLU** (Batterie) | Tür/Fenster, Bewegung, H&T (Temperatur/Feuchte), Taster, RC Button 4, Wall Switch 4, Distanz, TRV (Heizkörperthermostat), Wetterstation | **Bluetooth** – das Display hört mit, kein Koppeln nötig |
| **Shelly WLAN** | Plug M Gen3 (Steckdose mit Messung), Presence Gen4 (Präsenzmelder), Dimmer und RGBW (Gen3, Plus, Pro), Bulbs sowie alle anderen Relais-, Steckdosen- und Lichtgeräte ab Gen2 (z. B. Shelly 1PM Gen4, Plug S Gen4) | **WLAN** – einmal per Bluetooth ins WLAN des Displays gebracht |
| **Shelly Gen1** (ältere Geräte) | Dimmer 1/2, Shelly 1/1PM/1L/2.5, Plug/Plug S, RGBW2, Bulb, Duo, Vintage | **WLAN** – mit der Shelly-App eingerichtet, das Display findet sie im Netzwerk |

## Gerät suchen

1. Reiter **Geräte** → **Hinzufügen ▾ → Shelly Gerät …**
2. **Bluetooth-Suche starten**.
3. **Taste am Gerät drücken**, damit es sendet (BLU-Geräte senden sonst nur selten). Es erscheint in der Liste.

![Shelly hinzufügen](img/tool_shelly_add.png)

*Das sehen Sie jetzt:* Modell, Bluetooth-Adresse und Signalstärke; „verschlüsselt“ oder „WLAN einrichten“ dahinter.

## Shelly BLU (Sensoren und Taster)

1. Gerät auswählen, Namen vergeben (z. B. „Fenster Bad“).
2. **Verschlüsselt?** Dann den **Schlüssel** eintragen (32 Zeichen). Sie finden ihn in der Shelly-App bzw. der
   Shelly-BLE-Debug-App, wenn Sie die Verschlüsselung dort einschalten.
3. **OK** – fertig. Kein Koppeln, die Batterie wird nicht zusätzlich belastet.

Doppelklick auf das Gerät zeigt die Einstellungen mit den Miniserver-IOs (z. B. Fensterkontakt, Batterie, Helligkeit,
Drehwinkel):

![Shelly BLU Tür/Fenster](img/tool_shelly_sensor.png)

## Shelly WLAN (Steckdosen, Relais, Dimmer, RGBW, Bulbs, Presence Gen4)

### Neues Gerät – WLAN einrichten

1. Gerät mit „WLAN einrichten“ in der Liste wählen.
2. **WLAN einrichten** – das Display gibt dem Shelly per Bluetooth **das WLAN, in dem es selbst ist** (Name und
   Passwort; das Passwort sieht dabei niemand).
3. Warten, bis das Gerät im WLAN ist; das Tool zeigt die neue Adresse.
4. Empfohlen: **Feste Adresse** wählen, damit das Display das Gerät immer findet.
5. Ein **Passwort** für das Shelly-Gerät setzen (schützt es im WLAN), **Verbindung testen**, **OK**.

### Gerät ist schon im WLAN

Mit der Shelly-App eingerichtet? Dann **Im WLAN suchen** – das Display findet es im Netzwerk. Auswählen, Passwort
des Geräts eingeben (falls gesetzt), **OK**.

![Im WLAN suchen](img/tool_shelly_wifi_search.png)

*Das sehen Sie jetzt:* jedes gefundene Gerät einmal, mit seinem Namen aus der Shelly-App, dem Modell und der
Adresse; ältere Geräte mit dem Zusatz **(Gen1)**.

![Shelly-Steckdose](img/tool_shelly_plug.png)

Die Steckdose liefert u. a. Leistung, Spannung, Strom, Energie und Temperatur; der Ausgang **Relais** schaltet sie
vom Miniserver aus.

Geräte ohne eigenen Eintrag (z. B. neue Gen4-Modelle) werden ab Gen2 allgemein als Shelly-Gerät erkannt; ob ein
Gerät ein Relais schaltet oder Licht steuert, liest das Display aus dem Gerät selbst. Bei mehreren Relais wird das
erste geschaltet.

### Ältere Shelly-Geräte (Gen1)

Ältere Shelly-Geräte (erste Generation, z. B. **Dimmer 2**, **Shelly 1PM**, **Plug S**, **RGBW2**, **Duo**) haben
kein Bluetooth. Sie werden mit der Shelly-App ins WLAN gebracht und erscheinen dann bei **Im WLAN suchen** mit dem
Zusatz **(Gen1)**, z. B. „Dimmer 2 (Gen1)“. Auswählen, Passwort eingeben, falls am Gerät ein Login gesetzt ist
(Benutzer ist immer „admin“), **OK**.

- Dimmer, RGBW2 und Bulbs werden wie die neueren Lichtgeräte gesteuert (Helligkeit, Farbe, Farbtemperatur, Dimmzeit).
  Beim RGBW2 und beim Bulb zählt der Modus, der am Gerät eingestellt ist: Farbe oder Weiß (RGBW2: 4 Weiß-Kanäle).
- Beim Shelly 2.5 wird der erste Kanal geschaltet.
- **Das Display ist der Master:** Es kennt den Zustand aus seinen eigenen Befehlen. Schaltet oder dimmt jemand
  direkt am Gerät (Taster, Shelly-App), sieht das Display das erst beim nächsten Befehl oder spätestens nach einer
  Minute.

### Lichtgeräte vom Miniserver steuern

Für jedes Lichtgerät (Dimmer, RGB, RGBW, Tunable White, Bulbs; auch Gen1) legt **Modbus-Konfiguration speichern**
je Kanal zwei Aktoren im Miniserver-Programm an:

![Shelly-Dimmer mit Modbus-IOs](img/tool_shelly_light.png)

| Aktor | Wofür | Anschließen |
|---|---|---|
| **Dimmer Aktor** | einfaches Dimmen 0–100 % | Analogausgang einer Lichtsteuerung oder eines Dimmer-Bausteins. Den Ausgang auf **0–100 %** stellen, sonst kommt nur 0–10 an |
| **SMART Aktor** | Smart-Wert: Helligkeit, Farbe bzw. Farbtemperatur und **Überblendzeit** | über einen **Merker** an den Ausgang `AQ` der Lichtsteuerung (siehe unten) |

Den SMART-Aktor schließen Sie in Loxone Config so an:

1. Einen **Merker** anlegen und als Typ den passenden Smartaktor wählen:

   | Shelly-Gerät | Typ des Merkers |
   |---|---|
   | Dimmer (ein Kanal) | **Smartaktor Einzelkanal** |
   | Tunable White (CCT) | **Smartaktor Tunable White** |
   | RGBW | **Smartaktor RGBW** |
   | RGB | **Smartaktor RGBW** (der Weiß-Kanal bleibt ungenutzt) |

2. Den Merker in der Lichtsteuerung als Ausgang verwenden: Ausgang `AQ` der Lichtsteuerung → Merker.
3. Den Merker mit dem **SMART Aktor** des Shelly-Geräts verbinden und das Programm speichern.

Ohne Merker schickt der Miniserver nur Ein/Aus (0 oder 1). Der SMART-Aktor muss den Datentyp **64-Bit Double**
haben – das Config-Tool legt ihn so an. Die Überblendzeit kommt aus der Lichtsteuerung (z. B. 1 s beim Schalten,
0,2 s beim Dimmen) und wird an den Shelly weitergegeben. Die Hinweise stehen auch im Hinweistext des Aktors.

Bei der **Netzwerk-Interkommunikation** ist der SMART Aktor ein echter Smartaktor-Ausgang der Gegenstelle: den
Ausgang `AQ` der Lichtsteuerung direkt verbinden, ohne Merker ([Interkommunikation](05-modbus.md#netzwerk-interkommunikation)).

### Präsenzmelder (Presence Gen4)

Einrichtung wie die Steckdose. Danach legen Sie die **Zonen** (z. B. „Sofa“, „Esstisch“) direkt im Config-Tool
fest – die Shelly-App brauchen Sie dafür nicht.

1. Den Präsenzmelder in der Plug-in-Liste doppelklicken und **Zonen und Sensoreinstellungen …** wählen (oder
   Rechtsklick auf den Eintrag). Das Tool lädt die Zonen über das Display vom Sensor.

   ![Zonen des Präsenzmelders](img/tool_presence_zones.png)

   *Das sehen Sie jetzt:* links den Raum von oben, so wie Sie vom Raum auf den Sensor schauen (gelber Punkt oben,
   Raster 0,5 m, bis 8 m). Die Zonen sind farbige Rechtecke, **rote Punkte** sind Personen, die der Sensor gerade
   erkennt – live, jede Sekunde. So sehen Sie sofort, ob eine Zone richtig liegt.
2. **Zone hinzufügen** legt eine neue Zone an. Eine Zone **ziehen** verschiebt sie, eine **gelbe Ecke** ziehen
   ändert die Größe.
3. **Doppelklick** auf eine Zone (oder **Zone …**): Name, Farbe, **Zone aktiv**, **Anwesenheit nach** (wie lange
   jemand erkannt sein muss) und **Abwesenheit nach** (wie lange niemand da sein muss, bis die Zone als leer gilt).
   **Zone löschen** entfernt sie.
4. Rechts die Reiter für den Sensor selbst: **LED**, **Montage** (Höhe, **Neigung kalibrieren** – Sensor zuerst
   fest montieren und ruhig halten), **Erkennung**, **Feineinstellung** und **Helligkeit**.
5. **Übernehmen** schreibt Zonen und Einstellungen über das Display in den Sensor.

**Sichern und übertragen:** **Im Tool sichern** legt die Einstellungen des Sensors in der Konfiguration ab,
**Wiederherstellen …** schreibt sie zurück (z. B. nach einem Tausch). **Als Vorlage speichern …** und **Vorlage
anwenden …** übertragen Zonen und Einstellungen auf einen anderen Präsenzmelder.

Im Miniserver kommen die Hauptzone und bis zu 4 weitere Zonen als eigene Anwesenheits-Eingänge an (siehe *Modbus-IOs* in den Plug-in-Einstellungen).

## Danach

1. **Auf Display übertragen**.
2. **Modbus im Miniserver-Programm …** – siehe [Modbus](05-modbus.md).

## Probleme

| Problem | Lösung |
|---|---|
| BLU-Gerät erscheint nicht | Taste am Gerät drücken und erneut suchen; näher ans Display |
| Werte bleiben leer | Verschlüsselt? Schlüssel prüfen. |
| Steckdose „nicht erreichbar“ | Ist sie im WLAN (LED)? Feste Adresse richtig? Im Fenster **Verbindung testen** |
| Gen1-Gerät erscheint nicht bei **Im WLAN suchen** | Gen1-Geräte haben kein Bluetooth: zuerst mit der Shelly-App ins WLAN bringen; bei Login am Gerät Benutzer „admin“ und dessen Passwort |
| Licht geht nur ein/aus, keine Farbe oder Überblendung | SMART-Aktor über einen **Merker** vom passenden Smartaktor-Typ anschließen – siehe [Lichtgeräte](#lichtgeräte-vom-miniserver-steuern) |
| Helligkeit kommt nur bis 10 % an | Ausgang der Lichtsteuerung auf **0–100 %** stellen |
| „WLAN einrichten“ schlägt fehl | Das Display muss selbst im **WLAN** sein (nicht nur LAN), sonst kennt es kein WLAN-Passwort |
