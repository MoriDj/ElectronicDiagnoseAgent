# 02 Bauteilinventar – Component Inventory

**Quelle:** Bildsichtung Vorderseite + Rückseite (HS70_V1.2)
**Hinweis:** Bauteile ohne sichtbare Referenzbezeichner erhalten eigene IDs (C01, C02, …).

---

## Hauptbauteile

| ID | Seite | Position | Sichtbares Marking | Vermuteter Typ | Vermutete Funktion | Sicherheit |
|----|-------|----------|--------------------|----------------|--------------------|------------|
| Q1 | VS + RS | VS: Rechts-Mitte / RS: Oben-Links | – (kein Marking lesbar) | N-Channel MOSFET (SOT-223 oder SOT-23) | Motor-Schalttransistor (Low-Side-Switch) | **hoch** |
| U1 | RS | Mitte | "9922" / "513E" | QFN-IC, Controller/SoC | Haupt-Steuer-IC (Motor, Ladung, Display) | **mittel** |
| D1 | VS | Links oben, nahe Motor (+) | "ED 53A" (o. ä.) | SMD-Diode (Schottky?) | Freilaufdiode Motor | **mittel** |
| SW1 | RS | Links-Mitte | – (gelbe Kappe) | Taktschalter / Pushbutton | Ein/Aus-Taster | **hoch** |
| Y1 | RS | Unterhalb U1 | "25M" | Quarz oder Keramikresonator | Taktquelle für U1 (25 MHz?) | **mittel** |
| DISP1 | VS | Links-Mitte | – | LCD-Segment-Display (unter Metallrahmen) | Batterie-Ladestandsanzeige | **hoch** |
| J1 | RS | Rechter Rand | – | Batteriestecker / Lötpads | Batterieanschluss (Batt+, Batt+, Batt−) | **hoch** |
| J2 | VS + RS | Rechter Rand ("Ladeseite") | – | Ladebuchse / Kontaktpins | Ladeeingang (extern) | **hoch** |
| M1 | VS + RS | Linker Rand (Drähte) | – | DC-Motor (extern, angelötet) | Rasierer-Antrieb | **hoch** |

## Passive SMD-Bauteile (soweit erkennbar)

| ID | Seite | Position | Sichtbares Marking | Vermuteter Typ | Vermutete Funktion | Sicherheit |
|----|-------|----------|--------------------|----------------|--------------------|------------|
| R1 | VS | Mitte | "1K+" (o. ä.) | SMD-Widerstand (0603) | Strombegrenzung oder Pull-Up/-Down | **mittel** |
| C01 | VS | Nahe MOSFET | – | SMD-Kondensator | Abblockkondensator / Filterung | **niedrig** |
| C02 | RS | Nahe U1 | – | SMD-Kondensator | VCC-Stützung für Controller | **niedrig** |
| R02–R05 | RS | Verteilt, nahe U1 | – (diverse) | SMD-Widerstände (0402–0603) | Diverse Pull-Ups, Vorwiderstände, Spannungsteiler | **niedrig** |
| C03–C05 | VS+RS | Verteilt | – | SMD-Kondensatoren | Nicht zuordenbar ohne Schaltplan | **niedrig** |

## Unbekannte / Nicht zuordenbare Bauteile

| ID | Seite | Position | Sichtbares Marking | Beobachtung |
|----|-------|----------|--------------------|-------------|
| X1 | VS | Oben rechts | "iqp" (o. ä.) | Unklar ob Bauteil-Marking oder Board-Siebdruck |
| X2 | RS | Unten rechts | "Monitor" | Vermutlich Testpunkt-Label, kein Bauteil |
| X3 | RS | Rechts oben | "08/90" | Datumsaufdruck (Produktionsdatum?) |

## Zusammenfassung

- **9 Hauptbauteile** sicher bis mittel identifiziert
- **~10 passive SMD-Bauteile** sichtbar, Werte überwiegend nicht ablesbar
- **3 unklare Markings** (X1–X3) → Recherche in Phase 6
- **Kritische Bauteile für Fehlerhypothese:** Q1 (MOSFET), J1 (Batteriestecker), SW1 (Taster), Motor-Lötstellen

## Unsicherheiten

1. Q1: Exakter MOSFET-Typ unbekannt; zwei Gehäuse-Darstellungen (VS: groß, RS: klein) – möglicherweise dasselbe Bauteil von beiden Seiten, oder zwei getrennte FETs
2. U1: QFN-Marking "9922/513E" nicht eindeutig → Recherche erforderlich
3. D1: "ED 53A" – Schottky-Diode wahrscheinlich, aber alternativer Typ nicht auszuschließen
4. Y1: "25M" – Quarz plausibel, könnte aber auch Induktivität oder Keramikresonator sein
5. Passive Bauteile: Werte bei vorhandener Auflösung nicht ablesbar

## Nächste Aktionen

1. → **Phase 3**: Funktionsblöcke und Strompfade ableiten
2. → Phase 6: Gezielt "9922 513E QFN", "ED 53A" und "25M SMD" recherchieren
