# 06 Recherche-Ergebnisse – Research Findings

**Basis:** 02_component_inventory.md, Web-Recherche (SMD-Marking-Datenbanken, Datenblätter)
**Hinweis:** Direkte Google-Suche war blockiert. Ergebnisse stammen aus SMD-Marking-Datenbanken und ET-Wissen.

---

## Sicher belegt

| Bauteil | Ergebnis | Quelle |
|---------|----------|--------|
| D1 (Marking "ED") | SMD-Marking "ED" entspricht in der yooneed-Datenbank: **Zener-Dioden** (z. B. MMSZ4713, 30 V) in SOD-123/SOD-323 | [Recherche] |
| D1 – Interpretation | Eine 30-V-Zener-Diode passt **nicht** als klassische Freilaufdiode (die wäre Schottky). Mögliche Erklärungen: (a) TVS-Schutzdiode gegen Induktionsspitzen, (b) Marking falsch abgelesen, (c) anderer Hersteller mit "ED"-Code für Schottky | [ET-Wissen + Recherche] |
| Q1 (N-Channel MOSFET) | Für diese Applikation (3,7 V Li-Ion, Motoransteuerung) sind typisch: **Si2302**, **AO3400**, **2N7002** (SOT-23) oder **AO3401** (SOT-223). Alle haben R_DS(on) < 100 mΩ bei V_GS = 2,5–4,5 V | [ET-Wissen] |
| SW1 (Taster) | Standard-Taktschalter 6×6 mm mit gelber Kappe. Typ-unspezifisch, aber universell austauschbar | [Bild + ET-Wissen] |

## Wahrscheinlich

| Bauteil | Vermutung | Begründung | Konfidenz |
|---------|-----------|------------|-----------|
| U1 (QFN "9922 / 513E") | **Proprietärer ASIC** oder **chinesischer Lade-/Motor-Controller** | Kein Datenblatt unter "9922 513E" auffindbar. Viele günstige Rasierer nutzen Custom-ICs, die Motor-PWM, Ladesteuerung und LCD-Ansteuerung in einem Chip vereinen. Board-Rev. "HS70_V1.2" deutet auf ein spezifisches Produktdesign hin. | **mittel** |
| Y1 (Marking "25M") | **Keramikresonator oder Quarz, 25 MHz** | "25M" ist eine verbreitete Kurzbezeichnung für 25-MHz-Taktquellen. Passt als Systemtakt für einen einfachen Mikrocontroller. | **mittel-hoch** |
| U1 – alternative Vermutung | Könnte ein **OTP-Mikrocontroller** sein (z. B. aus der Holtek HT66/HT68-Serie oder Padauk-Familie), die häufig in Personal-Care-Geräten eingesetzt werden | [ET-Wissen] | **mittel** |
| R1 ("1K+") | **1 kΩ Widerstand** – möglicherweise Gate-Vorwiderstand für Q1 oder Pull-Up/-Down am Tastereingang | Marking "1K+" deutet auf Wert + Toleranzkennzeichnung hin | **mittel** |

## Unklar

| Bauteil | Problem | Status |
|---------|---------|--------|
| D1 – Marking "ED 53A" | Die nachgestellte "53A" konnte nicht zugeordnet werden. Möglicherweise Datumscode oder Lotnummer. Alternative: Marking korrupt abgelesen (Foto-Auflösung grenzwertig). | **Offen** – physische Inspektion mit Lupe empfohlen |
| X1 ("iqp") | Kein Treffer in SMD-Datenbanken. Vermutlich Board-Siebdruck, kein Bauteil-Marking. | **Offen** – nicht fehlerkritisch |
| X3 ("08/90") | Wahrscheinlich Produktionsdatum (August 1990 oder 2008, KW 90?). Keine technische Relevanz für Fehlersuche. | **Abgeschlossen** |
| Passive Bauteile (C01–C05, R02–R05) | Werte nicht ablesbar. Ohne Schaltplan oder Auslöten kein weiteres Vorgehen möglich. | **Offen** – nicht fehlerkritisch in erster Iteration |

---

## Technische Schlussfolgerungen aus Recherche

### 1. MOSFET-Dimensionierung (Q1)
Typische N-Channel MOSFETs für diese Applikation: [ET-Wissen]

| Parameter | Si2302 | AO3400 | 2N7002 |
|-----------|--------|--------|--------|
| V_DS max | 20 V | 30 V | 60 V |
| I_D max | 2,6 A | 5,7 A | 0,115 A |
| R_DS(on) @ V_GS=2,5 V | 85 mΩ | 44 mΩ | ~5 Ω |
| R_DS(on) @ V_GS=4,5 V | 50 mΩ | 28 mΩ | ~2 Ω |
| Gehäuse | SOT-23 | SOT-23 | SOT-23 |

**Hinweis:** 2N7002 ist unterdimensioniert für Motorlast (max. 115 mA) und hat hohen R_DS(on). Wenn Q1 ein 2N7002 ist, könnte bereits der normale Motorstrom zu hohem Spannungsabfall über Drain-Source führen. Si2302 oder AO3400 sind die wahrscheinlicheren Kandidaten.

### 2. Erwartete Motor-Parameter
Kleiner DC-Motor eines Rasierers: typ. 200–800 mA Betriebsstrom, bis zu 1,5 A Anlaufstrom. [ET-Wissen]
Bei Si2302 (R_DS(on) = 50 mΩ @ 4,5 V): Spannungsabfall bei 500 mA ≈ 25 mV → vernachlässigbar.
Bei 2N7002: Spannungsabfall bei 500 mA → unmöglich, da I_D max = 115 mA.

### 3. Freilaufdiode D1
Unabhängig vom exakten Typ: Die Diode muss den Motorstrom kurzzeitig übernehmen können (200–800 mA). Eine 30-V-Zener wäre dafür technisch ungewöhnlich, aber als TVS-Schutz zusätzlich zur Body-Diode des MOSFETs nicht auszuschließen.

---

## Nächste Aktionen

1. → **Phase 7**: Diagnose-Update mit Integration der Rechercheergebnisse
2. → Falls Zugang zum Board: D1-Marking mit Lupe verifizieren
3. → Im Messplan (Messung 5): R_DS(on)-Grenzwert auf ≤ 200 mV bei Motorlast setzen (entspricht ~50 mΩ MOSFET)
