# 16. Bausteine der PLC

[← Übersicht](README.md) · [English](../en/16-plc-blocks.md) · [PLC-Anleitung](15-plc.md)

Alle 170 Bausteine der PLC nach den Gruppen der Palette. **Kachel** heißt: Der Baustein kann als Kachel am Display erscheinen. ⚙ heißt: Er hat ein eigenes Einstellungsfenster (Zahnrad). Die gleiche Kurzhilfe zeigt der Editor als Tooltip, dort mit der Bedeutung jedes Anschlusses.

## Logik

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Binärdecoder** |  | Bits von V: B0 ist das niederwertigste Bit (130 ergibt B1 und B7) |
| **Binärencoder** |  | V aus den Bits B0 … B15, B0 ist das niederwertigste Bit |
| **Exklusiv-ODER** |  | Q = 1, wenn genau ein Eingang 1 ist |
| **NICHT** |  | Q = umgekehrter Eingang |
| **ODER** |  | Q = 1, wenn mindestens ein Eingang 1 ist |
| **UND** |  | Q = 1, wenn alle Eingänge 1 sind |

## Speicher und Flanken

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Fallende Flanke** |  | Q = 1 für einen Zyklus, wenn CLK von 1 auf 0 wechselt |
| **Flankenerkennung** |  | Impuls von PD bei jeder Änderung von I (P), bei der steigenden (ON) und bei der fallenden (OFF) |
| **Rücksetzen/Setzen (Rücksetzen dominant)** |  | S setzt, R1 löscht den Ausgang; R1 hat Vorrang |
| **Schieberegister** |  | Schieberegister mit 32 Bits: jeder Impuls an TRG schiebt es (DIR 0 nach oben, 1 nach unten) und speichert D; Q = Bit RB (1 … 32) |
| **Schrittschaltwerk** |  | TRG schaltet zum nächsten der Ausgänge Q1 … QMAX, eine Änderung von P wählt einen (0 = alle aus), R wählt DV, DIS sperrt TRG und P; SEL = eingeschalteter Ausgang |
| **Setzen/Rücksetzen (Setzen dominant)** |  | S1 setzt, R setzt den Ausgang zurück; S1 hat Vorrang |
| **Steigende Flanke** |  | Q = 1 für einen Zyklus, wenn CLK von 0 auf 1 wechselt |

## Zeiten

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Ausschaltverzögerung** |  | Ausschaltverzögerung: Q bleibt nach dem Abschalten von IN noch für die Zeit PT auf 1 |
| **Ein-/Ausschaltverzögerung** |  | Q folgt TRG, ein nach DON und aus nach DOFF; OFF schaltet sofort aus |
| **Einschaltverzögerung** |  | Einschaltverzögerung: Q wird 1, wenn IN für die Zeit PT 1 ist |
| **Impuls** |  | Impuls: Q ist für die Zeit PT 1, sobald IN 1 wird |
| **Impulsgeber** |  | Dauernd Impulse: DON ein, DOFF aus (je mindestens 100 ms); INV invertiert, OFF hält an |
| **Impulsverzögerung** |  | Eine steigende Flanke an TRG ergibt nach der Verzögerung DD einen Impuls von DP |
| **Langer Klick** |  | Länge eines Drucks an TRG: bis TI Q1, bis 2·TI Q2, bis 3·TI Q3, länger Q4 (sofort); jeweils ein Impuls von D, V = Wert V1 … V4 des letzten, R setzt V auf 0 |
| **Mehrfachklick** |  | Anzahl der Drücke an TRG mit höchstens TMC dazwischen: C1 … C4 geben einen Impuls von ON, V = Wert V1 … V4 des letzten |
| **Monoflop** |  | Jede steigende Flanke an TRG ergibt einen Impuls von D an Q (eine neue Flanke startet ihn neu); OFF beendet ihn |
| **Speichernde Einschaltverzögerung** |  | Ein Impuls an TRG schaltet Q nach DON ein; nur OFF schaltet wieder aus |
| **Wischrelais** |  | Eine steigende Flanke an TRG ergibt N Impulse an Q, jeweils DON ein und DOFF aus |
| **Zufallsgenerator** |  | Q folgt EN nach einer zufälligen Zeit: ein nach bis zu SON, aus nach bis zu SOFF |

## Zähler

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Abwärtszähler** |  | Zählt bei jedem Wechsel von CD von 0 auf 1 abwärts; Q = 1 bei 0, LD lädt den Wert PV |
| **Auf-/Abwärtszähler** |  | Zählt die Impulse an CNT auf (DIR 1: ab); Q ein ab VON, aus bei VOFF; R setzt V auf SV |
| **Aufwärtszähler** |  | Zählt bei jedem Wechsel von CU von 0 auf 1 aufwärts; Q = 1 ab dem Wert PV, R setzt auf 0 |

## Vergleich

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Gleich** |  | Q = 1, wenn beide Werte gleich sind |
| **Größer als** |  | Q = 1, wenn IN1 größer als IN2 ist |
| **Größer gleich** |  | Q = 1, wenn IN1 größer oder gleich IN2 ist |
| **Kleiner als** |  | Q = 1, wenn IN1 kleiner als IN2 ist |
| **Kleiner gleich** |  | Q = 1, wenn IN1 kleiner oder gleich IN2 ist |
| **Ungleich** |  | Q = 1, wenn die Werte verschieden sind |

