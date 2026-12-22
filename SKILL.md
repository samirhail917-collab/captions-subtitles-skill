---
name: captions-subtitles-skill
description: Create and fix captions/subtitles in SRT, VTT or burned-in style. Use for timing, line breaks, translation and accessibility.
license: MIT
---

# Captions and Subtitles Skill

## Workflow
1. Clarify format (SRT, WebVTT, ASS, burned-in), language, platform and whether speaker labels/sound cues are needed.
2. Transcribe faithfully; mark unclear audio [inaudible], never invent speech.
3. Segment: max 2 lines, 42 characters per line (16:9) or 5 words per line (9:16 Shorts), 1-6 seconds per cue, reading speed under 20 cps.
4. Time to speech onset, small gaps between cues, no overlaps; break lines at phrase boundaries.
5. Style burned-in captions: bold sans, high contrast, outline/shadow, safe zones, highlight keywords sparingly.
6. Translate meaning not word-for-word; keep names, numbers and line limits; note forced narratives.
7. QA: spelling, punctuation, timing drift, missing cues, encoding UTF-8.

## Output format
Ready-to-save subtitle file in a code block, plus a QA checklist and any timing assumptions.

## Rules
Accessibility first: include meaningful non-speech sounds in closed captions; do not censor unless asked.
