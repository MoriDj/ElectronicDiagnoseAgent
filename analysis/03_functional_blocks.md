# 03 Funktionsblöcke – Functional Blocks

**Basis:** 01_image_observations.md, 02_component_inventory.md
**Methode:** Ableitung aus sichtbarer Bauteilplatzierung + Leiterbahnverlauf + ET-Wissen

---

## Beobachtete Topologie

Das Board ist **länglich** aufgebaut mit klarer funktionaler Zonierung:
- **Links:** Motoranschluss + Freilaufdiode + Schalttransistor + Taster
- **Mitte:** Controller-IC (U1) + passive Beschaltung + Display
- **Rechts:** Batterieanschluss + Ladeelektronik

Diese Anordnung deutet auf einen **Single-Chip-Ansatz** hin: Ein Controller-IC (U1) steuert Motoransteuerung, Ladezustandsüberwachung und Display-Ausgabe. [ET-Wissen]

---

## Vermutete Funktionsblöcke

### Block 1: Energieversorgung (Batterie)
| Parameter | Wert / Beobachtung |
|-----------|---------------------|
| Bauteile | J1 (Batteriestecker), diverse C (Stütz-Elkos/Kerkos) |
| Spannung | 3,7–4,2 V (Li-Ion Single-Cell) |
| Pfad | J1 Batt(+) → VCC-Rail → U1, Q1, DISP1 / J1 Batt(−) → GND-Rail |
| Anmerkung | 2× Batt(+)-Pads sichtbar → evtl. redundante Kontaktierung oder Sense-Leitung |

### Block 2: Ladeelektronik
| Parameter | Wert / Beobachtung |
|-----------|---------------------|
| Bauteile | J2 (Ladebuchse), vermutlich integriert in U1 oder separate Ladesteuerungs-Teile |
| Pfad | J2 → Ladeschaltung (intern U1 oder diskret) → J1 Batt(+) |
| Anmerkung | Keine separate Lade-IC-Markierung sichtbar → vermutlich **in U1 integriert** [Bild + ET-Wissen] |

### Block 3: Steuerung / Controller
| Parameter | Wert / Beobachtung |
|-----------|---------------------|
| Bauteile | U1 (QFN "9922/513E"), Y1 (Quarz "25M"), div. R/C |
| Funktion | Tastereingabe verarbeiten, MOSFET-Gate steuern, Ladezustand überwachen, Display ansteuern |
| Pfad | SW1 → U1 (GPIO) / U1 (GPIO) → Q1 Gate |
| Anmerkung | Zentraler IC – alles hängt von U1 ab |

### Block 4: Motoransteuerung (Leistungspfad)
| Parameter | Wert / Beobachtung |
|-----------|---------------------|
| Bauteile | Q1 (N-Channel MOSFET), D1 (Freilaufdiode), M1 (Motor) |
| Topologie | **Low-Side-Switch** (typisch bei N-Channel MOSFET) |
| Pfad | Batt(+) → Motor (+) → Motor → Motor (−) → Q1 Drain → Q1 Source → GND |
| Gate-Steuerung | U1 GPIO → (ggf. Vorwiderstand) → Q1 Gate |
| Freilaufpfad | D1: Kathode an Motor (+) / Batt(+), Anode an Motor (−) / Q1 Drain |
| Anmerkung | D1 schützt Q1 vor Induktionsspitzen beim Abschalten [ET-Wissen] |

### Block 5: Anzeige (Display)
| Parameter | Wert / Beobachtung |
|-----------|---------------------|
| Bauteile | DISP1 (LCD unter Metallrahmen) |
| Funktion | Batterie-Ladestandsanzeige |
| Pfad | U1 (Segment-Ausgänge) → DISP1 |
| Anmerkung | LCD-Segmente direkt von U1 angesteuert (dedizierte LCD-Pins bei solchen Controller-ICs üblich) |

### Block 6: Benutzereingabe
| Parameter | Wert / Beobachtung |
|-----------|---------------------|
| Bauteile | SW1 (Taster) |
| Pfad | SW1 → Pull-Up/Pull-Down-R → U1 (GPIO-Input) |
| Anmerkung | Einmaliger Tastendruck = Toggle On/Off (vermutlich Software-Entprelllung in U1) |

---

## Wahrscheinlicher Strompfad (Motor-Betrieb)

```
Batt(+) ──→ Motor(+) ──→ [Motor M1] ──→ Motor(−) ──→ Q1 Drain
  J1                                                      │
                                                      Q1 Source
                                                          │
Batt(−) ←──────────────────── GND ←──────────────────────┘
                                          ↑
                                    U1 GPIO → Q1 Gate (HIGH = Motor EIN)
```

**Freilaufdiode D1:** parallel zum Motor, Kathode an Batt(+)/Motor(+), Anode an Motor(−)/Q1 Drain [ET-Wissen]

---

## Kritische Knoten (potenzielle Fehlerquellen)

| Knoten | Beschreibung | Risiko |
|--------|-------------|--------|
| **K1** | J1 Batteriestecker → VCC-Rail (Lötstellen) | **HOCH** – Wackeln am Stecker beeinflusst Symptom direkt |
| **K2** | Motor(−) Lötstelle → Q1 Drain (Leiterübergang) | **HOCH** – Strompfad unter Last, große Lötklumpen sichtbar |
| **K3** | Q1 Source → GND-Rail | MITTEL – SOT-23 Lötfüße evtl. gerissen |
| **K4** | U1 GPIO → Q1 Gate (Steuerleitung) | MITTEL – wenn Gate-Signal instabil, schaltet MOSFET nicht sauber |
| **K5** | SW1 Lötstellen | MITTEL – mechanisch beanspruchtes Bauteil |
| **K6** | Motor(+) Lötstelle → Batt(+) Rail | MITTEL – Draht direkt angelötet |

---

## Offene Unsicherheiten

1. **Ob Q1 ein Low-Side- oder High-Side-Switch ist:** Low-Side ist bei N-Channel MOSFET Standard und wahrscheinlich, aber ohne Schaltplan nicht zu 100 % bestätigt. [ET-Wissen + Bild]
2. **Ob die Ladeelektronik in U1 integriert ist** oder ein weiteres, verdecktes Bauteil existiert (z. B. unter Display-Rahmen)
3. **Leiterfahrführung in Innenlagen:** Bei einem 2-Lagen-Board könnten unsichtbare Verbindungen unter dem Lötstopplack verlaufen
4. **Gate-Vorwiderstand:** Nicht sicher identifizierbar, könnte R1 ("1K+") sein

## Nächste Aktionen

1. → **Phase 4**: Fehlerhypothesen auf Basis der kritischen Knoten K1–K6
2. → Prüfen, ob Strompfad Motor(−) → Q1 Drain tatsächlich über die sichtbaren großen Lötklumpen läuft
