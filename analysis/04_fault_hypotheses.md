# 04 Fehlerhypothesen – Fault Hypotheses

**Basis:** 01–03 (Bildsichtung, Inventar, Funktionsblöcke)
**Symptom-Zusammenfassung:**
- Motor läuft meistens nicht bei Tastendruck
- Gelegentliches kurzes Zucken (Spannung kommt kurz und fällt ab)
- Nach Wackeln am Batteriestecker funktioniert es manchmal
- Verhalten instabil und zufällig
- Batteriespannung 3,7 V gemessen, auch auf Board-Pins vorhanden
- Motor separat getestet → funktioniert
- Im Gesamtsystem unter Last nicht zuverlässig

---

## Hypothese 1: Kalte Lötstelle / Übergangswiderstand am Batteriestecker (J1)

| Kriterium | Bewertung |
|-----------|-----------|
| Technische Plausibilität | **hoch** |
| Symptom-Übereinstimmung | **hoch** |
| Typische Ausfallwahrscheinlichkeit | **hoch** |
| Prüfaufwand | **gering** |
| Erkenntnisgewinn | **hoch** |

- **Technische Begründung:** Batteriestecker-Lötstellen (J1, Knoten K1) unterliegen mechanischer Belastung durch wiederholtes Einsetzen/Herausnehmen der Batterie. Ein Haarriss oder kalte Lötstelle erzeugt einen Übergangswiderstand, der im Leerlauf noch ausreicht (3,7 V messbar), unter Motorlast aber zum Spannungseinbruch führt. [Bild + ET-Wissen]
- **Dafür spricht:**
  - Wackeln am Batteriestecker verändert das Verhalten → direkte Korrelation [Messung]
  - Batteriestecker-Pads zeigen optisch mechanische Belastungsspuren (R11) [Bild]
  - Spannung im Leerlauf OK, unter Last Einbruch → klassisch für Übergangswiderstand [ET-Wissen]
  - Kurzes Zucken = Motorstrom drückt Spannung unter Schwelle, MOSFET/Controller schaltet ab [ET-Wissen]
- **Dagegen spricht:**
  - Spannung "liegt auf Board-Pins an" → aber Leerlauf-Messung sagt wenig über Verhalten unter Last [ET-Wissen]
- **Priorität:** **1 (höchste)**
- **Schnellste Prüfhandlung:** Spannungsmessung direkt an J1 Batt(+)-Pad vs. VCC-Rail während Motorlast (Taster gedrückt). Differenz > 0,3 V bestätigt Übergangswiderstand.

---

## Hypothese 2: Kalte Lötstelle / Riss an Motor-Lötstellen (Motor−/Motor+)

| Kriterium | Bewertung |
|-----------|-----------|
| Technische Plausibilität | **hoch** |
| Symptom-Übereinstimmung | **mittel** |
| Typische Ausfallwahrscheinlichkeit | **hoch** |
| Prüfaufwand | **gering** |
| Erkenntnisgewinn | **hoch** |

- **Technische Begründung:** Die Motor-Drähte sind direkt auf Lötpads gelötet (V12). Motorvibration erzeugt mechanische Dauerbelastung auf diese Lötstellen. Ein Haarriss führt zu intermittierender Unterbrechung oder Übergangswiderstand im Leistungspfad. [Bild + ET-Wissen]
- **Dafür spricht:**
  - Sichtbar große, leicht unregelmäßige Lötzinn-Ansammlungen (V12) [Bild]
  - Motor erzeugt im Betrieb Vibrationen → mechanische Belastung der Lötstellen [ET-Wissen]
  - Intermittierendes Verhalten passt zu Haarriss [ET-Wissen]
- **Dagegen spricht:**
  - Wackeln am *Batteriestecker* (nicht am Motor) löst das Problem → eher J1-Problem [Messung]
  - Motor separat funktionsfähig → Motorwicklung selbst intakt [Messung]
- **Priorität:** **2**
- **Schnellste Prüfhandlung:** Durchgangsprüfung (spannungslos) Motor(+)-Pad → Motor(−)-Pad über Motor. Leichtes Wackeln an den Drähten während Durchgangsmessung → Unterbrechungs-Piep fällt aus = Riss bestätigt.

---

## Hypothese 3: MOSFET Q1 defekt oder Gate-Ansteuerung instabil

| Kriterium | Bewertung |
|-----------|-----------|
| Technische Plausibilität | **mittel** |
| Symptom-Übereinstimmung | **mittel** |
| Typische Ausfallwahrscheinlichkeit | **mittel** |
| Prüfaufwand | **mittel** |
| Erkenntnisgewinn | **hoch** |

- **Technische Begründung:** Wenn Q1 einen hohen R_DS(on) entwickelt hat (thermischer/elektrischer Schaden), fällt bei Motorstrom zu viel Spannung über Drain-Source ab. Alternativ: Instabiles Gate-Signal durch kalte Lötstelle am Gate-Pin oder fehlerhaften Vorwiderstand → MOSFET öffnet nur kurz/unvollständig. [ET-Wissen]
- **Dafür spricht:**
  - Kurzes Zucken passt zu: Gate HIGH → MOSFET leitet kurz → Spannungseinbruch → Controller sieht UVLO → schaltet Gate ab [ET-Wissen]
  - Wenn Q1-Lötstellen gerissen sind, entstünde intermittierendes Schalten [ET-Wissen]
