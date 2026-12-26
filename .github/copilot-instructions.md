# Project instructions for Copilot

## What this repo is
<ONE PARAGRAPH: product, who uses it, which team owns it.>

## Stack
- Backend: Python <VERSION>, <FastAPI | Flask | ...>, Google ADK <VERSION> for agents
- Frontend: Vite + <React | ...>, <state/data library>
- Data: <DB>, <message bus>, <vector store>
- Infra: <cloud / platform>, deployed via <pipeline>

## Commands (always use these, never guess)
- Install: `<make install | uv sync | pip install -r ...>`
- Run locally: `<command>`
- Unit tests: `<pytest ...>`
- Lint/format: `<ruff check . && ruff format .>`
- Type check: `<mypy ...>`

## Architecture rules
- <e.g. Agents live in `src/agents/`, one folder per agent, tools in `tools/`.>
- <e.g. Every external call goes through `src/clients/`; no raw HTTP in tools.>
- <e.g. Session state keys are defined in `state_keys.py`; never use string literals.>
- <Link to the team's architecture doc or ADR folder.>

## Coding standards
- Type hints on all public functions. Docstrings explain *why*, not *what*.
- Pydantic models for every boundary (API request/response, tool args, state schema).
- Errors: raise domain exceptions from `src/errors.py`; never swallow exceptions.
- Logging: structured, via `get_logger(__name__)`; never log PII or secrets.
- Tests next to code in `tests/`, mirroring the source path. Use pytest fixtures
  from `tests/conftest.py`. Mock external services; never call real APIs in tests.

## Definition of done (check before saying a task is complete)
1. Acceptance criteria from the Jira story are each covered by code AND a test.
2. `lint`, `type check`, and `unit tests` all pass locally.
3. New/changed behavior is documented in `docs/` or the module docstring.
4. No TODOs left without a Jira key next to them.
5. Change summary written for the PR description and the QA handoff note.

## Compliance
- Never paste or generate real customer, account, or employee data. Use the
  synthetic fixtures in `tests/fixtures/`.
- Never hardcode secrets, tokens, or internal URLs. Read from config.
- Flag any change that touches auth, PII handling, or audit logging in the plan.

## How to work with me
- Before editing, state the plan in 3 to 6 bullets and wait for my go-ahead.
- Prefer small, reviewable diffs. One subtask per session.
- When unsure about a business rule, stop and list the question instead of guessing.
