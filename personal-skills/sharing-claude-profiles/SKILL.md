---
name: sharing-claude-profiles
description: Use when running several Claude Code accounts side by side (one ~/.claude-<account> CLAUDE_CONFIG_DIR per login) and they should share plugins, skills, settings, hooks, history, projects/memory, trusted folders, permissions and MCP servers while keeping logins separate. Covers adding a new account, setting this up on a new machine, explaining or auditing what is shared, and undoing it.
---

# Sharing Claude Profiles

## Model

`~/.claude` is the single source of truth. Each account has its own
`~/.claude-<label>/` (used as `CLAUDE_CONFIG_DIR`) and reaches shared state in
one of two ways:

| How | What |
|-----|------|
| Symlink to `~/.claude/<name>` | `settings.json` `skills/` `projects/` `file-history/` `tasks/` `plugins/` `hooks/` `history.jsonl` `paste-cache/` `agents/` `commands/` `output-styles/` |
| Merged at launch by `claude-profile-sync` | From every `.claude.json` (`~/.claude.json` and each profile): `projects` (trust flags, `allowedTools`, per-project MCP), `mcpServers`, `githubRepoPaths` |
| Never shared (per account) | `.claude.json` itself (holds `oauthAccount`), Keychain credentials, `policy-limits*`, `remote-settings*`, `daemon*`, `jobs/`, `sessions/`, `session-env/`, `cache/`, `telemetry/`, `stats-cache.json`, `chrome/` |

`.claude.json` cannot be symlinked: it carries the login. The sync only adds
missing entries and unions lists into the launching profile; it never removes
anything, and other profiles pick changes up on their own next launch.

Each account starts through a launcher `~/.local/bin/claude-<label>`:

```sh
#!/bin/sh
export CLAUDE_CONFIG_DIR="$HOME/.claude-<label>"
"$HOME/.local/bin/claude-profile-sync" "$CLAUDE_CONFIG_DIR"
exec claude "$@"
```

## Scripts

- `scripts/claude-profile-share [--dry-run]`: idempotent migration. Merges each
  profile's real `plugins/` (installed_plugins, marketplaces, cache) and
  `paste-cache/` into `~/.claude`, merges and dedupes all `history.jsonl` by
  timestamp, then replaces each shared entry with a symlink. Originals go to
  `~/.claude-profile-backup/<timestamp>/<profile>/`.
- `scripts/claude-profile-sync <CLAUDE_CONFIG_DIR>`: the launch-time
  `.claude.json` merge. Swallows its own errors so it never blocks `claude`.
- `scripts/install [--dry-run] [<label> ...]`: copies both scripts into
  `~/.local/bin`, creates `~/.claude-<label>/` and a launcher for each new
  label (never overwrites an existing launcher), then runs `claude-profile-share`.

## Tasks

**Add an account:** run `scripts/install --dry-run <label>`, review, run it
without `--dry-run`, then `claude-<label>` and `/login`.

**New machine:** set up `~/.claude` (and `~/.claude/skills` pointing at
`~/llm-config/cli/claude/skills`, `hooks` at `~/llm-config/cli/claude/hooks`)
first, then `scripts/install <label> ...`.

**Audit:** `ls -la ~/.claude-*/` and check each shared name is a symlink into
`~/.claude`; a real file or directory there means that profile has drifted.
Re-running `claude-profile-share` fixes it (with backup).

**Undo for one profile:** remove its symlinks and move items back from
`~/.claude-profile-backup/<timestamp>/<profile>/`; original `.claude.json`
files are in `~/.claude-profile-backup/claude-json-<timestamp>/`.

## Gotchas

- Never change the `CLAUDE_CONFIG_DIR` string of an existing launcher, not even
  a trailing slash. Claude Code hashes that exact string to find the Keychain
  login, so changing it looks like a logged-out account. Older launchers here
  end in `/` for this reason; keep them that way.
- Always `--dry-run` first; `claude-profile-share` moves files.
- Plugins installed from any account land in the shared `plugins/`, so all
  accounts see them; per-account plugin sets are not supported.
- `projects/` is shared, so session transcripts and auto memory are visible to
  every account.
