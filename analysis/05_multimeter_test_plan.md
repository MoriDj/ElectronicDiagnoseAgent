# 05 Multimeter-Messplan – Multimeter Test Plan

**Basis:** 04_fault_hypotheses.md (Priorität 1–5), 03_functional_blocks.md (Knoten K1–K6)
**Gerät:** Standard-Multimeter (DC-Volt, Widerstand, Durchgang, Diodentest)
**Prinzip:** Messungen mit höchstem Erkenntnisgewinn zuerst; Low-Effort vor High-Effort.

---

## Messung 1 – Spannungsabfall am Batteriestecker unter Last (Hypothese 1)

| Feld | Wert |
|------|------|
| **Messziel** | Übergangswiderstand am Batteriestecker J1 unter Motorlast nachweisen |
| **Messpunkte** | Rote Prüfspitze: direkt auf Batt(+)-Pad an J1 (Lötseite). Schwarze Prüfspitze: auf VCC-Rail weiter entfernt am Board (z. B. am nächsten VCC-Pad nahe U1) |
| **Messmodus** | DC-Spannung (mV-Bereich) |
| **Gerätestatus** | **Unter Spannung + Last** – Batterie angeschlossen, Taster gedrückt halten |
| **Erwartetes Ergebnis** | < 50 mV Differenz bei intakter Lötstelle |
| **Interpretation bei Abweichung** | > 100 mV → signifikanter Übergangswiderstand bestätigt. > 300 mV → sehr wahrscheinlich kalte Lötstelle als Primärursache. Bei > 500 mV: Spannungseinbruch reicht für UVLO an U1. |
| **Sicherheits-/Praxishinweis** | Batteriespannung max. 4,2 V – ungefährlich. Motor kann kurz anlaufen – Finger von drehenden Teilen fernhalten. |

---

## Messung 2 – Spannungsabfall am Batterie-GND unter Last (Hypothese 1, GND-Pfad)

| Feld | Wert |
|------|------|
| **Messziel** | Übergangswiderstand im GND-Pfad am Batteriestecker |
| **Messpunkte** | Rote Prüfspitze: Batt(−)-Pad an J1. Schwarze Prüfspitze: GND-Pad nahe Q1 Source |
| **Messmodus** | DC-Spannung (mV-Bereich) |
| **Gerätestatus** | **Unter Spannung + Last** |
| **Erwartetes Ergebnis** | < 50 mV |
| **Interpretation bei Abweichung** | > 100 mV → GND-Pfad-Übergangswiderstand. Summiert sich mit VCC-Pfad-Widerstand (Messung 1). |
| **Sicherheits-/Praxishinweis** | Wie Messung 1. |

---

## Messung 3 – Durchgang Motor-Lötstellen (Hypothese 2)

| Feld | Wert |
|------|------|
| **Messziel** | Intaktheit der Motor-Lötstellen und -Drähte prüfen |
| **Messpunkte** | Prüfspitze 1: Motor(+)-Pad auf PCB. Prüfspitze 2: Motor(−)-Pad auf PCB. (Misst Draht + Motorwicklung) |
| **Messmodus** | Durchgangsprüfung / Widerstand (Ohm) |
| **Gerätestatus** | **Spannungslos** – Batterie abklemmen! |
| **Erwartetes Ergebnis** | Durchgangspiep sofort + stabiler niedriger Widerstand (typ. 1–10 Ω für kleinen DC-Motor) |
| **Interpretation bei Abweichung** | Kein Durchgang → Drahtbruch oder offene Lötstelle. Instabiler Wert / Piep flackert → Haarriss in Lötstelle. Während Messung an Drähten leicht wackeln! |
| **Sicherheits-/Praxishinweis** | ⚠ NUR im spannungslosen Zustand durchführen! |

---

## Messung 4 – Gate-Spannung Q1 bei Tastendruck (Hypothese 3)

| Feld | Wert |
|------|------|
| **Messziel** | Prüfen, ob U1 das MOSFET-Gate korrekt ansteuert |
| **Messpunkte** | Rote Prüfspitze: Q1 Gate-Pin. Schwarze Prüfspitze: GND (Batt−) |
| **Messmodus** | DC-Spannung |
| **Gerätestatus** | **Unter Spannung** – Batterie angeschlossen, Taster gedrückt halten |
| **Erwartetes Ergebnis** | Stabile Spannung im Bereich 3,0–3,8 V (nahe VCC) bei gedrücktem Taster |
| **Interpretation bei Abweichung** | 0 V → Gate wird nicht angesteuert (U1-Problem oder Leitungsunterbrechung). 1–2 V → Unvollständige Ansteuerung (Vorwiderstand-Problem oder Leitungsbruch). Instabil / schwankend → kalte Lötstelle am Gate oder U1-Ausgang fehlerhaft. |
| **Sicherheits-/Praxishinweis** | Ungefährlich bei 3,8 V Batteriespannung. Prüfspitze vorsichtig ansetzen, SOT-23-Pins sind klein. |

---

## Messung 5 – Drain-Source-Spannung Q1 unter Last (Hypothese 3)

