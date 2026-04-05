# ElectronicDiagnoseAgent
Multi-Agent system for systematic electronics fault diagnosis.

This repository bundles the agent instructions, prompt pack, reusable skills, and analysis artifacts for structured PCB troubleshooting.

## Use
1. Open the project in VS Code.
2. Use `.github/agents/ElektronikDiagnoseAgent.agent.md` as the main agent instruction source.
3. Start `PROMPT_RASIERER_DIAGNOSE.md` for the concrete diagnosis task.
4. Let the agent use the skills in `.github/skills/` as needed by phase.
5. Write findings into `analysis/`.

## Structure
- `.github/agents/ElektronikDiagnoseAgent.agent.md`
- `PROMPT_RASIERER_DIAGNOSE.md`
- `.github/skills/.../SKILL.md`
- `analysis/` for intermediate and final results

## Note
The repository is intentionally structured for stepwise internal reasoning while exposing only concise technical outputs.