## Berechnung

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Addition** |  | IN1 + IN2 |
| **Addition 4** |  | IN1 + IN2 + IN3 + IN4 |
| **Begrenzer** |  | Begrenzt IN auf den Bereich von MN bis MX |
| **Division** |  | IN1 ÷ IN2; Division durch 0 ergibt 0 |
| **Durchschnitt** |  | Mittelwert der Eingänge; IN3 und IN4 nur, wenn sie verbunden oder gesetzt sind |
| **Formel** ⚙ |  | Formel der Einstellungen mit I1 … I4 (+ − * / ^, Vergleiche, IF, MIN, MAX, ABS, SQRT, SIN …); E = 1, wenn das Ergebnis keine Zahl ist |
| **Ganzzahl** |  | Schneidet die Nachkommastellen von V ab; RO = 1 rundet |
| **Gleitender Mittelwert** |  | Nimmt V alle C und mittelt die letzten N Werte (höchstens 1000); R: AVG = V |
| **Maximum** |  | Der größere der beiden Werte |
| **Min/Max mit Rücksetzen** |  | Kleinster und größter Wert von V seit dem Start oder dem letzten R |
| **Minimum** |  | Der kleinere der beiden Werte |
| **Minimum/Maximum** |  | Kleinster und größter der Eingänge; IN3 und IN4 nur, wenn sie verbunden oder gesetzt sind |
| **Modulo** |  | Rest von IN1 ÷ IN2: INT der ganzen Zahlen, DEC der Dezimalzahlen |
| **Multiplikation** |  | IN1 × IN2 |
| **Subtraktion** |  | IN1 − IN2 |

## Wert übertragen

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Auswahl 2 zu 1** |  | G = 0 gibt IN0 weiter, G = 1 gibt IN1 weiter |
| **Wert übertragen** |  | Gibt den Wert weiter |

## Regelung

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Dreipunktregler** |  | Dreipunktregler: Q1, solange PV unter SP1 liegt, Q2, solange es über SP2 liegt |
| **Hysterese** |  | Zweipunktregelung: Q = 1 ab IN ≥ ON, Q = 0 ab IN ≤ OFF, dazwischen bleibt Q; ON unter OFF kehrt es um (Heizen: ein unter ON) |
| **PI-Regler** |  | PI-Regler: Y aus der Differenz von SP (Sollwert) und PV (Istwert), KP Verstärkung, TN Nachstellzeit (0 = nur P), Y begrenzt auf MIN…MAX; REVERSE zum Kühlen; EN = 0 ergibt MIN und löscht den I-Anteil |
| **PID-Regler** |  | PID-Regler: alle ST CO = KP·e + KI·Σe·Δt + KD·Δe/Δt mit e = SP − PV (nur bei /e/ ≥ TH), begrenzt auf MIN … MAX; AUTO 0 ergibt MV, OFF 0 |
| **Rampe** |  | V bewegt sich alle 100 ms um STS zu L1 (SEL 0) oder L2 (SEL 1); STOP setzt SV, OFF 0 |
| **Zweipunktregler** |  | Zweipunktregler: ein bei PV ≤ SP − HYS/2, aus bei PV ≥ SP + HYS/2; INV umgekehrt (Kühlen) |

## Beleuchtung

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Dimmer** ⚙ | ✓ | Dimmer mit Kachel: AQ = Helligkeit 0–100; ON setzt ONV (0 = letzter Wert), OFF setzt 0; MIN/MAX begrenzen den Wert |
| **Konstantlicht** |  | Konstantlicht: solange ACT 1 ist, wird LC einmal pro Sekunde um STS nachgeführt, wenn BR um mehr als HYS % von TARGET abweicht; SET setzt LC, OFF 0 |
| **Lichtsteuerung** ⚙ | ✓ | Lichtsteuerung mit Kachel: bis zu 18 Lichtkreise AQ1 … AQn als Ein/Aus, Dimmer oder Smart Aktor (RGBW, Tunable White mit Fading); Stimmungen setzen die Kreise, Präsenz/Bewegung schalten bei Dunkelheit Stimmungen ein; ON = alles an (Stimmung 99), OFF = aus (gehalten: gesperrt), NEXT/PREV = nächste/vorherige Stimmung (Doppelklick: aus), BUZ = Wecker, DISPC = Eingänge gesperrt, RTD = Standardeinstellungen, LC<n> = Lichtkreis-Eingänge (lang: dimmen), T<Nr.> = Stimmungseingänge (Doppelklick: aus, lang: einmischen); Kreise, Stimmungen und Einstellungen im Dialog (Doppelklick) |
| **Treppenlichtschalter** ⚙ | ✓ | Treppenlicht mit Kachel: TRG schaltet für die Zeit T ein (erneut: startet neu), ON dauerhaft, OFF schaltet aus; WARN = 1 während der letzten TW, zu deren Beginn geht das Licht 0,5 s aus |
| **Zentral Licht** ⚙ | ✓ | Zentral-Licht mit Kachel: alles an / alles aus für die als Mitglieder gewählten Lichtsteuerungen |

