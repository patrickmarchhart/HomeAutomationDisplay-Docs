# 1. Display ins Netzwerk bringen

[← Übersicht](README.md) · [English](../en/01-network.md)

**Dauer:** 5 Minuten · **Sie brauchen:** das Display mit Netzteil, ein Netzwerkkabel **oder** Name und Passwort
Ihres WLANs.

Das Display muss im **selben Netzwerk** sein wie Ihr PC und Ihr Miniserver. Erst dann findet das Config-Tool es und
erst dann kann es mit dem Miniserver sprechen. Darum ist das der erste Schritt.

## 1. Display einschalten

Nach dem Einschalten startet die App von selbst (das dauert etwa eine Minute). Ein neues Display zeigt:

![Startbildschirm eines neuen Displays](img/display_start.png)

*Das sehen Sie jetzt:* „Noch nicht eingerichtet“ und darunter die **Adresse dieses Displays** (IP-Adresse). Steht
dort „keine Netzwerkverbindung“, ist das Display noch nicht im Netzwerk.

## 2a. Mit Kabel (LAN) – am einfachsten

1. Netzwerkkabel am Display und am Router (oder an einem Switch) anstecken.
2. Einige Sekunden warten. Die Adresse erscheint auf dem Startbildschirm.

Mehr ist nicht nötig.

## 2b. Mit WLAN

1. Auf dem Startbildschirm **Netzwerk einrichten** antippen. Es öffnen sich die Einstellungen, Reiter **Netzwerk**.
2. Ganz oben bei **Verfügbare Netzwerke** **Suchen** antippen. Die Netze in der Nähe erscheinen mit ihrer Signalstärke.
3. Ihr WLAN antippen und das Passwort über die Bildschirmtastatur eingeben.

![WLAN-Netze am Display](img/display_settings_network2.png)

*Das sehen Sie jetzt:* Ihr Netz mit „verbunden“. Mit **‹ Zurück** kommen Sie zum Startbildschirm; dort steht jetzt
die Adresse.

Versteckte Netze fügen Sie mit **Verborgenes Netzwerk hinzufügen …** hinzu.

## 3. Adresse merken – am besten fix machen

Die Adresse (z. B. `192.168.1.24`) brauchen Sie, falls das Config-Tool das Display nicht von selbst findet.

**Empfehlung:** Geben Sie dem Display im Router eine **feste IP-Adresse** (bei der FRITZ!Box: Heimnetz → Netzwerk →
Gerät bearbeiten → „Diesem Netzwerkgerät immer die gleiche IPv4-Adresse zuweisen“). Das ist wichtig, wenn später
der Miniserver per Netzwerk-Interkommunikation oder Modbus mit dem Display spricht ([Miniserver](05-modbus.md)).

Alternativ geht das auch am Display: Einstellungen → **Netzwerk** → **IP-Einstellungen …** → „Statisch“.

![Netzwerk-Einstellungen](img/display_settings_network.png)

Weiter mit [2. Display im Config-Tool finden](02-geraeteverwaltung.md).
