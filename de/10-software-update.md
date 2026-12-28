# 10. Software-Update

[← Übersicht](README.md) · [English](../en/10-software-update.md)

Das Config-Tool enthält immer das passende Update-Paket für die Displays. Eine neue Version des Tools bringt also
auch die neue Display-Software mit.

**Reihenfolge:** zuerst das Config-Tool, danach die Displays.

## Config-Tool aktualisieren

![Update des Config-Tools](img/tool_self_update.png)

Das Tool sucht beim Start höchstens einmal am Tag nach einer neuen Version. Gibt es eine, zeigt es die
Neuerungen aller Versionen seit Ihrer installierten an.
Installiert wird nur, wenn Sie zustimmen:

- **Jetzt aktualisieren**: Das Tool lädt die neue Version herunter, prüft sie, schließt sich und startet neu. Ihre
  Displays, Seiten und Einstellungen bleiben erhalten.
- **Später**: Das Tool fragt an einem der nächsten Tage wieder.
- **Diese Version überspringen**: Das Tool meldet sich erst bei der nächsten Version.

Selbst nachsehen können Sie jederzeit mit **Hilfe → Nach Updates suchen …**. Die automatische Suche schalten Sie im
selben Menü mit **Beim Start nach Updates suchen** aus. Ohne Internet arbeitet das Tool ganz normal weiter.

Versionen vor 0.125 können sich noch nicht selbst aktualisieren. Laden Sie die neue Version einmal von der
[Download-Seite](../../../releases/tag/aktuell) und ersetzen Sie damit die alte Datei.

## Ein Display aktualisieren

1. Display oben auswählen und **Verbinden**.
2. Ist das Paket im Tool neuer, fragt das Tool selbst: **Jetzt aktualisieren**.
3. Sonst: Menü **Display → Software-Update …** → **Version prüfen** → **Software aktualisieren (x → y)**.
4. Das Display zeigt „Update wird installiert“. Nach 1–5 Minuten startet es mit der neuen Version neu und das Tool
   meldet „Update erfolgreich“.

## Alle Displays auf einmal

![Geräteverwaltung](img/tool_device_manager.png)

1. **Geräteverwaltung** öffnen (Knopf neben der Lupe).
2. Die Spalte **Version** zeigt, welche Displays älter sind (rot).
3. **Alle aktualisieren …** listet alle erreichbaren, älteren Displays. Die gewünschten anhaken – sie werden
   nacheinander aktualisiert. Ein Fehler bei einem Display hält die anderen nicht auf.
   Haben Sie unter **Display → Software-Update** eine eigene Update-Datei (.upd) gewählt, nutzt **Alle
   aktualisieren …** diese Datei (bis zum Schließen des Tools); die Rückfrage nennt Datei und Version.

Hinweise:
- Während des Updates das Display nicht ausschalten.
- Ist die Version gleich oder älter, fragt das Tool vorher (Neuinstallation bzw. Rückkehr zu einer älteren
  Version).
- Die installierte Version steht am Display unter Einstellungen → **Info**.
- Das Update bringt auch die [PLC](15-plc.md) mit. Ihre Logik und die gespeicherten Werte bleiben erhalten; startet die
  neue PLC nicht, kehrt das Display von selbst zur vorigen zurück.
