# Phase 2 — AI-Assisted Development

**30 minutes · Python 3.12 · GitHub Codespaces · GitHub Copilot**

## Task

Build a configurable alert engine that evaluates process executions and reports matching alerts.

- Accept executions and rules as JSON arrays.
- Apply rules only to executions with the same `process_id`.
- Support `equals` (Python equality), `greater_than` and `less_than` (strict numeric comparisons).
- Return one alert per match, in execution order and then rule order.
- Assume valid inputs, unique identifiers, existing fields and compatible types. Empty arrays produce no alerts.

No API, database or notification delivery is required. Internal code structure is up to you.

## Input and output

Example `executions.json`:

```json
[{"execution_id":"run-1","process_id":"report","status":"FAILED","duration_seconds":180,"records_processed":500}]
```

Example `rules.json`:

```json
[{"rule_id":"slow","process_id":"report","field":"duration_seconds","operator":"greater_than","value":120}]
```

Expected output:

```json
{"alerts":[{"execution_id":"run-1","process_id":"report","rule_id":"slow","field":"duration_seconds","actual_value":180}],"errors":[]}
```

Create `run.py` at the repository root. Given the example files (create them locally if needed), this command must print only the result JSON to stdout:

```bash
python run.py examples/executions.json examples/rules.json
```

## Environment and AI rules

- Use the provided clean Codespace, Python standard library and pytest only.
- Use Copilot with `Auto` model selection throughout. Chat, autocomplete and available agent modes are allowed; no premium model selection or external API keys.
- Start a fresh chat without pre-existing personal instructions, memories, skills, agents or prepared prompts. Disable global tool auto-approval.
- You may create skills, custom agents, prompt files, `AGENTS.md` and Copilot instructions from scratch in the repository during the exercise, subject to the same restrictions.
- No external AI assistants, MCP servers, extra extensions, imported skills or pre-written solutions. Official technical documentation is allowed.
- Write code and repository documentation in English. Prompts may be in any language. Do not publish your solution or open public pull requests.

## Evaluation

Share your screen throughout. Explain relevant decisions when asked and demonstrate your solution using checks of your choice. The interviewer may introduce a new scenario.

We assess problem solving, software engineering, AI collaboration, code comprehension and validation—not just completion. There is no required number of prompts, tests, classes or files. Explain any unfinished work and limitations.
