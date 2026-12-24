# 10. Software-Update

[← Übersicht](README.md) · [English](../en/10-software-update.md)

Das Config-Tool enthält immer das passende Update-Paket für die Displays. Eine neue Version des Tools bringt also
auch die neue Display-Software mit.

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