## Beschattung

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Automatikbeschattung** ⚙ | ✓ | Beschattung mit Kachel: QUP/QDN steuern den Motor, POS = Position 0 (oben) … 1 (unten) aus den Fahrzeiten TUP/TDN; UP/DN fahren ganz (immer die volle Fahrzeit), erneut oder STOP hält an; TGL hält an oder fährt zum anderen Ende, POSV (0 … 1) fährt auf eine Position, WIND = Windalarm: hoch und gesperrt; 0,5 s Pause vor der Gegenrichtung |
| **Dachfenster-Beschattung** ⚙ | ✓ | Dachfenster-Beschattung mit Kachel: OP/CL steuern den Motor, QPOS = Position 0 (offen) … 1 (geschlossen) aus den Fahrzeiten OPD/CLD; TG schaltet um zwischen Öffnen/Stopp/Schließen, PO/PC fahren ganz (länger als 3 s gehalten: bis zum Loslassen), CO/CC fahren ganz (erneut: Stopp), POS (%) fährt auf eine Position; DWC (Fenster offen) öffnet und sperrt, WA (Wind) fährt in die Windposition WAP (0 offen, 1 geschlossen, 2 geschlossen außer bei DWC) und sperrt, WDS zeigt beides; OFF stoppt und sperrt; DISPC sperrt die Eingänge |
| **Fenster** ⚙ | ✓ | Motorfenster mit Kachel: QO/QC steuern den Antrieb, POS = Position 0 (zu) … 1 (offen) aus den Laufzeiten TO/TC; OPEN/CLOSE fahren, nochmal oder STOP hält an; LOCK (Wetterschutz) schließt das Fenster und hält es zu; POSV (0 … 1) fährt auf eine Position, TGL hält an oder fährt zum anderen Ende; 0,5 s Pause vor der Gegenrichtung |
| **Tor** ⚙ | ✓ | Tor mit Kachel: QO/QC steuern den Antrieb, POS = Position 0 (zu) … 1 (offen) aus den Laufzeiten TO/TC; OPEN/CLOSE fahren, nochmal oder STOP hält an; PO/PC sperren Öffnen/Schließen; PP = Teilöffnung in %; TGL hält an oder fährt zum anderen Ende; MOVING = in Bewegung, LAMP = Warnleuchte 1 s an / 1 s aus |
| **Zentral Beschattung** ⚙ | ✓ | Zentral-Beschattung mit Kachel: Auf, Ab und Stopp für die als Mitglieder gewählten Beschattungen |
| **Zentral Fenster** ⚙ | ✓ | Zentral-Fenster mit Kachel: Öffnen, Schließen und Stopp für die als Mitglieder gewählten Fenster |
| **Zentral Tor** ⚙ | ✓ | Zentral-Tor mit Kachel: Öffnen, Schließen und Stopp für die als Mitglieder gewählten Tore |

## Bedienung

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Auswahltaster** |  | PLUS addiert STS (nach VMAX wieder VMIN), gehalten wiederholt es alle RR; eine Änderung von VAL setzt den Wert, OFF setzt VDEF |
| **Auswahltaster +/-** |  | Wie die Auswahltaste mit MINUS für abwärts (unter VMIN wieder VMAX) |
| **Bus-Taster** |  | TGL schaltet um, ON ein, OFF aus; eine Änderung von S übernimmt den Zustand des Aktors |
| **Ein-/Aus-Taster** |  | SON schaltet ein, SOFF und OFF schalten aus; DIS sperrt die Tasten |
| **Eintasten-Dimmer** |  | Eintasten-Dimmer: ein kurzer Druck schaltet zwischen 0 und dem letzten Wert (LV: MAXD), gehalten dimmt PLUS auf, MINUS ab, TGL abwechselnd (DM: wendet an den Grenzen); SET setzt D, S = D > 0 |
| **Komfortschalter** |  | Ein kurzer Druck an TGL schaltet für DON ein oder wieder aus, ein Druck von TLC oder ON dauerhaft; TW vor dem Ende geht Q als Warnung für DW aus |
| **Radiotasten** ⚙ | ✓ | Auswahlschalter mit Kachel: einer der Ausgänge Q1 … QN ist an, AQ = seine Nummer (0 = alle aus); NEXT/PREV schalten weiter, RESET schaltet alle aus, SEL wählt bei einer Änderung einen Ausgang; ALLOFF = 0 gehört zum Durchlauf |
| **Schalter als Taster** |  | Schalter als Taster: jede Änderung von TRG ergibt einen Impuls von DON an Q, die steigende auch an QON, die fallende an QOFF |
| **Schieberegler** ⚙ | ✓ | Schieberegler auf einer Kachel: AQ = am Display eingestellter Wert, begrenzt auf MIN … MAX |
| **Stufenwahl** |  | Höchstens einer von Q1 … Q16 ist ein: Ii wählt Ausgang i, PLUS/MINUS den nächsten/vorigen bis MAX (0 = alle aus, mit SK0 übersprungen), eine Änderung von SEL wählt einen, OFF schaltet alle aus |
| **Taster** ⚙ | ✓ | Taster mit Kachel: Q = 1 solange gedrückt oder DON ms nach einem Druck auf die Kachel oder TRG (DON 0: solange TRG an ist), P = 1 für einen Zyklus je Druck |
| **Umschalten** ⚙ | ✓ | Schalter mit Kachel: ON und OFF schalten, TGL wechselt (jeweils bei 0 → 1, OFF hat Vorrang); Q = Zustand |
| **Werteauswahl** ⚙ | ✓ | Wertauswahl auf einer Kachel: AQ = mit + und − eingestellter Wert, begrenzt auf MIN … MAX |

## Anzeige

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Anzeige Analogwert** ⚙ | ✓ | Zeigt den Wert IN auf einer Kachel |
| **Anzeige Digitalwert** ⚙ | ✓ | Zeigt den Zustand IN auf einer Kachel, mit eigenen Texten und Farben |
| **Betriebsstundenzähler** ⚙ | ✓ | Betriebsstundenzähler mit Kachel: zählt solange IN = 1; Q = 1 wenn das Wartungsintervall MI überschritten ist, RST bestätigt die Wartung; TOTAL = Betriebszeit |
| **Mail Generator** ⚙ | ✓ | Mail Generator mit Kachel: Eine steigende Flanke an TR sendet nach TD ms eine Mail über den SMTP-Server der Display-Einstellungen (solange TR ein bleibt, alle TU s erneut, 0 = einmal); Empfänger (mehrere durch ; getrennt), Betreff und Text stehen in den Eigenschaften, <v1> … <v8> werden durch die Werte V1 … V8 ersetzt; höchstens die eingestellte Zahl Mails pro Stunde; QS = die letzte Mail wurde gesendet |
| **Ping** ⚙ | ✓ | Ping mit Kachel: ONLINE, solange die Adresse antwortet; das Display pingt alle PI s, nach fehlender Antwort alle TD s, ONLINE geht nach N Pings ohne Antwort aus; OFF schaltet aus |
| **Status Monitor** ⚙ | ✓ | Status Monitor mit Kachel: zählt die verbundenen Eingänge S1 … S8, deren Wert dem eines Zustands entspricht, an CS1 … CS10 (in der Reihenfolge der Zustände), die übrigen an CSR; TXLC = Name und Zustand des zuletzt geänderten Eingangs; die Kachel zeigt den Zustand mit der höchsten Priorität |
| **Textstatus** ⚙ | ✓ | Zeigt abhängig von der Zahl IN einen Text auf einer Kachel |

