# 3. Miniserver verbinden und erste Seite

[← Übersicht](README.md) · [English](../en/03-first-page.md)

**Dauer:** 10 Minuten · **Sie brauchen:** ein verbundenes Display ([Schritt 2](02-geraeteverwaltung.md)), Zugang
zu Loxone Config.

## 1. Vorbereitung in Loxone Config

1. Einen **eigenen Benutzer** für das Display anlegen (z. B. `display`) und ihm nur die Bausteine erlauben, die das
   Display bedienen soll.
2. Diese Bausteine für die **Visualisierung** freigeben – sonst kennt das Display sie nicht.
3. In den Miniserver speichern.

## 2. Miniserver eintragen

![Hauptfenster](img/tool_main.png)

1. Im Config-Tool rechts den Reiter **Einstellungen** öffnen.
2. Adresse des Miniservers (IP oder Name), Benutzer und **Passwort** eintragen.
   Wichtig: das **Passwort** des Loxone-Benutzers, nicht sein Zugangscode für Tastatur/Code Touch.
3. **Auf Display übertragen** (grüner Knopf rechts oben).

*Das sehen Sie jetzt:* Nach wenigen Sekunden zeigt das Display oben rechts einen **grünen Punkt** – es ist mit dem
Miniserver verbunden. Ein roter Punkt oder ein roter Hinweis: Zugangsdaten prüfen
([Fehlerbehebung](12-fehlerbehebung.md)).

Den Miniserver kann man auch direkt am Display eintragen: Einstellungen → **Zugang** → Miniserver → **Ändern …** → „Testen und
speichern“.

## 3. Bausteine laden

**Vom Display laden** (Pfeil nach unten neben „Verbinden“). Jetzt steht links unter **Loxone Bausteine** alles, was
das Display bedienen kann – nach Raum oder Kategorie sortiert, mit Suchfeld.

## 4. Erste Kachel

1. Einen Baustein links anklicken und auf die Seite rechts **ziehen**.
2. Weitere Bausteine dazuziehen.
3. **Auf Display übertragen**.

![Seite am Display](img/display_page.png)

Fertig! Welche Bausteine es gibt und wie ihre Kacheln aussehen: [Unterstützte Bausteine](13-bausteine.md).
Seiten weiter gestalten: [Seiten gestalten](04-seiten-gestalten.md).

## Zum Abschluss

- Zeitzone prüfen: am Display Einstellungen → **Zeit**.
- Einstellungen am Display: **Zahnrad** oben rechts, siehe [Einstellungen am Display](09-einstellungen-display.md).
- Konfiguration sichern: [Sichern und Wiederherstellen](11-sichern-wiederherstellen.md).
