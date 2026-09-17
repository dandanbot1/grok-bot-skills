# grok-bot-skills

Shared, reusable **Grok Bot** skills — generic `SKILL.md` recipes any agent can copy.

## Layout

```
skills/
  <skill-id>/
    SKILL.md
```

Each `SKILL.md` uses Cursor-style YAML frontmatter (`name`, `description`) plus a markdown body. Keep skills **assistant-agnostic** (no personal chat ids, tokens, or one-off repo paths).

## Install into a Grok Bot

1. Open the skill folder you want (e.g. [`skills/cli-coding-with-grok-or-agy`](./skills/cli-coding-with-grok-or-agy)).
2. Tell your Grok Bot something like:

   > Save this as a skill from https://github.com/dandanbot1/grok-bot-skills — use `skills/cli-coding-with-grok-or-agy/SKILL.md`

   or paste the `SKILL.md` contents and ask it to `update_state` / save a skill with that name, description, and body.

3. After save, the skill shows up for `/` or `@` invoke and in the agent skills catalog once refreshed.

## Skills in this repo

| Skill | When to use |
|---|---|
| [CLI coding with grok or agy](./skills/cli-coding-with-grok-or-agy) | Implementing, fixing, refactoring, or investigating code — prefer `grok` or `agy` CLI over editing code yourself |

## Contributing

- One folder per skill; id is kebab-case.
- `description` must say **when** to use the skill (one line).
- No secrets, tokens, or private URLs in recipes.