## Klima

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Fan Coil** ⚙ | ✓ | Fan Coil mit Kachel: MODE 0 aus, 1 Auto (Heizen unter dem Soll TT, Kühlen darüber, nach der Raumtemperatur TC), 2 nur Heizen, 3 nur Kühlen, 4 Lüften; die Anforderung beginnt bei jeder Abweichung und endet jenseits des Solls; HA/CA (wenn verbunden) erlauben Heizen/Kühlen; die Lüfterstufe QFAN (FANS = Stufe von STEPS) folgt dem PI-Regler (KP, KI) bis FMAX und ändert sich höchstens 20 % pro Minute, FAN ≥ 0 setzt sie, BM gibt 100 %, SM höchstens SILENT %; H/C/HC = 10 beim Heizen/Kühlen; DWC, OFF und die Pause PT (PTD s) schalten alles aus; S = Ventil oder Lüfter an |
| **Fan Coil Frischluft** ⚙ | ✓ | Fan Coil Frischluft mit Kachel: wie der Fan Coil, und über dem CO2-Grenzwert CO2T ppm (schlechte Luftqualität) folgt der Lüfter einem eigenen PI-Regler (CKP, CKI je 100 ppm), bei einer Heiz- oder Kühlanforderung folgt das Ventil dann der Temperatur (VKP, VKI), ohne Anforderung wird gelüftet |
| **Fan Coil Zentrale** ⚙ | ✓ | Fan Coil Zentrale mit Kachel: D1 … D8 = QMODE der Fan Coils; Heizen H, wenn mehr als SOTH % der verbundenen Heizen anfordern, Kühlen C über SOTC %; MODE 0 aus, 1 Auto, 2 nur Heizen, 3 nur Kühlen; außen TO kein Heizen über LIMH, kein Kühlen unter LIMC (AVMODE 0 keiner, 1 Heizen, 2 Kühlen, 3 beide); Mindestlaufzeiten MINHRT/MINCRT min; PIPES 4 Heizen und Kühlen gleichzeitig, 2 nur eines mit Umschaltventil SV und Ventilverzögerung VD s; QHA/QCA = H/C bestätigt durch HAC/CAC für HA/CA der Fan Coils; OFF schaltet alles aus |
| **Heiz- und Kühlsteuerung** ⚙ | ✓ | Heiz- und Kühlsteuerung mit Kachel: Die mittlere Ventilöffnung der verbundenen Räume fürs Heizen (VH1 … VH8) oder Kühlen (VC1 … VC8) muss SOT % übersteigen, damit gestartet wird; MODE −1 aus, 0 automatisch (höherer Bedarf), 1 nur Heizen, 2 nur Kühlen; Heizen nicht über LIMH, Kühlen nicht unter LIMC Außentemperatur (TO, wenn verbunden); der Modus bleibt MINHR min, nach dem Ende bleiben H/C 3 min aus; Stufe 2 H2/C2 nach TT2S min (B: sofort, beim Heizen auch QAH); QF läuft beim Kühlen, mit F und FOD s nach dem Ende; MH heizt manuell; OFF schaltet alles aus; QMODE 0 aus, 1 Heizen, 2 Kühlen |
| **Heizkurve** |  | Vorlauftemperatur aus dem Raumsollwert TT und der Außentemperatur CT mit Steilheit S und Verschiebung O, begrenzt auf MINFT … MAXFT; IV = musste begrenzt werden |
| **Heizungsmischer** |  | Heizungsmischer: ein PI-Anteil (KP%, KI% alle ST) ergibt die Stellung aus TT − TC (MODE 1 für Kühlen); V = 0 … 10, OPEN/CLOSE steuern einen Motor mit der Laufzeit TD; OFF: OFFM 0 behält, 1 öffnet, 2 schließt; ERR = über 10 min mehr als 5° Abweichung |
| **HVAC Controller** ⚙ | ✓ | HVAC Controller mit Kachel: MODE oder das Display 0 aus, 1 Auto (der höhere mittlere Bedarf von DH1 … DH8 Heizen und DC1 … DC8 Kühlen über SOT %), 2 nur Heizen, 3 nur Kühlen; außen TO kein Heizen über MAOH, kein Kühlen unter MIOC; MINO s aus vor einem Neustart; Stufe 2 nach TT2S s, mit B oder solange DEV über DT2 liegt; TYPE 0 Öl/Gas/Elektrisch (W1/W2 heizen, Y/Y2 kühlen), 1 Wärmepumpe mit fossiler Zusatzheizung (Y heizt, W1/W2 in Stufe 2 oder außerhalb PMIH … PMAH), 2 Wärmepumpe mit elektrischer Zusatzheizung (Y heizt, Stufe 2 zusätzlich W1/W2); EMH gibt Notheizung E; OB Umschaltventil (DIRV kehrt um), G Lüfter mit FOT s Nachlauf, HMD Befeuchter unter HS % beim Heizen; Modus bleibt erhalten |
| **Klimaanlagensteuerung** ⚙ | ✓ | Klimaanlagensteuerung mit Kachel: TG schaltet um, ON ein, OFF aus (gehalten: gesperrt); TT, MODE (1 Auto, 2 Heizen, 3 Kühlen, 4 Trocknen, 5 Lüften), FAN (0 aus … 7 sehr hoch) und ADIR (1 Auto … 8) wirken, wenn sie sich ändern, das Display stellt sie ebenfalls; das Soll bleibt in MINT … MAXT; DWC (Fenster offen) und LS (Lastabwurf) pausieren, die fallende Flanke von PT pausiert PTD s; SM setzt die leise Lüfterstufe; STATUS = läuft; Ein, Soll und Modus bleiben erhalten |
| **Lüftung** ⚙ | ✓ | Lüftung mit Kachel: SPEED in % aus PMIN/AMIN (mit/ohne Anwesenheit PRES), erhöht auf PMAX/AMAX bei HUM > HMAX (bis unter HMAX − 3 %) oder AQ > AQMAX; aus unter −1 °C außen (TOUT, Frostschutz); Timer und Stufen werden am Display eingestellt; Q = Lüfter ein |
| **Raumregelung** ⚙ | ✓ | Raumregler mit Kachel: HEAT/COOL schalten am Sollwert TT ± Toleranz nach der Ist-Temperatur TACT; MODE des Zeitplans 0 Eco, 1 Komfort, 2 Gebäudeschutz; WIN = Fenster offen ergibt nach 300 s Gebäudeschutz, wenn die Außentemperatur TOUT dem Heizen oder Kühlen schadet; PRES für 30 min macht aus Eco Komfort; Betriebsart, Temperaturen und Übersteuerungen werden am Display geändert und bleiben erhalten |
| **Sauna** ⚙ | ✓ | Sauna mit Kachel: ON/OFF, NEXT schaltet weiter aktiv → Lüften → Trocknen (auf 70 °C heizen, dann 30 min Lüfter) → aus; READY = Impuls bei Bereitschaft; HEAT hält die Bank (TBENCH, sonst TACT) auf dem Sollwert, nur bei geschlossener Tür und ohne ERR/LS; VAPOR für den Verdampfer (Eigenschaften) bis zur Soll-Feuchte; Sollwert, Modus und Timer vom Display. Sicherheit: aus nach 2 h ohne Anwesenheit (PRES), bei 139 °C und nach jedem Neustart; MODE (0 aus, 1 Finnisch manuell, 2 Feuchte manuell, 3 Finnisch 80 °C, 4 Kräuter 45 °C/50 %, 5 Softdampf 50 °C/50 %, 6 Warmluft 45 °C/45 %), TT und HT setzen Modus und Sollwerte bei einer Änderung; EV = Verdampfer 0–10 (voll 10 % unter dem Sollwert), QMODE/QTT/QHT = Modus und Sollwerte |
| **Solarpumpe** |  | Thermische Solaranlage: lädt den ersten von N Speichern unter seinem Minimum, dann unter seinem Maximum, wenn der Kollektor TC um PON wärmer ist (POFF während sie läuft); über MAXTC hält die Pumpe (CO); M lädt Speicher SEL von Hand |
| **Taupunkt** |  | Taupunkt aus der Temperatur T und der relativen Feuchte H (Magnus), plus O |
| **Vorlauftemperatur-Rechner** ⚙ | ✓ | Vorlauftemperatur-Rechner mit Kachel: Für jeden verbundenen Raum (TTn Soll, TAn Ist, Vn Ventil %, UPn Aufheizphase) ergibt das um G × Abweichung und in der Aufheizphase um I korrigierte Soll eine Vorlauftemperatur aus der Heizkurve (Steilheit S, Verschiebung N) bei der Außentemperatur TO; AQF = die höchste (MODE 1 Kühlen: die niedrigste) innerhalb MIN … MAX, ohne Bedarf MIN (Kühlen MAX); IB hebt auf MAX (Kühlen MIN), ST stoppt; AQB = AQF ± B; QP = ein Ventil über STR % (mit TB: der Puffer hat AQB erreicht); AQT/ROOM = Soll und Nummer des bestimmenden Raums, AQR = Summe der Abweichungen, AQL = mittlere Ventilöffnung, AQI = Erhöhung, QE = MIN über MAX |
| **WC-Lüftung** |  | WC-Lüftung: TGL startet oder beendet eine Sitzung (S), P startet eine und beendet sie FPET nach P; FAN startet FSD nach dem Start und läuft FPET länger |

