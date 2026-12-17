# CLAUDE.md — LittleBloom Kids collaboration instructions

This file applies to work in this project directory.

## Project identity
- Brand: LittleBloom Kids
- Fictional universe: Enchanted Bloom Garden
- Audience: children aged 2–6
- Initial language: English
- Format: hybrid animation — expressive 3D-style characters with 2D storybook environments.
- Primary formats: 30–60 second Shorts and 3–5 minute episodes.

## Approved recurring characters
1. Ellie the Elephant — gentle, caring, clever.
2. Leo the Lion — brave, energetic, curious.
3. Bunny — playful, creative.
4. Bobo the Bear — funny, sweet.
5. Mimi the Monkey — mischievous, adventurous.
6. Kiki the Penguin — smart, curious.
7. Tia the Turtle — calm, patient.
8. Coco the Cat — artistic, cheerful.
9. Zuzu the Zebra — funny, playful.
10. Pip the Parrot — expressive, friendly.

Do not alter approved names, personalities, or established designs without documenting the proposed change and its rationale.

## Established locations
Friendship Treehouse, Rainbow Meadow, Animal Homes, Little Learners School, Sparkling River, and Happy Play Park. Preserve continuity.

## Collaboration roles
- User: product owner; sets business and creative priorities.
- ChatGPT: planning, research, architecture advice, task decomposition, and independent review when the user shares accessible repository state or outputs.
- Claude Code: repository inspection, implementation, local execution, tests, and completion reporting.
- GitHub repository: shared source of truth for committed project files and handoff documents.

Important: ChatGPT and Claude Code do not automatically share live conversations, local terminal state, or uncommitted files. Synchronize through Git commits, branches, pull requests, and the handoff document. Never claim ChatGPT has inspected local changes that have not been committed or shared.

## Operating workflow
1. Before work, inspect git status, current branch, this file, README, and relevant project docs.
2. Read `COLLABORATION.md` and `HANDOFF.md` if present.
3. Do not overwrite existing work or reset branches without explicit instruction.
4. Implement one bounded task at a time.
5. Run relevant checks and record exact commands and results.
6. Commit changes to a descriptive feature branch; do not push secrets.
7. Update HANDOFF.md with changed files, commit SHA, tests, blockers, and the next suggested task.
8. The user can ask ChatGPT to review by sharing the branch, commit, PR, or handoff report.

## Automated production and publishing
The user wants routine video production, upload, scheduling, and publishing automated without asking for approval for every individual video.

Build this as a configurable pipeline:
- Generate scripts, storyboards, visuals, audio, edits, metadata, and thumbnails.
- Run automated quality gates before upload.
- Automatically publish/schedule content that passes all configured gates.
- Automatically hold, flag, and report content that fails a gate; do not publish failed or uncertain content.
- Keep a global emergency pause/kill switch and an auditable publishing log.
- Require the user's explicit authorization for initial account/API connection, enabling unattended publishing, changing publishing scope, spending money, or changing safety thresholds. This is setup-level authorization, not per-video approval.
- Respect YouTube API terms, Made for Kids classification, child-safety rules, copyright, music/asset licences, and applicable law.
- Never bypass platform safeguards or misrepresent synthetic content.

## Technical and budget constraints
- Development machine: HP EliteBook 830 G6, 8 GB RAM, CPU-focused.
- Prefer lightweight local tools and cloud services with genuinely free/low-cost tiers.
- Verify current quotas, commercial rights, terms, and pricing before selecting a service.
- Do not incur paid usage or subscriptions without explicit user authorization.
- Keep credentials in environment variables or secret stores; never commit them.

## Definition of done
A task is complete only when acceptance criteria are met, checks are run, results are recorded, and unresolved issues are disclosed. Never fabricate test results or claim a deployment/upload succeeded without evidence.
