# 07 Diagnose-Update – Diagnosis Update

**Basis:** Phasen 01–06 integriert
**Status:** Vor Messergebnissen – rein analytische Verdichtung

---

## Zusammenführung aller Evidenzen

| Evidenzquelle | Kernaussage | Auswirkung auf Hypothesen |
|---------------|-------------|---------------------------|
| Symptom "Wackeln am Batt-Stecker hilft" | Direkte mechanische Korrelation mit J1 | **H1 stark bestätigt** |
| Batteriespannung 3,7 V messbar auf Board | Leerlauf-Messung OK → Übergangswiderstand erst unter Last wirksam | H1 weiterhin plausibel (kein Widerspruch) |
| Motor separat funktionsfähig | Motor-Wicklung intakt | Schließt Motordefekt aus, stützt H1/H2/H3 |
| "Zuckt kurz" | Strom fließt kurzzeitig → Spannung bricht ein → Abschaltung | Passt zu H1 + H5 (UVLO-Kaskade) |
| Board optisch: Batt-Stecker mechanisch beansprucht (R11) | Sichtbare Stressindikatoren an J1-Pads | **H1 stark bestätigt** [Bild] |
| Board optisch: Motor-Lötstellen unregelmäßig (V12) | Potentielle kalte Lötstellen | H2 gestützt [Bild] |
| Recherche: MOSFET wahrscheinlich Si2302/AO3400 | Niedriger R_DS(on) → MOSFET selbst kaum Spannungsabfall | H3 (MOSFET defekt) etwas unwahrscheinlicher |
| Recherche: U1 vermutlich Custom-ASIC | Kein Datenblatt → UVLO-Schwelle unbekannt | H5 nicht quantifizierbar ohne Messung |

---

## Aktualisierte Hypothesen-Rangfolge

| Rang | Hypothese | Konfidenz nach Update | Änderung ggü. Phase 4 |
|------|-----------|----------------------|-----------------------|
| **1** | H1: Kalte Lötstelle / Übergangswiderstand Batteriestecker J1 | **sehr hoch** (85 %) | ↑ Bestätigt durch Symptomkorrelation + Bildbeobachtung |
| **2** | H2: Kalte Lötstelle Motor-Drähte | **mittel** (40 %) | → unverändert |
| **3** | H5: UVLO-Reset U1 als Sekundäreffekt von H1/H2 | **mittel** (50 % als Folge von H1) | ↑ Von Rang 5 auf 3, da der "Zuck"-Mechanismus gut durch UVLO erklärt wird |
| **4** | H3: MOSFET Q1 defekt / Gate instabil | **gering-mittel** (25 %) | ↓ Recherche zeigt: typische MOSFETs für diese Applikation sind robust. Wahrscheinlicher als Primärfehler nur, wenn Lötstellen an Q1 gerissen. |
| **5** | H4: Taster SW1 defekt | **gering** (10 %) | ↓ Keine Korrelation mit Wackel-Symptom |

---

## Wahrscheinlichstes Fehlerszenario (Synthese)

```
1. J1 Batt-Stecker-Lötstelle hat Haarriss (H1)
   → Übergangswiderstand: z.B. ~2–5 Ω
   
2. Im Leerlauf: 3.7 V * (R_Board / (R_Übergang + R_Board)) ≈ 3.7 V 
   → Spannung auf Board normal messbar ✓

3. Motor startet (Taster gedrückt):
   → Anlaufstrom ~1 A
   → Spannungsabfall am Übergangswiderstand: 1 A × 3 Ω = 3 V
   → VCC am Board: 3.7 V – 3 V = 0.7 V
   → U1 geht in UVLO-Reset (H5)
   → Gate Q1 geht LOW
   → Motor stoppt → "Zucken"

4. Nach Wackeln am Stecker:
   → Haarriss schließt temporär → R_Übergang ≈ 0
   → Motor läuft normal
```

**Dieses Modell erklärt alle gemeldeten Symptome vollständig.** [ET-Wissen]

---

## Kritische Lücken (was fehlt)

| Lücke | Benötigte Information | Wie schließen? |
|-------|----------------------|----------------|
| Tatsächlicher Spannungsabfall an J1 unter Last | Differenzmessung VCC-Stecker vs. VCC-Board | **Messung 1 + 2** (Phase 5) |
| U1 UVLO-Schwelle | Datenblatt U1 (nicht verfügbar) | Messung 7 oder empirisch: Board-VCC bei "Zucken" ablesen |
| R_DS(on) von Q1 | Typ-Bestimmung oder Direktmessung | Messung 5 |
| Zustand der Motor-Lötstellen | Visuelle Inspektion + Wackeltest unter Durchgangsprüfer | Messung 3 |

---

## Empfohlene nächste Schritte

1. **Sofort machbar (ohne Messgerät):** Batteriestecker-Lötstellen unter Lupe inspizieren. Auf Haarrisse, matte Oberflächen, oxidierte Pads achten.
2. **Erste Messung:** Messung 1 aus Phase 5 (Spannungsdifferenz J1 Batt+ ↔ VCC-Rail unter Motorlast).
3. **Falls H1 bestätigt:** Nachlöten der J1-Pads (Batt+, Batt−) mit frischem Lot und Flussmittel.
4. **Falls H1 nicht bestätigt:** Messung 3 (Motor-Lötstellen) und Messung 4–5 (MOSFET) durchführen.
