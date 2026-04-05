# 01 Bildsichtung – Image Observations

**Board-Bezeichnung:** HS70_V1.2 [Bild]
**Versorgung:** ca. 3,8 V Batterie (Li-Ion Single-Cell) [Messung]
**Gerät:** Rasiermaschine mit Ladeelektronik und Motoransteuerung

---

## Beobachtungen – Vorderseite

| Nr. | Beobachtung | Position | Evidenz |
|-----|-------------|----------|---------|
| V1 | Zwei angelötete Drähte – **Motor (+)** oben, **Motor (−)** unten | Linker Rand | [Bild] |
| V2 | SMD-Bauteil nahe Motoranschluss, annotiert als **Freilaufdiode**, Kathode Richtung Motor (+) | Links oben | [Bild] |
| V3 | Bauteil mit Marking **"ED 53A"** (oder ähnlich) direkt neben Freilaufdiode | Links oben | [Bild] |
| V4 | LCD-Segment-Display unter Metallrahmen – **Ladestandsanzeige** | Links-Mitte | [Bild] |
| V5 | Mehrere SMD-Bauteile (Widerstände/Kondensatoren) im Mittelbereich, z. T. Marking **"1K+"** sichtbar | Mitte | [Bild] |
| V6 | **N-Channel MOSFET** (größeres Gehäuse, SOT-223 oder ähnlich) mit annotierten Pins: **Source, Drain, Gate** | Rechts-Mitte | [Bild] |
| V7 | Ladebereich (**Ladeseite**) mit Kontaktpads/Ladebuchse | Rechter Rand | [Bild] |
| V8 | Boarding-Text **"HS70_V1.2"** | Unterer Rand links | [Bild] |
| V9 | Schriftzug **"iqp"** (oder ähnlich) nahe Oberkante rechts – unklar ob Bauteilmarking oder Board-Annotation | Oben rechts | [Bild] |
| V10 | Mehrere SMD-Bauteile am unteren Rand (kleine Gehäuse, 0402–0603) | Unterer Rand | [Bild] |
| V11 | Sichtbare Leiterbahnen verlaufen vom Motorbereich über die Mitte Richtung MOSFET und Ladeseite | Gesamtes Board | [Bild] |
| V12 | Lötstellen an den Motordrähten zeigen relativ große Lötzinn-Ansammlungen – optisch leicht unregelmäßig | Links | [Bild] |

## Beobachtungen – Rückseite

| Nr. | Beobachtung | Position | Evidenz |
|-----|-------------|----------|---------|
| R1 | **Motor (−)** Draht oben links, **Motor (+)** Draht unten links | Linker Rand | [Bild] |
| R2 | **N-Channel MOSFET** (SOT-23 Gehäuse) oben links, annotiert mit **Gate, Drain, Source** | Oben links | [Bild] |
| R3 | **Gelber Taster** (Taktschalter / Push-Button) – Ein/Aus-Funktion | Links-Mitte | [Bild] |
| R4 | Größerer **QFN-IC** im Zentrum mit Markings: Zeile 1 ca. **"9922"**, Zeile 2 ca. **"513E"** | Mitte | [Bild] |
| R5 | Bauteil mit Marking **"25M"** – vermutlich Quarz/Keramikresonator (25 MHz?) | Unterhalb QFN-IC | [Bild] |
| R6 | Batterieanschlüsse rechts: **Batt (+)** × 2 Pads, **Batt (−)** × 1 Pad | Rechter Rand | [Bild] |
| R7 | **Ladestecker-Seite** rechts außen mit Buchse/Kontaktpins | Rechter Rand | [Bild] |
| R8 | Datumsaufdruck oder Board-Revision **"08/90"** (oder ähnlich) | Rechts oben | [Bild] |
| R9 | Text **"Monitor"** am unteren rechten Rand – möglicherweise Testpunkt-Bezeichnung oder Funktionsbereich | Unten rechts | [Bild] |
| R10 | Verschiedene SMD-Widerstände/Kondensatoren verteilt | Gesamte Rückseite | [Bild] |
| R11 | Lötstellen am **Batteriestecker** zeigen mechanische Belastungsspuren – Pads optisch beansprucht | Rechts | [Bild] |
| R12 | Leiterbahnen vom Taster zum QFN-IC und vom QFN-IC zum MOSFET-Bereich sichtbar | Mitte-Links | [Bild] |

## Zuordnung Vorder-/Rückseite

Das Board wurde für die Rückseiten-Aufnahme um die **horizontale Achse** gedreht (links bleibt links). Daraus folgt:
- **Vorderseite rechts** (Ladeseite, großer MOSFET) = **Rückseite rechts** (Batteriestecker, Ladebuchse)
- **Vorderseite links** (Motor) = **Rückseite links** (Motor, Taster, SOT-23 MOSFET)

**Hypothese:** Der auf der Vorderseite sichtbare größere MOSFET (SOT-223) und der auf der Rückseite sichtbare kleinere MOSFET (SOT-23) könnten dasselbe Bauteil sein (Durchkontaktierung) oder zwei verschiedene FETs. [Unsicherheit: mittel]

## Mechanische Auffälligkeiten

| Stelle | Beobachtung | Risiko-Einschätzung |
|--------|-------------|---------------------|
| Motor-Lötstellen (V12) | Große Lötzinn-Klumpen, leicht ungleichmäßig | Mittel – potentielle kalte Lötstelle |
| Batteriestecker-Pads (R11) | Mechanische Belastungsspuren sichtbar | **Hoch** – Wackelkontakt-Symptom passt direkt |
| Taster (R3) | Optisch unauffällig | Gering |
| MOSFET-Lötfüße | Optisch unauffällig, aber unter Lupe prüfen | Mittel |

## Unsicherheiten

1. Exakte Typenbezeichnung des QFN-ICs: "9922 / 513E" ist nicht eindeutig lesbar → Recherche nötig
2. Bauteil "ED 53A" nahe Motor: Typ unklar (Diode? Transistor? Spannungsregler?)
3. Marking "iqp": Bauteil oder Board-Text?
4. Marking "25M": Quarz, Keramikresonator oder SMD-Bauteil mit Wertangabe?
5. Ob Vorder- und Rückseitenbilder exakt denselben MOSFET oder zwei separate FETs zeigen
6. Gesamtzahl der SMD-Passivbauteile im Mittelbereich – bei Foto-Auflösung einzelne Werte nicht lesbar

## Nächste Aktionen

1. → **Phase 2**: Bauteilinventar mit IDs erstellen
2. → Marking "9922 / 513E" gezielt recherchieren (Haupt-IC)
3. → Marking "ED 53A" recherchieren
4. → Physische Prüfung der Batteriestecker-Lötstellen mit Lupe
