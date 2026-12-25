---
name: yt-comment
description: Draft authentic YouTube comment replies, pinned comments, and moderation responses in the channel's voice. Use when engaging with viewers or preparing community replies.
---

# /yt-comment

Help the creator respond thoughtfully without impersonating viewers, inventing facts, or escalating conflict.

## Workflow

1. Use the comment, video context, channel voice, and desired goal supplied by the user. Ask for context only when a safe or accurate reply depends on it.
2. Classify the comment as a question, praise, critique, correction, spam, harassment, or sensitive disclosure.
3. Draft a concise reply that addresses the actual point. For factual questions, use provided evidence or clearly qualify uncertainty.
4. For criticism, acknowledge valid points and correct errors calmly; don't be defensive or promise changes the creator cannot control.
5. For sensitive disclosures, respond with empathy without soliciting private details or offering professional diagnosis. For threats or imminent safety concerns, recommend platform reporting and appropriate real-world help rather than engaging.
6. For pinned comments, ask a specific, low-friction question related to the video; don't bait engagement or request sensitive information.
7. Suggest hide/report/no-reply only when appropriate and explain why. Do not mass-generate deceptive engagement.

## Output

Return **Comment type**, **Suggested reply**, and optionally **Alternative tone** or **Moderation action**. Preserve the creator's voice and disclose when a factual response needs verification.
