---
name: transcript-edit-decision-list
description: Convert a timestamped video transcript into a practical edit decision list with keep, cut, move, and visual notes. Use when planning an edit from transcript text.
---

# Transcript Edit Decision List

Create an editor-friendly EDL grounded in the supplied transcript. Preserve the speaker's meaning and do not fabricate footage or exact timings.

## Process

1. Check whether timestamps are present and whether they are absolute video time or clip-relative. If unclear, state the assumption.
2. Read for the video's central promise and narrative progression. If not supplied, infer cautiously and label it.
3. Mark candidate sections as **KEEP**, **CUT**, **MOVE**, or **TIGHTEN**. Give a reason tied to clarity, repetition, pacing, proof, or payoff.
4. Retain necessary context, qualifications, and source attribution. Never cut a caveat in a way that changes the claim.
5. Suggest B-roll, on-screen text, graphics, or audio only as proposals; distinguish suggested assets from assets actually provided.
6. Do not manufacture timecodes. If timestamps are missing, use transcript quote anchors and ask for a timestamped transcript before producing a frame-accurate list.

## Output

Return an EDL table with:

| In–out / transcript anchor | Action | Edit instruction | Rationale | Visual/audio note |
| --- | --- | --- | --- | --- |

Then include **Proposed sequence**, **Continuity or fact-check risks**, and **Missing assets**. Preserve exact transcript snippets when useful for locating edits. Use concise, actionable instructions suitable for an editor.
