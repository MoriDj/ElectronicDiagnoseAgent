# Electronics Prompt Pack for VSCode

Dieses Paket enthält:
- globale Custom Instructions
- einen Master-Prompt für die Rasierer-Diagnose
- wiederverwendbare Skills für agentische Elektronik-Fehlersuche

## Empfohlene Nutzung
1. Öffne das Projekt in VSCode.
2. Nutze `AGENT_CUSTOM_INSTRUCTIONS.md` als globale Agent-/System-Anweisung.
3. Starte dann `PROMPT_RASIERER_DIAGNOSE.md` als konkreten Task.
4. Lasse den Agenten die Skills aus `skills/` passend je Phase verwenden.
5. Die Ergebnisse sollen in `analysis/` geschrieben werden.

## Struktur
- `AGENT_CUSTOM_INSTRUCTIONS.md`
- `PROMPT_RASIERER_DIAGNOSE.md`
- `skills/.../SKILL.md`
- `analysis/` für die erzeugten Zwischen- und Endergebnisse

## Hinweis
Dieses Paket ist bewusst so aufgebaut, dass der Agent intern stark schrittweise arbeiten kann,
nach außen aber nur belastbare technische Zwischenergebnisse ausgibt.
