# 11. Sichern und Wiederherstellen

[← Übersicht](README.md) · [English](../en/11-backup-restore.md)

Gesichert wird in der **Geräteverwaltung** (Knopf neben der Lupe).

![Geräteverwaltung](img/tool_device_manager.png)

## Sichern

1. Display in der Liste auswählen.
2. **Sichern …** klicken und wählen:

![Sichern](img/tool_backup_choice.png)

- **Vollständiges Backup des Displays (empfohlen):** alles, was das Display braucht, auch Passwörter und Schlüssel
  (z. B. gekoppelte Nuki-Schlösser) und die [PLC](15-plc.md): Logik, gespeicherte Werte, geänderte Schaltzeiten,
  gekoppelte Displays und auf Wunsch die Statistik. Die Datei (`.hdbackup`) wird mit einem **selbst gewählten Passwort**
  verschlüsselt – ohne dieses Passwort lässt sie sich nicht mehr öffnen, also gut aufbewahren. Braucht eine
  Verbindung zum Display.
- **Nur Seiten und Einstellungen:** eine JSON-Datei ohne Passwörter – gut zum Weitergeben oder als Vorlage für ein
  zweites Display. Geht auch ohne Display.

## Wiederherstellen

1. Display auswählen, **Wiederherstellen …** klicken und die Datei wählen.
2. Das Tool erkennt selbst, ob es ein Backup oder eine JSON-Datei ist.
   - Backup: Passwort des Backups eingeben; das Display übernimmt alles und startet die App neu.
   - JSON: ersetzt die Konfiguration des gewählten Geräts im Tool; danach **Auf Display übertragen**.

## Display tauschen

1. Vom alten Display ein **vollständiges Backup** sichern.
2. Neues Display installieren und verbinden.
3. Beim neuen Display **Wiederherstellen …** mit diesem Backup.
