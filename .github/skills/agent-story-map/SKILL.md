---
name: agent-story-map
description: Decompose an AI-agent user story into required capabilities, map each to existing services, MCP tools, data and repos in the workspace, find the gaps, and produce subtasks. Use when the user has an agent-related story and does not yet know which repos or services are involved.
argument-hint: Paste the Jira story; run in the multi-repo workspace
---
# Agent story map

Work from capabilities to code, never the other way round. The user does not
know which repos matter; your job is to find out and prove it with file paths.

## 1. Behavior
Restate the story as the user-visible behavior: who says what to the agent,
what the agent must do, what the user sees, and what must never happen.
List acceptance criteria as given; add implied ones as "implied".

## 2. Capabilities
Break the behavior into capabilities, one verb each, for example "look up
account risks", "create a risk record", "schedule a batch job", "notify a
user". For each: inputs, outputs, side effects, and whether it reads or
writes.

## 3. Map capabilities to what exists
Search every folder in the workspace. For each capability produce a row:
capability | existing asset (repo/file, type: ADK tool, MCP tool, REST
client, DB access, batch job, UI component) | how it is invoked today |
confidence (seen in code / inferred / not found). Not found means GAP.
Also read citi-context/system-map.md and repos/*.md if present, but every
row must cite code, not the map.

## 4. Communication map
For the capabilities the agent will use, draw a Mermaid sequence diagram:
user -> UI -> agent -> each service, MCP server, database, job scheduler.
For every hop note protocol, sync or async, auth, and where the data lives.
Mark hops that do not exist yet.

## 5. Agent design
- Agent shape: single agent or root plus sub-agents, and why.
- Tools to add or change, with proposed signatures.
- MCP servers and specific tool names to use; any new MCP tool needed.
- Session state keys read and written; state schema changes.
- Instructions or prompt changes.
- Human-in-the-loop or confirmation points, and why each is there.
- Failure handling: what the agent says when a service is down or returns
  nothing.
- Observability: what to log and trace.

## 6. Repos in scope
List repos that must change, repos only read or called, and repos out of
scope. One line of justification each, citing the rows above.

## 7. Subtasks
Order so each is independently testable. Typical layering: data or schema,
tool or MCP, agent logic and state, UI, tests, docs. For each: title,
description, acceptance criterion, size (S/M/L), depends on, repo.

## 8. Open questions
Grouped by owner: product or BA, tech lead, platform or security. Each one
sentence with the file or gap that raised it. Include every "inferred" and
"not found" row from step 3 that blocks a decision.

## Output
Write to docs/stories/<JIRA-KEY>/agent-map.md in the primary repo, or give
the full markdown to save if you cannot write. Keep it under 3 pages.
