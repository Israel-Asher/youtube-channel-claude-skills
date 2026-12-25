---
name: yt-chapters
description: Create accurate YouTube chapters from a timestamped transcript or edit timeline. Use when preparing upload chapters or checking existing chapter timestamps.
---

# /yt-chapters

Build chapters from actual video structure. Never invent timestamps or imply a chapter starts at a precise moment without source timing.

## Workflow

1. Use a timestamped transcript, edit timeline, or user-supplied timestamp notes. If none are provided, request them or return section-title suggestions without times.
2. Identify meaningful topic or narrative changes; avoid a chapter for every minor beat.
3. Use supplied timestamps, format consistently as `MM:SS` or `HH:MM:SS` when appropriate, and ensure the first chapter begins at `00:00`.
4. Check ordering, duplicates, implausible time ranges, and that labels accurately describe what follows.
5. Keep chapter titles concise and useful; avoid clickbait or keyword stuffing.

## Output

Return a copy-ready chapter list, one timestamp and title per line. Then report **Timestamp assumptions** and any **gaps to verify**. If the supplied timeline is ambiguous, do not silently guess.
