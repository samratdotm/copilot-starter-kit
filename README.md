# Copilot starter kit (VS Code, Copilot harness, manual approvals)

Recommended split (what worked in practice):

| Asset                                  | Scope | Mac path                         | Windows path                                  |
|----------------------------------------|-------|----------------------------------|-----------------------------------------------|
| copilot-instructions.md, instructions/ | per repo | `<repo>/.github/`             | `<repo>\.github\`                            |
| agents/*.agent.md                      | user  | `~/.copilot/agents/`             | `%USERPROFILE%\.copilot\agents\`             |
| skills/<name>/SKILL.md                 | user  | `~/.copilot/skills/<name>/`      | `%USERPROFILE%\.copilot\skills\<name>\`     |

Agents and skills are generic, so user scope makes them appear in every repo.
Instructions are repo-specific, so each repo gets its own filled-in copy.
Workspace-scoped agents are only visible in chats for that one repo.

Fill every `<PLACEHOLDER>` before use. Do not put customer data, credentials,
or internal hostnames in these files.

## Quick start
1. In VS Code: `Chat: Open Customizations` to confirm the files are discovered
   (Session Target must be **Copilot**).
2. New story: select the **story-planner** agent, model = Copilot Fusion **Max**
   (or Opus 5.5), paste the Jira story, run `/story-kickoff`.
3. Review `docs/stories/<KEY>/plan.md`, send the open questions to the team.
4. Switch to **implementer** (Fusion Standard/High), one subtask at a time.
5. Switch to **test-engineer**, then **doc-writer**, then run `/qa-handoff`.

## Using the kit in a repo without committing it
Copy the `.github/` folder into the repo, then keep it out of git locally:

    printf '.github/copilot-instructions.md\n.github/agents/\n.github/skills/\n.github/instructions/\n' >> .git/info/exclude

Copilot reads the files; `git status` never shows them. Remove the lines when
the team agrees to commit them.

## Session approvals (org blocks auto-approve)
Add a `make check` (lint + type check + tests). Run it once per session via
the agent and choose "Allow for this session" so later runs don't prompt.
