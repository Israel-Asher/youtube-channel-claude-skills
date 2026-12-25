# YouTube Channel Claude Skills

Eleven free, modular Claude skills for the YouTube workflow: channel strategy, ideas, research, outlines, scripts, packaging, editing, retention, Shorts, virality, and publishing. No API keys, paid services, or external integrations are required.

## Install

Copy the `skills/` directory into your Claude Code project as `.claude/skills/`, or copy individual skill folders there. To install for your user account, copy them into `~/.claude/skills/` instead.

Each skill lives in its own folder and has a `SKILL.md` entry point. Invoke one by describing the task it covers or by using its `/skill-name` command in Claude Code.

## Skills

| Skill | Use it for |
| --- | --- |
| `channel-strategy` | Define audience, promise, content pillars, and operating constraints |
| `video-idea-lab` | Generate and filter video concepts against audience fit and feasibility |
| `youtube-research` | Research a topic from supplied sources and separate evidence from assumptions |
| `video-outline` | Turn a validated idea into a structured, retention-aware outline |
| `youtube-scriptwriter` | Write a script using 21 hook formulas and score the selected hook |
| `title-thumbnail-pairing` | Lint titles and thumbnails together as one promise |
| `transcript-edit-decision-list` | Convert a timestamped transcript into an edit decision list |
| `retention-reader` | Diagnose supplied retention data and locate viewer drop-offs |
| `shorts-cutter` | Find self-contained Shorts cuts in a transcript or long-form video |
| `virality-engine` | Score and strengthen a concept's shareability and reach potential |
| `publish-optimizer` | Prepare metadata, chapters, pinned comment, and a release checklist |

## Working principles

- Bring your own context: channel details, source material, transcripts, and analytics are supplied by you.
- Skills do not fetch private analytics or claim access to YouTube Studio. Retention analysis requires a retention graph or exported data.
- Scores are editorial heuristics, not predictions or guarantees of views, retention, or virality.
- The skills work with the language and constraints you provide. Ask for another output language when needed.
- Verify factual claims, rights, privacy, and platform requirements before publishing.

## License

MIT. See [LICENSE](LICENSE).
