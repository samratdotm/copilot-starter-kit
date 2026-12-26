---
name: qa-handoff
description: Final check before assigning a story to testing. Use when the user says the work is done, is about to open a PR, or asks to hand off to QA.
---
# QA handoff check

1. Read `docs/stories/<KEY>/plan.md` and the acceptance criteria.
2. For each acceptance criterion, find the code and the test that cover it.
   Output a table: Criterion | Code location | Test | Status.
3. Run lint, type check and the test suite. Report exact results.
4. Check the definition of done from the project instructions, item by item.
5. Confirm docs exist at `docs/stories/<KEY>/README.md` and are current.
6. Write the **handoff note** for the tester:
   - What was built (2 to 3 sentences)
   - How to test it, step by step, with expected results
   - Test data or environment needed
   - What is intentionally out of scope
   - Known risks or areas deserving extra attention
7. Write the **PR description** using the same facts.
8. If anything is incomplete, say `NOT READY` first and list what is missing.