## Energie

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Energieflussmonitor** ⚙ | ✓ | Energieflussmonitor mit Kachel: GP Netz (> 0 Bezug, < 0 Einspeisung), PP Erzeugung, SP Speicher (> 0 Entladen) und die Verbraucher L1 … L6 in kW, von den Zählern verbunden; die verbundenen sind die Knoten der Kachel, REST = Verbrauch CPWR − Verbraucher; Energien des Tages ED Einspeisung, ID Bezug, PD Erzeugung, CD Verbrauch, SCD Eigenverbrauch, CO2D = PD × CO2, YD = SCD × PRI + ED × PRE; OFF setzt zurück |
| **Energiemanager** ⚙ | ✓ | Energiemanager mit Kachel: Der Überschuss (Einspeisung −GP − O, die Ladeleistung −SP und die Leistung der aktiven Lasten; unter MINSOC % bei SOC behält der Speicher MAXSPWR; höchstens PP) geht alle 10 s (RECALC: sofort) an die Lasten der Eigenschaften in ihrer Reihenfolge: Eine Last startet, wenn der Rest ihre Einschaltleistung erreicht, und bleibt, solange er die kleinere aus Einschalt- und Nennleistung erreicht, und für ihre Mindestlaufzeit; digitale Lasten Qn = 1, analoge Qn = kW bis zur Nennleistung; Ln = Status oder Leistung der Last; das Display schaltet Lasten bis Mitternacht ein/aus und ändert die Reihenfolge, MinSoc und MaxSpwr; PRIO = n schaltet Last n ein; OFF schaltet alles aus |
| **Festwertzähler** ⚙ | ✓ | Festwertzähler mit der Zähler-Kachel: Zählerstand QMR und heute RD, gestern RLD, dieser Monat RM, letzter Monat RLM, dieses Jahr RY, letztes Jahr RLY; R setzt zurück (gehalten: gesperrt); bleibt erhalten; solange S an ist, wird die Leistung PF gezählt (PF pro Stunde), MRO wird zum Zählerstand addiert |
| **Impulszähler** ⚙ | ✓ | Impulszähler mit der Zähler-Kachel: Zählerstand QMR und heute RD, gestern RLD, dieser Monat RM, letzter Monat RLM, dieses Jahr RY, letztes Jahr RLY; R setzt zurück (gehalten: gesperrt); bleibt erhalten; P zählt die Impulse (NP pro Einheit) oder F eine Impulsfrequenz (Hz), die Leistung QPF ergibt sich aus der Zeit zwischen den Impulsen (nach 10 s ohne Impuls sinkt sie); MRO wird zum Zählerstand addiert |
| **Impulszähler bidirektional** ⚙ | ✓ | Impulszähler bidirektional mit der Zähler-Kachel: Zählerstand QMR1/QMR2 und heute RD1/RD2 …, gestern RLD, dieser Monat RM, letzter Monat RLM, dieses Jahr RY, letztes Jahr RLY; R setzt zurück (gehalten: gesperrt); bleibt erhalten; P1/F1 zählen den Bezug, P2/F2 die Lieferung (NP Impulse pro Einheit), QPF = Bezugs- − Lieferleistung |
| **Impulszähler Speicher** ⚙ | ✓ | Impulszähler Speicher mit der Zähler-Kachel: Zählerstand QMR1/QMR2 und heute RD1/RD2 …, gestern RLD, dieser Monat RM, letzter Monat RLM, dieses Jahr RY, letztes Jahr RLY; R setzt zurück (gehalten: gesperrt); bleibt erhalten; P1/F1 zählen das Entladen, P2/F2 das Laden (NP Impulse pro Einheit), QPF = Entlade- − Ladeleistung, SLVL = Speicherstand in % (QSLVL) |
| **Lastabwurf** |  | Lastmanager: über MAXP werden die Lasten L1 … L12 nach Priorität gesperrt, bis ihre Leistungen P1 … P12 den Überschuss decken; einzeln in umgekehrter Reihenfolge wieder frei; AP = freie Leistung, MAXPE = 30 s über MAXP |
| **PV-Produktionsvorhersage** ⚙ | ✓ | PV-Produktionsvorhersage mit Kachel: Das Display holt alle 30 min die stündliche Strahlungsprognose von Open-Meteo für den Ort und die Dachfläche KWP, TILT, AZ (Kompass, 180 = Süd), LOSS % (Summe begrenzt auf INV kW, 0 = keine Grenze); PPWR = Leistung jetzt, PP = in einer Stunde, PTD/PND = kWh heute und morgen, READY = eine aktuelle Prognose ist da (ohne Internet bleibt die letzte Prognose 6 h); OFF gibt 0 |
| **Speicherzähler (Zählerstände)** ⚙ | ✓ | Speicherzähler mit Zählerständen mit der Zähler-Kachel: Zählerstand QMR1/QMR2 und heute RD1/RD2 …, gestern RLD, dieser Monat RM, letzter Monat RLM, dieses Jahr RY, letztes Jahr RLY; R setzt zurück (gehalten: gesperrt); bleibt erhalten; MR1 Entlade- und MR2 Ladezählerstand, PF = Leistung, SLVL = Speicherstand in % (QSLVL) |
| **Spotpreis-Optimierer** ⚙ | ✓ | Spotpreis-Optimierer mit Kachel: Das Display holt stündlich die Day-Ahead-Preise (aWATTar); Endpreis = (Spot ct/kWh × (1 + SURCH %) + FIX) × (1 + VAT %); eine steigende Flanke an TR wählt die DEMAND günstigsten Stunden in den nächsten PERIOD Stunden (Blöcke von mindestens MINRUN Stunden) und berechnet QMIN, QMAX, AVG; O ist in diesen Stunden ein; vier gleiche Abschnitte zwischen QMIN und QMAX ergeben VLOW, LOW, HIGH und VHIGH (VHIGH auch über MAX); CV = Preis jetzt, NV = nächste Stunde; OFF schaltet alles aus |
| **Zähler** ⚙ | ✓ | Energiezähler mit Kachel: zählt die Energie aus der Leistung P in kW (> 0 Bezug, < 0 Einspeisung) je Tag, Woche, Monat und Jahr; MODE 0 eine Richtung, 1 beide Richtungen, 2 Speicher mit SOC in %; TOTAL/TOTALNEG in kWh |
| **Zähler (Zählerstand)** ⚙ | ✓ | Zähler mit Zählerstand mit der Zähler-Kachel: Zählerstand QMR und heute RD, gestern RLD, dieser Monat RM, letzter Monat RLM, dieses Jahr RY, letztes Jahr RLY; R setzt zurück (gehalten: gesperrt); bleibt erhalten; MR = Stand des physischen Zählers (jede Zunahme wird gezählt, eine Abnahme beginnt neu), PF = Leistung |
| **Zähler bidirektional (Zählerstände)** ⚙ | ✓ | Zähler bidirektional mit Zählerständen mit der Zähler-Kachel: Zählerstand QMR1/QMR2 und heute RD1/RD2 …, gestern RLD, dieser Monat RM, letzter Monat RLM, dieses Jahr RY, letztes Jahr RLY; R setzt zurück (gehalten: gesperrt); bleibt erhalten; MR1 Bezugs- und MR2 Lieferzählerstand, PF = Leistung |

