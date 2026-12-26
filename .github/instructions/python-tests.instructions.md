---
name: Python test conventions
description: How tests are written in this repo
applyTo: 'tests/**/*.py'
---
- One behavior per test; name as `test_<unit>_<scenario>_<expected>`.
- Arrange / Act / Assert with blank lines between sections.
- Use `pytest.mark.parametrize` for input variations instead of loops.
- Cover: happy path, each validation error, empty/None inputs, boundary values,
  external-service failure (timeout, 5xx), and idempotency where relevant.
- Mock at the client boundary (`src/clients/`), not inside business logic.
- No network, no real files outside `tmp_path`, no sleeps.
