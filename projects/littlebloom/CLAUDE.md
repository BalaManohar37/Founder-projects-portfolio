# LittleBloom Project Instructions

Read `README.md`, `VOICE.md`, `BRAND_BIBLE.md`, `PRODUCTION_WORKFLOW.md`, `TASKS.md`, and `AI_HANDOFF.md` before undertaking substantive LittleBloom Kids work.

## Project scope
LittleBloom contains two related directions:
- **LittleBloom Books:** children's publishing, initially the English-language 20-page animal coloring/activity book described in `README.md`.
- **LittleBloom Kids:** an original children's content brand with stories, songs, rhymes, learning adventures, and short-form animation in the Enchanted Bloom Garden universe.

Do not conflate the book production track with the YouTube animation track. Keep assets, tasks, rights checks, and release status distinguishable.

## LittleBloom Kids canon
- Universe: **Enchanted Bloom Garden**.
- Audience: children ages **2–6**.
- Languages previously selected: **English and Hindi**. Do not assume Telugu or add other languages without approval.
- Approved visual direction: **hybrid animation** — expressive, consistent 3D-style animal characters with 2D storybook-inspired environments, smooth movement and facial expressions, and animated songs/rhymes/learning sequences.
- The approved recurring cast and personalities are documented in `BRAND_BIBLE.md`. Do not rename, redesign, or alter core personalities without approval.

## Production constraints
- User's known development machine: Windows HP EliteBook 830 G6, 8 GB RAM, CPU-only graphics, plus Android phone. Prefer lightweight workflows and cloud tools; do not propose heavy local 3D rendering as the default.
- Prioritize legitimate free tiers and low-cost tools. Verify current pricing, quotas, commercial rights, export limits, and API availability before recommending or integrating a service. Never promise that a free tier is permanent or unlimited.
- Keep project secrets in local environment variables or an appropriate secret manager. Never commit keys.
- Do not add paid subscriptions, paid API calls, or cloud spend without explicit approval.
- Use existing installed YouTube agent skills when relevant. The user has already installed the user-scope `youtube-agent` plugin from `Jakeschincariol/youtube-agent-skill`; do not reinstall it. Its known skill set includes `yt-script`, `yt-package`, `yt-edit`, `yt-comment`, `yt-plan`, `yt-viral`, `yt-retention`, `yt-shorts`, `yt-seo`, `yt-chapters`, and `yt-audit`. Verify availability in the current Claude Code session rather than assuming.
- Never publish automatically without explicit human approval. Build draft/review/schedule stages first.

## Child-directed content and rights
- Keep stories age-appropriate, non-frightening, inclusive, and safe.
- Avoid manipulative calls to action directed at children, unsafe imitation prompts, personal-data collection, or inappropriate commercial pressure.
- Use original characters, scripts, music, artwork, voices, and sound effects, or assets with documented licenses permitting the intended commercial use.
- Do not imitate a named studio, franchise, creator, or copyrighted character. Do not use unlicensed music or scraped assets.
- Determine whether each upload is "Made for Kids" using YouTube's current criteria and set the audience designation accurately. Do not treat this as a way to bypass platform requirements.
- Require adult review for factual learning content, translations, visuals, audio, metadata, and final exports.

## Implementation behavior
- Start with repository inspection and a written plan. Do not generate large batches of media or call external paid services until the user approves the toolchain and budget.
- Separate deterministic automation (file naming, manifests, rendering orchestration, metadata validation) from generative steps (scripts, images, animation, voices).
- Keep a reproducible episode folder structure and asset manifest.
- Record provenance, license/source, model/tool, generation date, prompt/version, and human review status for every production asset.
- Report blockers honestly. A script or storyboard is not a completed animation; a successful upload API call is not proof that a video is publicly visible.
