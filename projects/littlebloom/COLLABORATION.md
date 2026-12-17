# LittleBloom Kids — ChatGPT / Claude Code collaboration

## Shared operating model
ChatGPT plans and reviews; Claude Code implements and tests; the user owns priorities and account-level decisions. GitHub is the shared source of truth.

## Critical synchronization rule
The assistants do not automatically see each other's live chats, local files, terminal sessions, or uncommitted edits. Share work through committed Git branches/commits, pull requests, and HANDOFF.md. ChatGPT can review repository content that is committed and accessible through the connected GitHub integration.

## Standard task packet
Every task should state:
- Objective and user value
- Relevant files and existing behaviour
- Scope and non-goals
- Acceptance criteria
- Safety, privacy, copyright, and cost constraints
- Required tests
- Expected handoff evidence

## Claude Code completion report
For each task, update HANDOFF.md with:
- Status: complete / partial / blocked
- Summary
- Branch and commit SHA
- Files created/modified
- Commands and tests run, with actual outcomes
- Screenshots/logs or reproducible evidence where useful
- Known defects, risks, and limitations
- Next recommended task

## ChatGPT review procedure
The user shares the GitHub branch, commit, pull request, or latest HANDOFF.md. ChatGPT reviews the committed diff and evidence, identifies issues, and produces a bounded correction task for Claude Code. Claude implements corrections and updates the handoff.

## Change control
- No destructive git commands or overwriting existing work without explicit instruction.
- No secret values in chat, source files, logs, or commits.
- No paid API calls or subscriptions without explicit authorization.
- No production deployment or external account changes without authorization.
- Routine publishing may be unattended after the user explicitly enables the publishing integration and automated quality gates are configured. Failed/uncertain content must be held, not published.
- Maintain a global publishing pause switch and audit log.

## Task status vocabulary
- PLANNED: not started
- IN_PROGRESS: implementation underway
- BLOCKED: waiting on a dependency or user decision
- READY_FOR_REVIEW: implementation committed; review evidence available
- COMPLETE: acceptance criteria verified
