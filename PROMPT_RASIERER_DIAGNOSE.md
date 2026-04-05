# Task: Systematische Elektronik-Fehlersuche anhand von Bildern

Nutze die globalen Custom Instructions vollständig.

## Kontext
Ich untersuche die Elektronik einer Rasiermaschine.
Es liegen Bilder der Vorderseite und Rückseite der Leiterplatte vor.
Die Elektronik arbeitet mit ca. 3.8 V Batterieversorgung.
Das Gerät kann zusätzlich über einen Ladeanschluss geladen werden.

## Vorhandene Informationen
### Fehlersymptom
- Wenn die Batterie angeschlossen ist und der Taster gedrückt wird, läuft der Motor meistens nicht.
- Gelegentlich zuckt die Maschine kurz, als ob Spannung anliegt und sofort wieder abfällt.
- Nach mehrmaligem Wackeln am Batteriestecker und erneutem Betätigen des Tasters funktioniert das Gerät manchmal wieder.
- Das Verhalten ist instabil und zufällig.

### Bereits gemessen
- Batteriespannung mit Multimeter gemessen: ca. 3.7 V.
- Diese Spannung liegt auch an den entsprechenden Pins auf dem Board an.
- Der Motor wurde separat mit externer Spannungsquelle getestet und funktioniert.
- Im Gesamtsystem funktioniert der Motor unter Last nicht zuverlässig.

## Ziel
Analysiere die Bilder und die bekannten Symptome, um die wahrscheinlichsten Fehlerursachen systematisch einzugrenzen.

## Pflichtphasen
Führe die Arbeit in genau dieser Reihenfolge aus:

1. Bildsichtung und Strukturierung
2. Bauteilinventar
3. Rekonstruktion der Funktionsblöcke
4. Fehlerhypothesen
5. priorisierter Multimeter-Messplan
6. gezielte Recherche zu erkannten Bauteilen oder Markings
7. Diagnose-Update
8. Abschlussbericht
9. visuelle Funktionsskizze

## Pflichtdateien
Erstelle im Ordner `analysis/` folgende Dateien:

- `01_image_observations.md`
- `02_component_inventory.md`
- `03_functional_blocks.md`
- `04_fault_hypotheses.md`
- `05_multimeter_test_plan.md`
- `06_research_findings.md`
- `07_diagnosis_update.md`
- `final_report.md`
- `circuit_map.md`

Zusätzlich optional:
- `circuit_map.html`

## Ausgaberegeln
In jeder Phase:
- erst Beobachtungen
- dann Schlussfolgerungen
- dann Unsicherheiten
- dann nächste Aktionen

## Zusätzliche Anforderungen
- Vergib für erkennbare Bauteile eigene IDs, wenn keine Referenzbezeichner sichtbar sind.
- Kennzeichne die Erkennungssicherheit jedes Bauteils mit `hoch`, `mittel` oder `niedrig`.
- Hebe typische mechanische Fehlerquellen explizit hervor:
  - Batteriestecker
  - Lötstellen
  - Leiterbahnübergänge
  - Schalterkontakte
  - Motoranschlüsse
- Berücksichtige bei der Analyse explizit die Möglichkeit eines Spannungseinbruchs unter Last.
- Erstelle einen priorisierten Fehlerbaum.

## Agentisches Arbeitsverhalten
Nach jeder Phase:
1. schreibe die Datei
2. lies die bisher erzeugten Dateien erneut ein
3. prüfe auf Widersprüche oder offene Lücken
4. gehe erst dann zur nächsten Phase

## Abschluss
Im Abschlussbericht nenne:
- Top-3 wahrscheinlichste Fehlerursachen
- schnellste Prüfreihenfolge
- wahrscheinlichste Stelle für Nachlöten oder Kontaktprüfung
- welche Messung den stärksten Erkenntnisgewinn liefert