## Pool und Garten

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Bewässerung** ⚙ | ✓ | Bewässerung mit Kachel: START (nicht bei RAIN) bewässert die Zonen Q1 … QN nacheinander mit ihrer Dauer, ZONE = aktuelle Zone 1 … N (0 = keine); STOP beendet; Namen und Dauer der Zonen in den Eigenschaften, am Display geänderte Dauern bleiben erhalten |
| **Pool** ⚙ | ✓ | Pool mit Kachel: PUMP filtert bei FILT oder während eines Zyklus (Filtern, Rückspülen + Nachspülen, Umwälzen, Entleeren mit Ventilstellung VALVE), HEAT/COOL am Sollwert je nach Temperaturmodus (4/5 manuell: dauernd), DRAIN offen beim Entleeren, Rückspülen und Nachspülen, Abdeckung auf/zu mit der Laufzeit TCOV, Gegenstromanlage SWIM; ERR bleibt bis zur Quittierung am Display |

## Sicherheit

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Anwesenheit** ⚙ | ✓ | Präsenz mit Kachel: Q solange einer von M1 … M4 ein ist und T Sekunden danach; LOCK oder das Display sperrt, das Display kann Präsenz auch für eine Zeit einschalten |
| **Brand- und Wasseralarm** ⚙ | ✓ | Brand- und Wassermelder mit Kachel: ein neues Signal von F1 … F6 (Brand) oder W1, W2 (Wasser) gibt den Voralarm PRE (PAS = Signal bis zum Stummschalten), nach der Voralarmzeit den Hauptalarm ALARM mit HORN bis zum Stummschalten; ACK, das Display oder das Ende des längsten Hauptalarms (300 s) quittiert; Servicemodus und Probealarm vom Display |
| **Brief- und Paketkasten** ⚙ | ✓ | Brief- und Paketkasten mit Kachel: P/M (Paket/Brief erhalten, Flanke) schalten die Ausgänge QP/QM mit dem Impuls PON/MON ein, CP/CM quittieren mit POFF/MOFF; TXLE = Zeit und Art des letzten Ereignisses; DISN schaltet die Benachrichtigungen aus |
| **Einbruchalarm** ⚙ | ✓ | Alarmanlage mit Kachel: ARM/ARMD (mit Scharfschaltverzögerung)/DISARM, ACK quittiert; scharf startet ein neues Signal von M1 … M4 (Bewegung, am Display abschaltbar) oder D1 … D4 den Alarm (auch eine beim Scharfschalten offene Tür oder ein offenes Fenster); Stufen still 0 s, akustisch 20 s, optisch 40 s, INTERNAL 90 s, EXTERNAL 150 s, REMOTE 300 s (oder gleiche Schritte der Stufenzeit); fällt nach dem längsten lauten Alarm (900 s) auf still zurück; Namen der Melder und Zeiten in den Eigenschaften |
| **Fenster- und Türüberwachung** ⚙ | ✓ | Fensterüberwachung mit Kachel: O1 … O8 offen-, T1 … T8 gekippt-Kontakte der in den Eigenschaften benannten Fenster; OPEN/TILTED/NCLOSED zählen sie, CLOSED = alle zu |
| **Fensterkontakt zusammengefasst** |  | Composite-Fensterkontakt: S = 3 offen, 2 gekippt, 1 geschlossen; mit genutztem SECURED 4 geschlossen, 5 verriegelt |
| **Notfall-Alarm** ⚙ | ✓ | Notfall-Alarm mit Kachel: TG TA s (4 s) gehalten ruft Hilfe, während des Alarms TC s (2 s) gehalten quittiert; A ruft sofort, CA quittiert, OFF setzt zurück und sperrt; Q = Alarm, AON/AOFF = Impuls bei Beginn/Ende, CAUSE/CC = Ursache des Alarms/der Quittierung; das Display kann rufen, quittieren und zeitweise deaktivieren |
| **Smart Alarm** ⚙ | ✓ | Smart Alarm mit Kachel: Endet die Bewegung in einem Durchgangsraum (MVT), Aufenthaltsraum (MVC) oder Schlafraum (MVB), läuft dessen Zeit TT/TC/TB (min); ohne neue Bewegung folgt Alarmstufe A1, nach D s A2; A löst sofort aus, CA quittiert, OFF setzt zurück und sperrt; DIS (Verlassen) stoppt die Erkennung bis zur nächsten Bewegung; CAUSE/TA = Ursache und Zeit des Alarms |
| **Türsteuerung** ⚙ | ✓ | Türsteuerung mit der Intercom-Kachel (ohne Kamera): BELL klingelt QBELL für MAXB s (0 = bis angenommen), Annehmen am Display beendet es; das Display schaltet die benannten Ausgänge O1 … O3 für 1 s; OFF schaltet alles aus |
| **Zentral Alarm** ⚙ | ✓ | Zentrale Alarmanlage mit Kachel: scharf, unscharf und quittieren für die als Mitglieder gewählten Alarmanlagen |
| **Zentral Präsenz** ⚙ | ✓ | Zentrale Präsenz mit Kachel: Übersicht über die als Mitglieder gewählten Präsenz-Bausteine |

