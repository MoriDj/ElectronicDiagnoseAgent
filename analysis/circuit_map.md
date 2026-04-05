# Circuit Map – Vereinfachte Funktionsskizze

**Board:** HS70_V1.2 – Rasiermaschine
**Spannungslevel:** 3,7–4,2 V (Li-Ion Single-Cell)

---

## Blockschaltbild

```
┌─────────────────────────────────────────────────────────────────┐
│                        HS70_V1.2 Board                          │
│                                                                 │
│  ┌──────────┐         ┌─────────────────┐      ┌──────────┐   │
│  │  J2      │  Lade-  │     U1          │      │  DISP1   │   │
│  │  Lade-   │──pfad──→│  Controller     │─────→│  LCD     │   │
│  │  buchse  │         │  ("9922/513E")  │      │  Lade-   │   │
│  └──────────┘         │                 │      │  stand   │   │
│                       │  ┌───────────┐  │      └──────────┘   │
│  ┌──────────┐         │  │ Takt: Y1  │  │                      │
│  │  SW1     │──GPIO──→│  │ (25 MHz)  │  │                      │
│  │  Taster  │         │  └───────────┘  │                      │
│  └──────────┘         │                 │                      │
│                       │     GPIO-Out    │                      │
│                       └────────┬────────┘                      │
│                                │                               │
│                          ┌─────┴─────┐                         │
│                          │  R1 (1kΩ) │  ← Gate-Vorwiderstand   │
│                          │  (vermutet)│    (Hypothese)         │
│                          └─────┬─────┘                         │
│                                │                               │
│  ┌──────────┐            ┌─────┴─────┐                         │
│  │  J1      │            │  Q1       │                         │
│  │  Batt(+) │──VCC──┐    │  N-MOSFET │                         │
│  │  Batt(+) │       │    │           │                         │
│  │  Batt(−) │──GND──┼─┐  │  G ← U1   │                         │
│  └──────────┘       │ │  │  D ← Motor(−)                       │
│    ★ KRITISCH ★    │ │  │  S → GND  │                         │
│    (Knoten K1)      │ │  └───────────┘                         │
│                     │ │       │                                │
│              ┌──────┘ │       │                                │
│              │        └───────┴──→ GND-Rail                    │
│              │                                                 │
│         VCC-Rail                                               │
│              │                                                 │
│        ┌─────┴─────┐                                          │
│        │  Motor(+) │                                          │
│        └─────┬─────┘                                          │
│              │                                                │
│        ┌─────┴─────┐     ┌──────────┐                         │
│        │           │     │  D1      │                         │
│        │  M1 Motor │     │  Freilauf│                         │
│        │  (extern) │     │  diode   │                         │
│        │           │     │  K → VCC │                         │
│        └─────┬─────┘     │  A → Motor(−)                      │
│              │           └──────────┘                         │
│        ┌─────┴─────┐                                          │
│        │  Motor(−) │──→ Q1 Drain                              │
│        └───────────┘                                          │
│         ★ KRITISCH ★                                          │
│         (Knoten K2)                                           │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

---

## Leistungspfad (Strompfad Motor-Betrieb)

```
Batt(+)                                                    Batt(−)
  │                                                          │
  ├── [J1 Batt+ Pads] ──★K1★──→ VCC-Rail                   │
  │                              │                           │
  │                         Motor(+)                         │
  │                              │                           │
  │                         ┌────┴────┐                      │
  │                         │  Motor  │ ← I_Motor: 200-800mA│
  │                         │   M1    │    I_Anlauf: ~1.5A   │
  │                         └────┬────┘                      │
  │                              │                           │
  │                         Motor(−) ──★K2★                  │
  │                              │                           │
  │              ┌───────────────┴────────────────┐          │
  │              │                                │          │
  │         ┌────┴────┐                      ┌────┴────┐    │
  │         │ D1 (A)  │                      │ Q1 (D)  │    │
  │         │ Freilauf│                      │ MOSFET  │    │
  │         │ D1 (K)→VCC                     │ Q1 (S)  │    │
  │         └─────────┘                      └────┬────┘    │
  │                                               │         │
  │                                          ★K3★ │         │
  │                                               │         │
  └─────────────── GND-Rail ←─────────────────────┘─────────┘
```

---

## Steuerpfad

```
SW1 (Taster)
    │
    ├──→ U1 GPIO-Input (mit Pull-Up/-Down)
    │
    └──→ U1 verarbeitet Tastendruck → Toggle Motor On/Off
              │
              └──→ U1 GPIO-Output
                       │
                  [R1 ~1kΩ] (vermutet)
                       │
                  Q1 Gate
                       │
                  Gate HIGH → Q1 leitet → Motor EIN
                  Gate LOW  → Q1 sperrt → Motor AUS
```

---

## Fehler-Knoten-Karte

```
★ K1 ★  J1 Batt(+) Lötstellen     → HÖCHSTES Risiko (H1, 85%)
★ K2 ★  Motor(−) Lötstelle         → HOHES Risiko (H2, 40%)
★ K3 ★  Q1 Source → GND            → MITTLERES Risiko (H3)
★ K4 ★  U1 GPIO → Q1 Gate          → MITTLERES Risiko (H3)
★ K5 ★  SW1 Taster-Lötstellen      → GERINGES Risiko (H4)
★ K6 ★  Motor(+) Lötstelle → VCC   → MITTLERES Risiko (H2)
```

---

## Legende

| Symbol | Bedeutung |
|--------|-----------|
| ★Kn★ | Kritischer Knoten (potentielle Fehlerstelle) |
| → | Stromfluss / Signalrichtung |
| VCC-Rail | Positive Versorgungsschiene (3,7–4,2 V) |
| GND-Rail | Masseschiene |
| G, D, S | Gate, Drain, Source (MOSFET) |
| A, K | Anode, Kathode (Diode) |
