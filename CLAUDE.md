# AI Collaboration Protocol

This repository is the source of truth for the user's project documentation. ChatGPT acts as planning/architecture/review support; Claude Code is the implementation agent; the user is the product owner and final approver.

## Before every task
1. Read this file and the relevant project README and project-level `CLAUDE.md`.
2. Inspect the working tree, current branch, recent commits, and existing implementation before editing.
3. Identify the requested outcome, acceptance criteria, dependencies, and risks.
4. Reuse existing tools, integrations, plugins, skills, and project conventions. Do not reinstall or duplicate existing setup without evidence it is missing.

## Execution rules
- Work in a feature branch. Do not commit directly to `main`.
- Make the smallest coherent change that meets the task.
- Do not replace or delete existing work without explaining why and obtaining user approval.
- Do not invent test results, service availability, costs, model capabilities, or project status.
- Run relevant checks and report exact commands and outcomes. If a check cannot be run, say so.
- Never expose API keys, tokens, credentials, personal data, or private customer information in files, logs, screenshots, or commits.
- Never make purchases, incur paid API usage, publish content, change production systems, or perform irreversible actions without explicit user approval.
- Keep human approval before publishing any LittleBloom Kids content.
- Use official APIs and respect provider terms, platform policies, copyright, privacy, and child-safety requirements.

## ChatGPT handoff
For each completed task, update the relevant project handoff/task document and report:
- objective and acceptance criteria;
- files inspected, created, and modified;
- implementation summary;
- commands/tests run and their actual results;
- dependencies or configuration changes;
- unresolved issues, risks, and assumptions;
- exact next action required from the user, if any.

Use concise, factual language. Distinguish implemented, tested, planned, and blocked work.

## Project routing
- LittleBloom: `projects/littlebloom/CLAUDE.md`
- OrderPilot: `projects/orderpilot/README.md` and project-specific instructions if present
- Project Relay: `projects/project-relay/README.md` and project-specific instructions if present

## Completion standard
A task is done only when its acceptance criteria are met, relevant tests/checks have been run, documentation is updated, and limitations are clearly recorded. Do not claim that a project is production-ready merely because it builds or a demo works.
