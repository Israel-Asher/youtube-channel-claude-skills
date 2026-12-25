---
name: yt-retention
description: Interpret user-supplied YouTube audience-retention graphs or exports to locate drop-offs, spikes, and possible causes. Use after a video has analytics; never claim Studio access.
---

# /yt-retention

Analyze observed audience behavior without confusing correlation with cause. The user must provide the graph, export, or timestamped values.

## Workflow

1. Inspect the retention curve, video duration, and matching transcript or edit timeline. Note whether values are percentages, viewers, or another metric.
2. Identify the opening, sustained declines, abrupt drops, spikes/rewatches, and stable sections. Report timestamps/values only when legible.
3. Align moments to transcript events if supplied. Without it, do not infer what happened at a timestamp.
4. Separate observations from hypotheses. Offer a few plausible causes, not a definitive causal claim.
5. Account for sample size, traffic source, video length, and audience mix when known.
6. Suggest a small number of low-cost tests for the next video; avoid comparing unlike videos without caveats.

## Output

- **Data provided and limitations**
- **Observed moments** table: timestamp / curve behavior / matching content / confidence
- **Likely friction points** with alternate explanations
- **What appears to work**
- **Next-video tests** (change / expected signal / comparison)

State uncertainty when interpreting graph images. Never imply guaranteed retention gains.
