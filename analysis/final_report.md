# Abschlussbericht – Final Report

**Board:** HS70_V1.2 – Rasiermaschine
**Versorgung:** Li-Ion Single-Cell, 3,7–4,2 V
**Symptom:** Motor startet nicht zuverlässig, zuckt gelegentlich, Wackeln am Batteriestecker hilft temporär
**Status:** Analyse abgeschlossen, Messungen ausstehend

---

## Erkannte Bauteile (Zusammenfassung)

| ID | Typ | Funktion | Sicherheit |
|----|-----|----------|------------|
| U1 | QFN-IC ("9922/513E") | Haupt-Controller (Motor, Ladung, Display) | mittel |
| Q1 | N-Channel MOSFET (SOT-23/SOT-223) | Motor-Low-Side-Switch | hoch |
| D1 | SMD-Diode ("ED 53A") | Freilaufdiode / TVS Motor | mittel |
| SW1 | Taktschalter (gelb) | Ein/Aus | hoch |
| Y1 | Quarz/Resonator ("25M") | Takt für U1 | mittel |
| DISP1 | LCD-Segment-Display | Ladestandsanzeige | hoch |
| J1 | Batteriestecker (3 Pads) | Batt+, Batt+, Batt− | hoch |
| J2 | Ladebuchse | Externer Ladeeingang | hoch |
| M1 | DC-Motor (extern) | Rasierer-Antrieb | hoch |

---

## Wahrscheinlichster Schaltungsaufbau

**Topologie:** Single-Chip-Design mit integrierter Lade- und Motorsteuerung.

```
Batt(+) ─→ [J1] ─→ VCC-Rail ─→ U1 (Controller) ─→ DISP1
                                    │
                                    ├─→ Q1 Gate
                                    │
                     Motor(+) ←── VCC-Rail
                        │
                     [Motor M1]
                        │
                     Motor(−) ─→ Q1 Drain ─→ Q1 Source ─→ GND
                        │                                    │
                     D1 (Freilauf: Anode)                  [J1] Batt(−)
                        │
                     D1 Kathode ─→ VCC-Rail / Motor(+)

Taster: SW1 ─→ U1 (GPIO-Input) ─→ Toggle Motor On/Off
Laden:  J2 ─→ (integriert in U1) ─→ Batt(+)
```

---

## Top-3 wahrscheinlichste Fehlerursachen

| Rang | Fehlerursache | Konfidenz | Evidenz |
|------|---------------|-----------|---------|
| **1** | **Kalte Lötstelle / Haarriss am Batteriestecker J1** | 85 % | Wackeln am Stecker korreliert direkt mit Symptom [Messung]. Stecker-Pads optisch beansprucht [Bild]. Leerlauf-Spannung OK, Last-Verhalten defekt → klassischer Übergangswiderstand [ET-Wissen]. |
| **2** | **UVLO-Reset des Controllers U1 als Folge von #1** | 50 % (Sekundäreffekt) | "Zucken" des Motors = kurze Aktivierung → sofortiger Spannungseinbruch → Controller-Reset → Gate LOW → Motor stoppt [ET-Wissen]. |
| **3** | **Kalte Lötstelle an Motor-Drahtkontakten** | 40 % | Optisch unregelmäßige Lötstellen [Bild]. Motorvibration als Ursache plausibel [ET-Wissen]. Aber: Wackeln am *Batterie*stecker (nicht Motor) hilft → eher J1 als Motor-Lötstellen. |

---

## Schnellste Prüfreihenfolge

| Schritt | Aktion | Dauer | Prüft |
|---------|--------|-------|-------|
| **1** | Visuelle Inspektion J1-Lötstellen mit Lupe | 2 min | H1 |
| **2** | Messung 1: Spannungsdifferenz J1-Batt(+) ↔ VCC-Rail unter Motorlast | 3 min | H1 |
| **3** | Messung 2: Spannungsdifferenz J1-Batt(−) ↔ GND unter Motorlast | 2 min | H1 (GND-Pfad) |
| **4** | Messung 3: Durchgang Motor-Lötstellen + Wackeltest | 3 min | H2 |
| **5** | Messung 4: Gate-Spannung Q1 bei Tastendruck | 3 min | H3 |

---

## Wahrscheinlichste Stelle für Nachlöten / Kontaktprüfung

**Batteriestecker J1** – alle drei Pads (Batt+, Batt+, Batt−) auf der Rückseite des Boards.

**Empfohlene Reparaturmaßnahme (bei bestätigter H1):**
1. Altes Lötzinn an J1-Pads mit Entlötlitze entfernen
2. Pads mit Flussmittel reinigen
3. Frisches Lötzinn (bleifrei oder verbleit nach Vorliebe) auftragen
4. Auf glänzende, konkave Lötmenisken achten
5. Nach Reparatur: Messung 1 wiederholen → Differenz sollte < 20 mV sein

**Sekundär (bei Nicht-Bestätigung von H1):**
- Motor-Draht-Lötstellen nachlöten (Motor+ und Motor−)
- Q1 Lötstellen visuell und mit Lupe prüfen

---

## Messung mit stärkstem Erkenntnisgewinn

**Messung 1: Spannungsdifferenz J1-Batt(+) ↔ VCC-Rail unter Motorlast**

- Bestätigt oder widerlegt H1 (85 %-Hypothese) in einer einzigen Messung
- Erfordert nur Standard-Multimeter im DC-mV-Modus
- Differenz > 100 mV = H1 bestätigt → direkt zur Reparatur

---

## Offene Punkte

| Nr. | Punkt | Handlungsbedarf |
|-----|-------|-----------------|
| 1 | U1 Typ nicht identifiziert → kein Datenblatt | Akzeptabel – UVLO-Schwelle kann empirisch ermittelt werden |
| 2 | D1 Marking "ED 53A" nicht eindeutig | Gering – D1 ist nicht fehlerverdächtig |
| 3 | Passive Bauteilwerte nicht ablesbar | Gering – für aktuelle Fehlersuche nicht relevant |
| 4 | Q1 exakter Typ unbekannt | Mittel – bei Verdacht auf MOSFET-Defekt: Auslöten und einzeln prüfen |

---

## Gesamtbewertung

Die Symptomkonstellation (instabil, intermittierend, korreliertmit mechanischer Einwirkung auf Batteriestecker, Leerlauf-Spannung OK, unter Last defekt) deutet mit **hoher Wahrscheinlichkeit** auf einen **Übergangswiderstand im Versorgungspfad am Batteriestecker J1** hin. Dies ist ein typischer und häufiger Ausfallmechanismus bei batteriebetriebenen Geräten mit mechanischer Steckerbelastung.

Die empfohlene Messung 1 kann diesen Verdacht in wenigen Minuten bestätigen. Eine Reparatur durch Nachlöten wäre dann mit geringem Aufwand möglich.