| Feld | Wert |
|------|------|
| **Messziel** | Prüfen, ob Q1 sauber durchschaltet (niedriger R_DS(on)) |
| **Messpunkte** | Rote Prüfspitze: Q1 Drain. Schwarze Prüfspitze: Q1 Source |
| **Messmodus** | DC-Spannung |
| **Gerätestatus** | **Unter Spannung + Last** – Taster gedrückt, Motor soll laufen |
| **Erwartetes Ergebnis** | < 200 mV (guter MOSFET bei vollem Gate-Drive) |
| **Interpretation bei Abweichung** | > 500 mV → Q1 schaltet nicht vollständig durch (hoher R_DS(on), defekt, oder Gate-Spannung zu niedrig). > 1 V → Q1 im linearen Bereich oder defekt. = VCC → Q1 sperrt komplett (Gate-Signal fehlt, siehe Messung 4). |
| **Sicherheits-/Praxishinweis** | Ungefährlich. Falls Motor plötzlich anläuft, Prüfspitzen stabil halten. |

---

## Messung 6 – Taster-Durchgang (Hypothese 4)

| Feld | Wert |
|------|------|
| **Messziel** | Mechanische Funktion des Tasters SW1 prüfen |
| **Messpunkte** | Prüfspitzen an beiden Seiten des Tasters (Schaltpins, nicht Befestigungspins) |
| **Messmodus** | Durchgangsprüfung |
| **Gerätestatus** | **Spannungslos** – Batterie abklemmen! |
| **Erwartetes Ergebnis** | Offen = kein Durchgang. Gedrückt = Durchgangspiep + < 1 Ω. Stabil, reproduzierbar. |
| **Interpretation bei Abweichung** | Kein Piep bei gedrücktem Taster → Taster defekt. Piep flackert / instabil → Kontaktverschleiß. Immer Durchgang (auch nicht gedrückt) → kurzgeschlossene Kontakte. |
| **Sicherheits-/Praxishinweis** | ⚠ NUR im spannungslosen Zustand! |

---

## Messung 7 – VCC an U1 unter Last (Hypothese 5 / Sekundäreffekt)

| Feld | Wert |
|------|------|
| **Messziel** | Prüfen, ob U1 im Betrieb unter Motorlast in UVLO geht |
| **Messpunkte** | Rote Prüfspitze: VCC-Pin an U1 (oder nächster zugänglicher VCC-Punkt). Schwarze Prüfspitze: GND |
| **Messmodus** | DC-Spannung |
| **Gerätestatus** | **Unter Spannung + Last** |
| **Erwartetes Ergebnis** | Stabil > 3,0 V |
| **Interpretation bei Abweichung** | < 2,8 V → UVLO-Schwelle vermutlich erreicht, Controller geht in Reset. Instabil / schwankend → bestätigt Übergangswiderstand-Hypothese (H1/H2) als Ursache für Sekundäreffekt. |
| **Sicherheits-/Praxishinweis** | QFN-Pins sind sehr klein. Ggf. am nächsten Stützkondensator (C02) messen, der auf VCC liegt. |

---

## Messung 8 – Freilaufdiode D1 (Integritätsprüfung)

| Feld | Wert |
|------|------|
| **Messziel** | Prüfen, ob D1 intakt ist und korrekt gepolt eingebaut wurde |
| **Messpunkte** | Diodentest: Rote Prüfspitze an Anode (Motor−-Seite), Schwarze an Kathode (Motor+-Seite) |
| **Messmodus** | Diodentest |
| **Gerätestatus** | **Spannungslos** – Batterie abklemmen! |
| **Erwartetes Ergebnis** | Vorwärtsspannung: 0,2–0,4 V (Schottky) oder 0,5–0,7 V (Si). In Sperrrichtung: OL/∞. |
| **Interpretation bei Abweichung** | 0 V in beide Richtungen → Kurzschluss (D1 defekt). OL in beide Richtungen → Offen (D1 defekt oder Lötstelle ab). Wert plausibel → D1 in Ordnung, kein Primärfehler. |
| **Sicherheits-/Praxishinweis** | ⚠ NUR spannungslos! Achtung: Diodentest kann durch parallele Schaltungspfade beeinflusst werden – Ergebnis im Kontext bewerten. |

---

## Empfohlene Messreihenfolge (Priorisiert)

| Schritt | Messung | Testet Hypothese | Zustand |
|---------|---------|------------------|---------|
| **1** | Messung 1 (VCC-Spannungsabfall J1) | H1 | unter Last |
| **2** | Messung 2 (GND-Spannungsabfall J1) | H1 | unter Last |
| **3** | Messung 3 (Motor-Durchgang + Wackeltest) | H2 | spannungslos |
| **4** | Messung 4 (Gate-Spannung Q1) | H3 | unter Spannung |
| **5** | Messung 5 (Drain-Source Q1) | H3 | unter Last |
| **6** | Messung 6 (Taster-Durchgang) | H4 | spannungslos |
| **7** | Messung 7 (VCC an U1 unter Last) | H5 | unter Last |
| **8** | Messung 8 (Freilaufdiode D1) | Integrität | spannungslos |

## Nächste Aktionen

1. → **Phase 6**: Bauteil-Recherche (besonders U1 und Q1 Typ) um Sollwerte zu verfeinern
2. → Messungen durchführen und Ergebnisse in Phase 7 eintragen
