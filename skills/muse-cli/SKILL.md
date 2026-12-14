---
name: muse-cli
description: >-
  Use when asked to install, log in to, or use the muse-cli command-line client
  for a personal muse.ai agent (check status, read chats/threads/history, feed,
  goals, ideas, tasks, or send the agent a message), or when muse-cli needs auth
  setup.
---
# muse-cli: drive a personal muse.ai agent from the terminal

`muse-cli` (PyPI package `muse-cli`, repo https://github.com/nikships/muse-cli) is a Python CLI
for a personal muse.ai AI agent: chat, side chats, feed, goals, ideas, tasks, mail, spaces,
scheduled tasks. It uses the web app's own gateway: HTTPS auth with the user's browser
cookies, then an encrypted Noise-XX WebSocket to the user's personal VM. Every command
prints JSON except the interactive ones (`muse-cli` with no args, `tui`, `chat`).
Agents should always pass an explicit command; bare `muse-cli` opens an interactive UI.
The command is `muse-cli`, not `muse` (that name belongs to Muse Code on many machines).

Verified on a shared Linux box (14 Dec 2026) with muse-cli 0.3.33: install, `--version`,
`--help`, `auth export --help`, and the no-login error. Anything that needs a logged-in
account is marked **(unverified)**.

## 1. Install check

```bash
command -v muse-cli && muse-cli --version     # verified: /home/box/.local/bin/muse-cli, muse-cli 0.3.33
muse-cli --help >/dev/null && echo cli-ok
```

If missing (needs Python 3.10+; `uv` was already present on this box):

```bash
uv tool install muse-cli          # verified on this box
# or: pipx install muse-cli / pip install muse-cli
# full installer (also installs uv, Bun for the TUI, and the bundled skill to ~/.agents/skills/muse-cli):
# curl -fsSL https://raw.githubusercontent.com/nikships/muse-cli/main/install.sh | MUSE_CLI_NO_LAUNCH=1 bash
```

`uv tool` puts the binary in `~/.local/bin` (already on PATH for `box`).
Upgrade: `muse-cli update` (also refreshes an installed skill; `muse-cli update --skill` = skill only).
Set `MUSE_NO_UPDATE_CHECK=1` to silence the daily "new release" notice on stderr (it is not an error).

Git note for this box: `~/.gitconfig` rewrites `https://github.com/` to `git@github.com:`,
and SSH to GitHub is refused, so `git clone https://github.com/...` fails. Use the codeload
tarball instead: `curl -sL https://codeload.github.com/nikships/muse-cli/tar.gz/refs/heads/main`.
A source copy is at `/home/box/src/muse-cli` (tarball, not a git checkout). The bundled
upstream skill is `skills/muse-cli/SKILL.md` there.

## 2. Auth

There is no API key or OAuth device flow. Login = the user's muse.ai **browser session
cookies** (`hatch_sess` and friends), saved to `~/.config/muse-cli/cookies.txt` (mode 600).
Short-lived access/gateway tokens are cached in `~/.config/muse-cli/tokens.json` (mode 600,
15 min). Never print, log, or commit either file.

Check login status:

```bash
test -s ~/.config/muse-cli/cookies.txt && echo cookies-present || echo not-logged-in
muse-cli status     # logged in (unverified): JSON with VM id, chat count, unread, identity
                    # not logged in (verified): "auth error: no cookies at .../cookies.txt ...", exit code 2
```

Ways to log in (all need the account owner to sign in once):

- **Grok Bot box (verified 14 Dec 2026):** have a browser subagent sign in at https://muse.ai/
  in the box Chrome (email/phone, then the emailed Meta login code), then run
  `npm i -g agent-browser` (once) and `muse-cli auth export --browser agent-browser`.
  The box Chrome already exposes a local debugging port, so no chrome://inspect toggle is
  needed. Verify with `muse-cli status` (JSON with `vm_id`). Re-run the export when cookies expire.

- **Firefox (easiest, any OS):** owner logs in at https://muse.ai/ in Firefox, then run
  `muse-cli auth export` then `muse-cli status`. Firefox is not installed on this box.
- **Chrome on Linux (this box has Google Chrome):** needs `agent-browser` (not installed):
  `npm i -g agent-browser`. Then the owner, in the Chrome window they use for muse.ai:
  open `chrome://inspect/#remote-debugging`, tick "Allow remote debugging for this browser
  instance", open https://muse.ai/ logged in and keep that tab in front; then run
  `muse-cli auth export --browser agent-browser` (click Allow if Chrome prompts; rerun once
  if it failed before the click), then `muse-cli status`. Do not start a second Chrome with
  `--remote-debugging-port`: it is a different profile without the login.
  On a headless/shared box a browser the owner can sign in to may not be available.
- **Copy cookies by hand (works anywhere):** owner logs in at https://muse.ai/, opens
  DevTools (F12) > Application > Cookies > https://muse.ai, and the cookie string is written
  (by the owner or via a secure secret input, never pasted into chat) as one line:
  ```bash
  mkdir -p ~/.config/muse-cli
  # write: hatch_sess=...; other=...   (a Netscape jar or {"hatch_sess": "..."} JSON also works)
  chmod 600 ~/.config/muse-cli/cookies.txt
  muse-cli status
  ```
- **macOS only:** `muse-cli auth export` reads Chrome/Brave/Arc/Edge/Chromium directly
  (keychain prompt for "Safe Storage"; click Allow).

When a later command says the cookies expired (`auth error`), repeat the login step.
A WebSocket 502/503/504 is retried automatically and is not an expired login.

## 3. Common commands (read-only first)

All of these need login. `status` is verified; the rest are from the upstream docs **(unverified)**.

```bash
muse-cli status                                   # VM, chats, unread, identity
muse-cli threads                                  # main chat + side chats (session ids)
muse-cli history --limit 5                        # recent main-chat messages
muse-cli history --thread <session-id> --limit 5  # one side chat
muse-cli search "query" --limit 10                # search messages
muse-cli unread
muse-cli activity --limit 20
muse-cli feed --limit 5                           # also feed-status, feed-prompt
muse-cli goals                                    # goal <id>, goal-actions <id>
muse-cli ideas                                    # idea <id>
muse-cli tasks                                    # task-runs --job <id> --limit 5
muse-cli files --limit 20                         # media the agent produced
muse-cli download <seq|message-id|sandbox://...> -o DIR
muse-cli connectors --connected                   # connector <id>
muse-cli spaces                                   # space-share <slug>, space-export <slug> -o DIR/
muse-cli voices --search calm --limit 5 ; muse-cli voice
muse-cli email                                    # Muse Mail (per-account feature)
muse-cli nodes ; muse-cli travelers ; muse-cli avatar ; muse-cli peers
muse-cli watch --timeout 60                       # tail live events
```

Writes / side effects (act as the user inside their agent; only when asked, never loop):

```bash
muse-cli send "message" --thread <id> --wait 120  # send into a side chat + wait -> {"sent": true, "reply": {...}}
muse-cli send "message" --thread <id> --wait 0    # fire and forget
muse-cli feed-react <unit-id> love|like|dislike
muse-cli idea-exec <idea-id> ; muse-cli task-run <task-id>   # agent does real work
muse-cli session-start --title "x" ; session-rename/pin/archive/delete <id>
muse-cli delete-turn <message-id> ; muse-cli task-pause/task-resume/task-delete <id>
muse-cli raw <method> --body '{}' [--param k=v] [--query k=v] [-o FILE]   # any of 457 gateway methods
```

## Session management: one side chat per session

Prefer a fresh side chat for each new piece of work instead of the main chat: one side chat = one session.

1. New task or topic: `muse-cli session-start --title "<short topic>"`, then take the new session id
   from its JSON output (confirm with `muse-cli threads` if unclear).
2. Send every message for that work with `--thread <session-id>`, and read it back with
   `muse-cli history --thread <session-id>`.
3. Follow-ups on the same work reuse that side chat's id (look it up in `muse-cli threads` by title);
   never mix two tasks in one side chat.
4. Use the main chat (no `--thread`) only when the user explicitly asks for it.
5. Don't archive or delete side chats unless asked.

## 4. Gotchas

- Without cookies every data command exits 2 with `auth error: no cookies at ...` (verified).
- Exit codes: 2 auth error / bad args, 3 gateway error, 4 timeout, 130 Ctrl-C.
- `history` without `--thread` reads the main chat only.
- `send` without a `reply` means the agent was slower than `--wait`; the message still landed, check `history`.
- `send --download DIR` waits until the chat is quiet for 15 s (media arrives after text), capped by `--wait`.
- Muse Mail, Trusted Network (`peers`), Space templates, single-message delete are per-account; errors like `email_not_enabled` mean not enabled, not broken.
- `export-data -o DIR` downloads the whole agent data as a ZIP; run only when asked, keep private.
- Muse may pause an action for human approval in the app/TUI; the CLI cannot approve for the user.
- The gateway API is reverse engineered and unversioned; many calls failing at once means protocol drift (see `docs/PROTOCOL.md`).
- Running the upstream unit tests needs the package's dependencies (`uv run`); plain `python3 -m unittest` fails on missing modules.
