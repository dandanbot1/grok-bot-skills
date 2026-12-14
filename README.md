# CLI skills (grok / agy)

Layout: `skills/<id>/SKILL.md`.

| Skill | Path | Use for |
|---|---|---|
| CLI coding with grok or agy | `skills/cli-coding-with-grok-or-agy/SKILL.md` | Implement, fix, investigate, or continue coding. Prefer grok; agy is coding-only. |
| Grok CLI chat | `skills/grok-cli-chat/SKILL.md` | General questions, web search, explanations, and chat follow-ups. grok only — never agy. |
| Trips source of truth in Notion | `skills/trips-source-of-truth-in-notion/SKILL.md` | Keep every trip in the Notion Trips database: update it on any booking or change, and read it before answering trip questions. |
| muse-cli | `skills/muse-cli/SKILL.md` | Install, log in to (browser cookies), and use the muse-cli client for a personal muse.ai agent. |

**Default:** if a CLI can do the job, use it. Coding goes to grok (agy only as a coding fallback). Questions and search go to grok only. Follow-ups resume the same directory’s session.

**Install:** save each `SKILL.md` name, description, and body as a Grok Bot skill.