- **Dagegen spricht:**
  - Wackeln am Batteriestecker hilft → deutet eher auf Versorgungsproblem als auf MOSFET-Defekt [Messung]
  - Ein komplett defekter MOSFET würde nie funktionieren (tut er aber manchmal) [ET-Wissen]
- **Priorität:** **3**
- **Schnellste Prüfhandlung:** Gate-Spannung an Q1 messen (DC-Volt) bei gedrücktem Taster. Erwartung: stabile Spannung nahe VCC (3,3–3,7 V). Wenn instabil/zu niedrig: Gate-Ansteuerungsproblem. Danach spannungslos: Drain-Source Widerstand im ausgeschalteten Zustand → sollte hochohmig sein (MOhm).

---

## Hypothese 4: Tasterproblem (SW1 Kontaktprellen / Kontaktverschleiß)

| Kriterium | Bewertung |
|-----------|-----------|
| Technische Plausibilität | **mittel** |
| Symptom-Übereinstimmung | **gering** |
| Typische Ausfallwahrscheinlichkeit | **mittel** |
| Prüfaufwand | **gering** |
| Erkenntnisgewinn | **mittel** |

- **Technische Begründung:** Verschlissene Taktschalter können Kontaktprobleme zeigen: Signal zu kurz anliegend, oder Toggle-Logik in U1 interpretiert doppeltes Prellen als Ein+Aus. [ET-Wissen]
- **Dafür spricht:**
  - Mechanisches Bauteil, prinzipiell verschleißanfällig [ET-Wissen]
- **Dagegen spricht:**
  - Wackeln am Batteriestecker (nicht am Taster) verändert Verhalten → kein Tasterproblem [Messung]
  - Symptom ist "Motor startet nicht" statt "Motor dreht an und geht sofort aus nach Loslassen" [Messung]
  - Optisch unauffällig [Bild]
- **Priorität:** **4**
- **Schnellste Prüfhandlung:** Spannungslos: Durchgangsprüfung über SW1 bei gedrücktem Taster. Muss stabil niederohmig sein.

---

## Hypothese 5: Controller U1 Unterspannungserkennung (UVLO) zu empfindlich / Reset-Problem

| Kriterium | Bewertung |
|-----------|-----------|
| Technische Plausibilität | **mittel** |
| Symptom-Übereinstimmung | **mittel** |
| Typische Ausfallwahrscheinlichkeit | **gering** |
| Prüfaufwand | **hoch** |
| Erkenntnisgewinn | **mittel** |

- **Technische Begründung:** Wenn der Übergangswiderstand (Hypothese 1 oder 2) gerade an der Schwelle liegt, fällt die VCC am Controller unter seinen UVLO-Threshold, sobald der Motor Strom zieht. U1 geht in Reset, Gate-Signal fällt → Motor stoppt → Spannung erholt sich → U1 startet neu, aber Motor ist "aus". Das erklärt das "Zucken". [ET-Wissen]
- **Dafür spricht:**
  - Symptom "zuckt kurz" = klassischer UVLO-Zyklus [ET-Wissen]
  - Würde zusammen mit Hypothese 1 oder 2 als Verstärkungsmechanismus wirken
- **Dagegen spricht:**
  - Eigentlich kein eigenständiger Fehler, sondern Folge eines Überganswiderstands
  - Batterie mit 3,7 V weit über typischem UVLO für 3,3 V-Controller
- **Priorität:** **5** (kein eigenständiger Primärfehler, aber erklärt die Symptomverstärkung)
- **Schnellste Prüfhandlung:** VCC direkt an U1 (VCC-Pin) unter Motorlast messen. Wenn < 2,8 V bei Tastendruck → UVLO bestätigt als Sekundäreffekt.

---

## Fehlerbaum (Text-Darstellung)

```
Symptom: Motor startet nicht zuverlässig, zuckt kurz
│
├── Spannungsabfall unter Last?
│   ├── JA → Übergangswiderstand im Versorgungspfad
│   │   ├── Batteriestecker J1 (Hypothese 1) ★★★
│   │   ├── Motor-Lötstellen (Hypothese 2) ★★
│   │   └── MOSFET Q1 Lötstellen/R_DS(on) (Hypothese 3) ★★
│   │
│   └── Folge: UVLO-Reset an U1 (Hypothese 5) ★
│
├── Kein Spannungsabfall, aber Gate-Signal fehlt?
│   ├── Q1 Gate nicht angesteuert (Hypothese 3, Variante 2)
│   └── Taster SW1 defekt (Hypothese 4)
│
└── Mechanische Korrelation mit Wackeln?
    ├── JA → J1 oder Motor-Lötstelle (H1, H2) ★★★
    └── NEIN → Q1 oder U1 intern (H3, H5) ★
```

---

## Priorisierte Übersicht

| Prio | Hypothese | Knoten | Symptom-Match | Prüfaufwand |
|------|-----------|--------|---------------|-------------|
| **1** | Kalte Lötstelle / Übergangswiderstand Batteriestecker J1 | K1 | ★★★ | gering |
| **2** | Kalte Lötstelle Motor-Drähte | K2, K6 | ★★ | gering |
| **3** | MOSFET Q1 defekt / Gate instabil | K3, K4 | ★★ | mittel |
| **4** | Taster SW1 Kontaktproblem | K5 | ★ | gering |
| **5** | UVLO / Reset U1 (Sekundäreffekt) | – | ★★ | hoch |

## Nächste Aktionen

1. → **Phase 5**: Messplan in exakt dieser Priorisierungsreihenfolge erstellen
2. → Phase 6: MOSFET-Typ recherchieren, um R_DS(on)-Sollwert zu kennen
