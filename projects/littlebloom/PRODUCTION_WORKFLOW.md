# LittleBloom Kids — Production Workflow

## Objective
Create a repeatable, low-cost production pipeline for original, age-appropriate hybrid animated content. Claude Code coordinates research, planning, files, scripts, manifests, validation, and approved integrations. It does not itself provide every image, video, voice, music, or publishing service.

## Pipeline

### 0. Project and tool readiness
- Read the project brief, brand bible, voice profile, and outstanding tasks.
- Verify installed tools and credentials without displaying secrets.
- Check provider pricing, free quotas, commercial-use rights, data handling, export resolution, watermarks, and API availability.
- Record tool selection and why it was chosen. Do not start paid trials or paid API calls without approval.

### 1. Research and episode brief
- Identify a child-appropriate learning/theme objective.
- Check originality and avoid copying trending videos, scripts, songs, or characters.
- Produce a one-page brief: audience, learning objective, characters, location, story premise, format, and risks.
- Do not use children's personal data or collect information about viewers.

### 2. Script and song
- Use the existing YouTube agent skills where useful: `yt-plan`, `yt-script`, `yt-shorts`, and `yt-package`.
- Create original dialogue and lyrics.
- Produce English and Hindi versions as separate reviewed deliverables when both are needed.
- Include scene numbers, speaker labels, action, dialogue, sound cues, and approximate timing.
- Check factual learning statements and age suitability.

### 3. Storyboard and visual references
- Break the script into scenes and shots.
- Specify camera framing, character action, expressions, background, lighting, and continuity references.
- Reuse approved character and location references.
- Maintain an asset manifest with source, license, prompt/version, tool/model, date, and review status.

### 4. Asset generation
- Generate character art, environments, props, music, and voice assets only with services whose rights and terms have been checked.
- Prefer cloud generation to heavyweight local rendering on the known 8 GB CPU-only Windows laptop.
- Never assume that a free web interface offers a free API or commercial rights.
- Review each generated asset for consistency, defects, inappropriate content, and rights provenance.

### 5. Animation and editing
- Assemble scenes using the selected animation/editing tools.
- Validate frame dimensions, aspect ratio, frame rate, audio levels, subtitle timing, and export quality.
- Keep source assets and editable project files where licensing permits.
- Do not describe a storyboard or still-image slideshow as a completed animation unless that is the actual format.

### 6. Quality and safety review
- Human review of the full video, dialogue, music, visuals, translations, and educational accuracy.
- Confirm no unsafe imitation prompts, frightening imagery, personal information, unlicensed assets, or misleading claims.
- Confirm accessibility basics: clear speech, readable captions where appropriate, balanced audio, and age-appropriate pacing.
- Record reviewer, date, issues, and approval status.

### 7. Packaging and metadata
- Use `yt-seo` and `yt-package` for draft titles, descriptions, thumbnail concepts, and metadata.
- Use original thumbnails and accurate descriptions; avoid deceptive clickbait.
- Determine the correct YouTube audience setting, including Made for Kids where applicable, using current YouTube rules.
- Do not use comments or engagement prompts that pressure children.

### 8. Upload and scheduling
- Prefer the official YouTube Data API and OAuth authorization for channel operations.
- Store OAuth credentials securely outside the repository.
- Start with private/unlisted draft uploads or a manual upload checklist.
- Require explicit human approval of the final video, metadata, audience setting, and schedule before any public release.
- Verify the uploaded video's processing and visibility status after upload.

### 9. Analytics and iteration
- Review channel analytics in aggregate and in accordance with platform policies.
- Do not infer children's personal traits or build profiles of individual child viewers.
- Use performance data to improve pacing, clarity, story quality, and packaging without compromising safety or accuracy.

## Suggested episode folder layout
```text
episodes/
  YYYY-MM-DD-episode-slug/
    brief.md
    script-en.md
    script-hi.md
    storyboard.md
    assets/
      manifest.csv
      references/
      generated/
    edit/
    exports/
    metadata.md
    qa-checklist.md
    approval.md
```

## Human approval gates
- Gate A: approve the episode brief and script before large-scale asset generation.
- Gate B: approve the selected tools, rights, and any costs before external generation.
- Gate C: approve the final video and metadata before upload.
- Gate D: explicitly approve public visibility and schedule.

No automation may bypass these gates.