## Analog

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Analog-Stufenwandler** |  | AQ = Vi der Zeile mit dem größten Minimum Mi ≤ AI unter den ersten N Zeilen, sonst DEF |
| **Analogkomparator** |  | Q ein, wenn IN1 − IN2 über VON liegt, aus, wenn es unter VOFF liegt |
| **Analogmultiplexer 2** |  | SEL 0 gibt IN1 weiter, SEL 1 IN2; OFF ergibt 0 |
| **Analogmultiplexer 4** |  | SEL 1 … 4 gibt IN1 … IN4 weiter, 0 oder OFF ergibt 0 |
| **Analogskalierer** |  | Gerade durch (V1, SV1) und (V2, SV2): SV zu V |
| **Analogspeicher** |  | Eine steigende Flanke an SET übernimmt V und hält ihn; OFF setzt 0 |
| **Analogstufenschalter** |  | Jeder Impuls an STEP addiert STS (DIR 1: subtrahiert); über M wieder 0, unter 0 M; OFF setzt 0 |
| **Analogwächter** |  | Q = 1, solange V über TU oder unter TL liegt |
| **Differenz-Schwellwertschalter** |  | D > 0: Q ein von T bis T + D; D < 0: ein über T, aus unter T + D; ON/OFF = Impulse bei den Änderungen |
| **Pulsweitenmodulation** |  | Pulsweite: in jeder Periode P ist Q für V/10 davon ein (V 0 … 10) |
| **Schwellwertschalter** |  | Q ein über VON und aus unter VOFF (VON unter VOFF kehrt es um, gleich: nur bei genau diesem Wert); ON/OFF = Impulse von PD |
| **Validierung** |  | Gibt nur Werte innerhalb MIN … MAX weiter (der letzte gültige bleibt); EN 0 hält V fest, nach EN kommt der Wert nach D; E = ungültiger Wert oder keine Änderung innerhalb TMC |
| **Windgeschwindigkeit** |  | Windgeschwindigkeit aus der Frequenz F × K: G = Mittel über 3 s (Böe), AVG = Mittel über T, GMAX = stärkste Böe innerhalb T, WA = G ≥ W |
| **Zufallswert** |  | Jede steigende Flanke an TRG ergibt einen Zufallswert MIN + k·STS bis MAX; DIS sperrt |

