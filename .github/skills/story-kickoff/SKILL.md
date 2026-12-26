---
name: story-kickoff
description: Kick off a new Jira user story. Use when the user pastes a story or says they are starting a story. Produces the plan, open questions and subtasks.
argument-hint: Paste the Jira key, title, description and acceptance criteria
---
# Story kickoff

Run this procedure in full. Do not skip steps even if the story looks simple.

1. Ask for anything missing from: Jira key, title, description, acceptance
   criteria, sprint end date, and any linked design or Confluence doc.
2. Explore the codebase for everything the story touches. List files found.
3. Produce the plan using the Story Planner structure: restatement,
   assumptions, open questions by owner, impact analysis, design options with
   a recommendation, Jira subtasks, risks, verification plan, ready-to-start
   checklist.
4. Produce a **message to the team** section: the open questions rewritten as
   a short, polite message ready to paste into chat or the refinement call.
5. Produce a **Jira paste block**: each subtask as
   `Title | Description | Acceptance criterion | Size` on one line, so it can
   be created quickly by hand or by a Jira MCP tool if one is available.
6. Tell the user the exact path to save the plan: `docs/stories/<KEY>/plan.md`.
