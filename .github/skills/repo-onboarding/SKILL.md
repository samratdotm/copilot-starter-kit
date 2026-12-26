---
name: repo-onboarding
description: Understand an unfamiliar repository end to end and write an onboarding document. Use when the user clones a repo they did not write, asks what a repo does, or needs to cover for an absent developer.
argument-hint: Optional focus, e.g. "MCP servers" or "how auth works"
---
# Repo onboarding

Goal: produce `docs/onboarding/<repo-name>.md` that lets an engineer who has
never seen this repo run it, change it safely, and ask the author sharp
questions. Read code before writing anything. Never guess; mark gaps.

## 1. Inventory (read only)
- Top-level layout: every folder with a one-line purpose.
- Entry points: main modules, CLI commands, server start files, Dockerfiles,
  CI workflows, Makefile or scripts.
- Dependencies: language version, package manifest, notable libraries and why
  each seems to be there (ADK, FastAPI, MCP SDK, DB drivers, auth libs).
- Configuration: every env var and config key, where it is read, whether it
  is required, and what it is for. Flag anything that looks like a secret.

## 2. Architecture
- Components and how they talk. Draw a Mermaid diagram (flowchart or
  sequence) of the main request path.
- Data: stores, schemas, migrations, external APIs called.
- For agent code (ADK or similar): each agent, its model, instructions
  location, tools, sub-agents, session/state keys, callbacks.
- For MCP servers: transport (stdio, SSE, streamable HTTP), every tool with
  its input schema and what backend it hits, resources and prompts exposed,
  auth model, how clients connect, and which agents consume it.
- Cross-cutting: logging, error handling, retries, auth, PII handling.

## 3. Runtime
- How to install and run locally, step by step, derived from the code and CI.
  Note what you could not verify because it needs credentials or a VPN.
- How to run tests. What the tests cover and, more importantly, what they do
  not.
- How it is deployed, if the repo shows it.

## 4. Health check
- Dead code, TODOs, commented-out blocks, hardcoded values, missing tests,
  version pins that look stale. Facts only, no style opinions.
- Recent change areas (from git log if available): what was being worked on
  when the author left.

## 5. Questions for the author
Group as: blocking (cannot run or change safely without an answer),
important (design intent unclear), nice to know. Each question one sentence,
with the file path that prompted it.

## 6. Glossary
Project-specific names, acronyms, and domain terms with the meaning as far as
the code reveals it. Mark uncertain ones.

## Output rules
- Write the document to `docs/onboarding/<repo-name>.md`. Cite file paths
  throughout so every claim can be checked.
- Keep it under 4 pages. Put long tool schemas or env var tables in an
  appendix.
- End with a 10-line "If you only read this" summary at the top of the file.