## Zeitfunktionen

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Datum** |  | Datum als JJJJMMTT (20261224) |
| **Dämmerung** |  | 1 in der bürgerlichen Dämmerung (Sonne 0 … 6° unter dem Horizont) |
| **Impuls um** ⚙ | ✓ | Tasterpuls zu einer Zeit mit Kachel: Q = Puls der Länge PD zur Uhrzeit TS (Art TYPE: 0 Uhrzeit, 1 jährlich, 2 monatlich, 3 täglich, 4 stündlich, 5 jede Minute, 6 jede Sekunde, 7 beim Start) oder mit TRG; Uhrzeit, Art und ein einmaliges Datum lassen sich am Display ändern |
| **Jahr** |  | Jahr |
| **Minute** |  | Minute 0 … 59 |
| **Monat** |  | Monat 1 … 12 |
| **Sommerzeit** |  | 1 während der Sommerzeit (europäische Regel) |
| **Sonne ist auf** |  | 1 zwischen Sonnenaufgang und Sonnenuntergang |
| **Sonnenaufgang** |  | Sonnenaufgang in Minuten seit Mitternacht (Ort der Logik; -1 = keiner an diesem Tag) |
| **Sonnenhöhe** |  | Höhe der Sonne über dem Horizont in Grad |
| **Sonnenrichtung** |  | Richtung der Sonne in Grad von Norden (90 Ost, 180 Süd, 270 West) |
| **Sonnenuntergang** |  | Sonnenuntergang in Minuten seit Mitternacht (Ort der Logik; -1 = keiner an diesem Tag) |
| **Stunde** |  | Stunde 0 … 23 |
| **Tag** |  | Tag des Monats |
| **Tag des Jahres** |  | Tag des Jahres 1 … 366 |
| **Timer** ⚙ | ✓ | Schaltuhr mit Schaltzeiten je Wochentag, eingestellt am Display; Q = innerhalb einer Schaltzeit, AQ = deren Wert, INVALID = 1 solange die Uhrzeit nicht synchronisiert ist (dann schaltet sie nicht), HOLIDAY = 1 an einem Feiertag (Menü Feiertage; Schaltzeiten für Feiertage gehen denen des Wochentags vor); ACT aktiviert eine Schaltzeit, die das braucht, OFF hält die Ausgänge aus |
| **Uhrzeit** |  | Ortszeit in Minuten seit Mitternacht (14:35 = 875) |
| **Wecker** ⚙ | ✓ | Wecker mit Kachel: die Weckzeiten werden am Display angelegt und bleiben erhalten; Q klingelt zu einer aktiven Weckzeit an ihren Wochentagen (ohne Wochentage einmal) für die Klingeldauer, Schlummern klingelt nach der Schlummerzeit wieder; SNOOZE/STOP wie die Tasten, EN = 0 schaltet den Wecker ab |
| **Wochentag** |  | Wochentag 1 = Montag … 7 = Sonntag |
| **Zeit gültig** |  | 1, wenn die Uhr des Displays synchronisiert ist; sonst sind alle Zeitwerte 0 |
| **Zeitfenster** |  | Q = 1 von FROM bis TO (Minuten seit Mitternacht) an den Wochentagen WD (Bit 0 = Montag … Bit 6 = Sonntag, 127 = jeden Tag); FROM nach TO geht über Mitternacht |

## Text

| Baustein | Kachel | Was er tut |
|---|---|---|
| **Befehlserkennung** ⚙ |  | Befehlserkennung: liest mit dem Erkennungsmuster einen Wert aus dem Text T (wie bei virtuellen Eingängen); LV = letzter Wert, OK = der letzte Text enthielt einen |
| **Impuls bei Text** ⚙ |  | Impuls bei Text: ein neuer Text an T, der einen von bis zu 4 Suchtexten enthält (* und ? als Platzhalter), gibt einen Impuls von PD an P |
| **Status** ⚙ |  | Status: die erste von bis zu 10 Regeln (Eingang I1 … I8 verglichen mit einem Wert) gibt den Text TXT und den Wert V, sonst die Vorgabe; Texte und Zahlen lassen sich anschließen |
| **Texteingabe** ⚙ | ✓ | Texteingabe mit Kachel: der am Display eingegebene Text bleibt erhalten; AQ = seine Zahl (0, wenn keine), NUM = der Text ist eine Zahl, CHG = 1 für einen Zyklus nach einem neuen Text |
| **Textgenerator** ⚙ |  | Textgenerator: eine steigende Flanke an TR erzeugt nach TD die Texte TXT, TXT1 … TXT4 aus den Eingängen V1 … V8, solange TR 1 ist alle TU erneut; die fallende Flanke löscht sie |
