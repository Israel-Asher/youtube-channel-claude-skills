# YouTube Channel Claude Skills

Eleven free Claude Code skills for YouTube workflows. Each folder name is the slash command; no paid services, API keys, or external integrations are required.

## Install

Clone this repository into your project, or copy `.claude/skills/` into an existing Claude Code project. To install for your user account, copy the skill folders into `~/.claude/skills/`. Restart Claude Code or start a new session after installing.

The repository also includes a `youtube-channel-manager` subagent in `.claude/agents/`. It preloads all 11 skills and routes work to the relevant workflow. Copy that file into `~/.claude/agents/` for user-level use.

## Skills

| Command | Use it for |
| --- | --- |
| `/yt-viral` | Stress-test and strengthen a video's reach and shareability potential |
| `/yt-script` | Write a script with 21 hook formulas and scored hook options |
| `/yt-package` | Develop and lint a title-thumbnail pairing |
| `/yt-edit` | Turn a transcript into an actionable edit decision list |
| `/yt-comment` | Draft thoughtful comment replies and pinned comments |
| `/yt-plan` | Build a channel strategy and practical publishing plan |
| `/yt-retention` | Diagnose supplied retention data and viewer drop-offs |
| `/yt-shorts` | Find self-contained Shorts cuts in long-form material |
| `/yt-seo` | Optimize search-oriented metadata without keyword stuffing |
| `/yt-chapters` | Create accurate chapters from timestamped content |
| `/yt-audit` | Audit supplied channel, video, packaging, and analytics materials |

## Working principles

- Bring your own context: channel details, scripts, transcripts, sources, and analytics are supplied by you.
- Skills do not access YouTube Studio or claim private analytics access. Retention and performance audits require user-provided data.
- Scores and recommendations are editorial heuristics, not predictions or guarantees of views, ranking, retention, or virality.
- The skills work with the language and constraints you provide.
- Verify factual claims, rights, privacy, and platform requirements before publishing.

## License

MIT. See [LICENSE](LICENSE).
