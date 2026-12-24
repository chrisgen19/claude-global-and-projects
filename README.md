# Claude Code — Global & Project Instructions

Personal [Claude Code](https://docs.anthropic.com/en/docs/claude-code) configuration for my development workflow. Contains global preferences, project-specific standards, and reusable skill files for WordPress and Next.js development.

Also includes Codex CLI configuration and a zsh launcher that defaults to sandboxed Auto-review.

## Structure

```
.
├── CLAUDE.md                              # Global preferences (all projects)
├── .zshrc-claude                          # Multi-account shell setup + terminal-mode reset hook (copy to ~/.zshrc)
├── .zshrc-codex                           # Codex Auto-review launcher + terminal-mode reset hook (copy to ~/.zshrc)
├── .zshrc-agy                             # agy launcher for next-steps + terminal-mode reset hook (copy to ~/.zshrc)
├── .tmux.conf                             # tmux mouse scrolling, history, next-steps alt+n (copy to ~/.tmux.conf)
├── statusline.sh                          # Status line template (copy to each account dir)
├── iterm-tab-status.sh                     # iTerm2 tab indicator (copy to ~/.local/bin/)
├── wt-tab-status.sh                        # Windows Terminal (WSL) tab indicator (copy to ~/.local/bin/)
├── prisma-prod-guard.sh                    # PreToolUse hook: confirm destructive Prisma commands on prod DBs
├── wt-dev.sh                               # dev server per git worktree in one tmux session, stable ports
├── claude-handoff.sh                       # list, brief or copy a session to another account (claude-handoff)
├── next-steps.mjs                          # suggested next prompts for Codex and agy, picked with ctrl+g or a herdr/tmux popup
├── agy/next-steps/                         # agy plugin: the Stop hook for next-steps
├── mcp-servers.json                        # Shared MCP servers, merged into every profile's .claude.json
├── install.sh                              # deploy repo -> live profiles, or --check for drift
├── update-plugins.sh                       # refresh marketplaces + update every plugin in each profile (claude-update-plugins)
├── docs/fzf-zoxide.md                      # fzf + zoxide cheat sheet and ~/.zshrc setup (WSL + Mac)
├── windows/                                # portable subset for a Windows machine
│   └── settings.json                       #   no hooks, no bash-dependent status line
├── claude/                                 # Deployed copy of ~/.claude (default, no CLAUDE_CONFIG_DIR)
│   ├── statusline-command.sh              #   router -> delegates to the right account script
│   ├── hooks/herdr-agent-state.sh         #   herdr SessionStart hook (herdr-managed, deployed by install.sh)
│   └── settings.json                      #   sanitized — see note below
├── claude-personal/                       # Deployed copy of ~/.claude-personal
│   ├── statusline.sh                      #   PERSONAL variant (cyan label)
│   └── settings.json                      #   sanitized — see note below
├── claude-work/                           # Deployed copy of ~/.claude-work
│   ├── statusline.sh                      #   WORK variant (yellow label)
│   └── settings.json                      #   sanitized — see note below
├── claude-dev/                            # Deployed copy of ~/.claude-dev
│   ├── statusline.sh                      #   DEV variant (green label)
│   └── settings.json                      #   sanitized — see note below
├── claude-yosh/                           # Deployed copy of ~/.claude-yosh
│   ├── statusline.sh                      #   YOSH variant (mauve label)
│   └── settings.json                      #   sanitized — see note below
├── claude-br/                             # Deployed copy of ~/.claude-br
│   ├── statusline.sh                      #   BR variant (blue label)
│   └── settings.json                      #   sanitized — see note below
├── codex/
│   ├── config.toml                        # Codex CLI config + TUI status line
│   ├── hooks.json                         # Codex tab-status and next-steps hooks (deployed by install.sh)
│   ├── hooks-trust.txt                    #   their /hooks trust hashes, pre-seeded by install.sh
│   ├── plugins-codex.txt                  # plugins installed in ~/.codex (per account)
│   └── plugins-codex-yosh.txt             # plugins installed in ~/.codex-yosh
├── .claude/skills/                        # Global skills (cross-project)
│   ├── pr-description/SKILL.md           # Generate PR descriptions from branch diff
│   ├── env-check/SKILL.md               # Audit env vars, secrets, and .env config
│   ├── security-audit/SKILL.md          # Scan for vulnerabilities (PHP + JS/TS)
│   ├── change-doc/SKILL.md              # File-by-file writeup of a completed change
│   ├── handoff/SKILL.md                 # Pick up a session another account started (uses claude-handoff)
│   ├── review-loop/                     # Claude + Codex review, cross-verify, auto-fix loop
│   │   ├── SKILL.md
│   │   └── pr-bots.sh                     #   Trigger, wait for and collect @codex / @claude PR reviews
│   ├── deep-dive/SKILL.md               # Research a system, output Markdown + PDF
│   ├── explain-code/SKILL.md            # Explain code with diagrams and analogies
│   ├── nextjs-conventions/              # Personal Next.js conventions (personal + dev only)
│   │   ├── SKILL.md
│   │   └── patterns.md                    #   Verified reference code: env, Prisma 7, Better Auth, DAL, actions, proxy
│   ├── theme-factory/                   # 10 preset themes (colours + fonts) for slides, docs and pages (Apache 2.0)
│   └── wp-backup/SKILL.md               # Export WordPress DB + zip files
├── wp-projects/
│   ├── CLAUDE.md                          # WordPress project standards
│   └── .claude/skills/wordpress/
│       ├── SKILL.md                       # Skill entry point
│       ├── scaffold.md                    # Boilerplate: classes, plugin bootstrap, build configs, SASS
│       └── patterns.md                    # Runtime: REST API, security, queries, WooCommerce, templates
└── nextjs-projects/
    ├── CLAUDE.md                          # Next.js project standards
    └── .claude/skills/nextjs/
        ├── SKILL.md                       # Skill entry point
        ├── scaffold.md                    # Boilerplate: layouts, configs, Prisma, proxy, env validation
        └── patterns.md                    # Runtime: data fetching, forms, Server Actions, Zustand, auth
```

## What's Inside

### Global `CLAUDE.md`
Shared conventions that apply to all projects:
- Communication style and response format
- Accuracy rules (read code before describing it, check installed library versions)
- Code style (TypeScript, naming conventions, quality rules)
- Tooling defaults (pnpm, Node 24 LTS)
- Tech preferences (Lucide React, Motion, Prisma/Drizzle)
- Deployment & hosting (Vercel, cPanel/VPS, Coolify, Docker)
- Git workflow (conventional commits, branch naming)
- Things to avoid (unrequested packages, over-engineering, hidden command errors)

### Global Skills (`.claude/skills/`)
Cross-project skills that work everywhere — copy to `~/.claude/skills/` for global availability:

**Git & review**
- **`/pr-description`** — Reads branch diff and commits, generates a structured PR description with a ready-to-use `gh pr create` command
- **`/change-doc`** — File-by-file explanation of a completed change, with mermaid diagrams, so you can see what was built and why
- **`/review-loop`**: Reviews the changes with Claude and Codex, either locally (Claude subagent + `codex` CLI) or through the `@codex review` / `@claude review` PR bots (asks which when a PR is open, or pass `--pr` / `--local`). `--native` runs the local Codex side as Codex's built-in `codex review` instead of the shared reviewer brief. Each finding is verified by the other model, confirmed low-risk ones are auto-fixed, lint/type-check/tests run, and the fixes are re-reviewed. Ends with a report and commit command; in PR mode it asks before pushing and replying to bot threads. `--triage-only` skips the fixing

**Auditing**
- **`/env-check`** — Audits environment variables: hardcoded secrets, `.gitignore` coverage, `.env.example` completeness, stack-specific misconfigurations
- **`/security-audit`** — Scans for common vulnerabilities (XSS, SQL injection, missing sanitization, exposed secrets) across PHP/WordPress and JS/TS/Next.js codebases

**Sessions**
- **`/handoff`**: Picks up a session another account started, e.g. after that account hit its 5h limit. Finds it with `claude-handoff list`, reads `claude-handoff brief`, checks the brief against git, PRs and CI, then reports what is done and what is left and asks before any outward-facing step. See [Session handoff](#session-handoff-between-accounts-claude-handoff)

**Understanding & documenting**
- **`/explain-code`** — Explains how code works using diagrams and analogies, with depth scaled to complexity
- **`/deep-dive`** — Researches a system or integration thoroughly, then writes it up as both Markdown (mermaid) and a print-ready PDF (inline SVG)
- **`/doc-coauthoring`** — Structured workflow for co-authoring documentation, proposals, specs and decision docs: transfers context, iterates on the draft, then verifies it works for its readers
- **`/theme-factory`**: Applies one of 10 preset themes (colours and font pairings) to slides, docs, reports and HTML pages, or generates a new theme. Apache 2.0, licence in the skill folder

**Stack-specific**
- **`/nextjs-conventions`** — Personal Next.js 16 conventions: App Router, strict TypeScript, Prisma 7, Better Auth, Zod 4, Server Actions, data access layer, Biome, pnpm
- **`/wp-backup`** — Backs up a WordPress site: exports the database as SQL and zips the files, for migration or archiving
- **`/mcp-builder`** — Guide to building MCP servers that expose an external API as well-designed tools, in Python (FastMCP) or Node/TypeScript (MCP SDK)

> `nextjs-conventions` is installed on the default, personal, dev and yosh accounts only; `work` and `br` get the other twelve. The default profile is a catch-all for bare `claude`, VS Code and desktop sessions, so it carries the full set.

### WordPress (`wp-projects/`)
Standards for custom theme and plugin development:
- Project structure (themes + plugins)
- PHP conventions (strict types, Yoda conditions, early returns)
- SASS/CSS (7-1 pattern, BEM, CSS custom properties)
- Security checklist (sanitization, escaping, nonces, prepared SQL)
- Performance targets and optimization patterns
- Scaffold and runtime code patterns (CPTs, REST API, WooCommerce hooks, asset enqueue)

### Next.js (`nextjs-projects/`)
Standards for App Router projects with TypeScript, Tailwind, and Prisma:
- Project structure (`src/` with app, components, lib, hooks, types, schemas)
- Component conventions (Server Components by default, `'use client'` only when needed)
- Data fetching, caching, and revalidation patterns
- Forms (Zod and Server Actions, React Hook Form for complex client-side forms)
- Scaffold and runtime code patterns (layouts, Prisma CRUD, auth, Zustand, proxy)

## How It Works

### Multi-account setup

I use five separate Claude accounts (personal, work, dev, yosh, and br) with isolated config directories. Add the following to your `~/.zshrc` (or copy from `.zshrc-claude`):

```bash
# Claude CLI accounts
function claude-personal { CLAUDE_CONFIG_DIR="$HOME/.claude-personal" claude "$@"; }
function claude-work { CLAUDE_CONFIG_DIR="$HOME/.claude-work" claude "$@"; }
function claude-dev { CLAUDE_CONFIG_DIR="$HOME/.claude-dev" claude "$@"; }
function claude-yosh { CLAUDE_CONFIG_DIR="$HOME/.claude-yosh" CLAUDE_CODE_DISABLE_AUTO_MEMORY=1 claude "$@"; }
function claude-br { CLAUDE_CONFIG_DIR="$HOME/.claude-br" claude "$@"; }

# Opt out of the superpowers plugin's version ping (brainstorming visual companion logo)
export SUPERPOWERS_DISABLE_TELEMETRY=1

# Launch VS Code with specific Claude account
function code-personal { CLAUDE_CONFIG_DIR="$HOME/.claude-personal" code "$@"; }
function code-work { CLAUDE_CONFIG_DIR="$HOME/.claude-work" code "$@"; }
function code-dev { CLAUDE_CONFIG_DIR="$HOME/.claude-dev" code "$@"; }
function code-yosh { CLAUDE_CONFIG_DIR="$HOME/.claude-yosh" CLAUDE_CODE_DISABLE_AUTO_MEMORY=1 code "$@"; }
function code-br { CLAUDE_CONFIG_DIR="$HOME/.claude-br" code "$@"; }
```

Or append the file directly:

```bash
cat .zshrc-claude >> ~/.zshrc
source ~/.zshrc
```

The file also adds the `_reset_tui_modes` precmd hook described under [Always use Auto-review from the terminal](#always-use-auto-review-from-the-terminal), which clears escape-sequence garbage (`9;5u`, `35;142;16M`) left at the prompt when a TUI exits without restoring the terminal. It is the same hook as in `.zshrc-codex`; `add-zsh-hook` skips the duplicate when both blocks are in `~/.zshrc`.

**Usage:**

| Command | What it does |
|---------|-------------|
| `claude-work` | Opens Claude CLI with `~/.claude-work/` config |
| `claude-personal` | Opens Claude CLI with `~/.claude-personal/` config |
| `claude-dev` | Opens Claude CLI with `~/.claude-dev/` config |
| `claude-yosh` | Opens Claude CLI with `~/.claude-yosh/` config |
| `claude-br` | Opens Claude CLI with `~/.claude-br/` config |
| `code-work .` | Opens VS Code with work Claude account |
| `code-personal .` | Opens VS Code with personal Claude account |
| `code-dev .` | Opens VS Code with dev Claude account |
| `code-yosh .` | Opens VS Code with yosh Claude account |
| `code-br .` | Opens VS Code with br Claude account |

Each account has its own `CLAUDE.md` and `skills/` directory:
- `~/.claude-work/CLAUDE.md` + `~/.claude-work/skills/*`
- `~/.claude-personal/CLAUDE.md` + `~/.claude-personal/skills/*`
- `~/.claude-dev/CLAUDE.md` + `~/.claude-dev/skills/*`
- `~/.claude-yosh/CLAUDE.md` + `~/.claude-yosh/skills/*`
- `~/.claude-br/CLAUDE.md` + `~/.claude-br/skills/*`

The `CLAUDE.md` paths can be symlinks to a single file so there is only one copy to edit. See [Global config](#global-config).

**yosh keeps as little conversation data as Claude Code allows.** It is a shared work account, so from these settings on, nothing from its sessions should persist beyond what Claude Code needs to run:

| What | Where it is set |
|------|-----------------|
| Auto memory off (no reads or writes to the memory directory) | `autoMemoryEnabled: false` in `claude-yosh/settings.json`, plus `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` on `claude-yosh` / `code-yosh`, which wins over any settings file |
| Background memory consolidation off | `autoDreamEnabled: false` |
| Prompt history (`history.jsonl`, the Up arrow) and session transcripts under `projects/` not written | `env.CLAUDE_CODE_SKIP_PROMPT_HISTORY: "1"` |
| Anything dated that still lands in the profile deleted after 1 day (backstop) | `cleanupPeriodDays: 1` |

**yosh sessions cannot be resumed.** With `CLAUDE_CODE_SKIP_PROMPT_HISTORY` set, Claude Code saves no transcript, says so at startup ("Transcript saving is off") and `--resume` / `--continue` find nothing. Finish a piece of work in the session that started it.

These settings only stop new writes. They do not delete what an already-used profile holds: earlier prompts stay in `history.jsonl` (Claude Code prunes its entries only in HIPAA mode, not by `cleanupPeriodDays`), and earlier transcripts stay in `projects/`. Run this once after deploying, from another account's terminal. Step 0 runs while yosh sessions are still open; close every yosh session before step 1, since a session that started before the settings keeps writing:

```bash
# 0. While yosh sessions are still open: save their session ids. A session
#    started with transcripts off leaves no .jsonl to read its id from; its
#    only record is sessions/<pid>.json, which may not outlive the session.
find ~/.claude-yosh/sessions -maxdepth 1 -name '*.json' -exec jq -r '.sessionId // empty' {} \; \
  >> ~/yosh-session-ids.txt

# Now close every yosh session.

# 1. Each session's scratchpad and task output live under the shared temp dir,
#    which claude purge does not touch. Remove yosh's by session id: from the
#    transcript names (so this must run before purge deletes them), the
#    registration files, and the ids saved in step 0.
{ find ~/.claude-yosh/projects -mindepth 2 -maxdepth 2 -name '*.jsonl' -exec basename {} .jsonl \;
  find ~/.claude-yosh/sessions -maxdepth 1 -name '*.json' -exec jq -r '.sessionId // empty' {} \;
  [ -f ~/yosh-session-ids.txt ] && cat ~/yosh-session-ids.txt; } |
  grep -E '^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$' | sort -u |
  while read -r sid; do
    find "/tmp/claude-$(id -u)" -mindepth 2 -maxdepth 2 -type d -name "$sid" -exec rm -rf {} +
  done
rm -f ~/yosh-session-ids.txt

# 2. Transcripts, prompt history, file history and the project entries in .claude.json.
CLAUDE_CONFIG_DIR=~/.claude-yosh claude purge --all --dry-run   # review the list, then rerun without --dry-run
```

Step 1 uses `find` rather than globs on purpose: it works the same in zsh (where an unmatched glob is an error) and bash, never expands to `*`, and only removes a temp dir whose name is exactly a yosh session id, so the other accounts' sessions in the same temp dir are left alone. The `grep` keeps only UUID-shaped ids, so an empty or malformed line can never become a `find -name` pattern. Two things `claude purge` leaves on purpose: `backups/` keeps up to 5 old `.claude.json` snapshots that may still hold project entries, and they rotate out on their own; `shell-snapshots/` holds the shell environment, not conversation. All of this deletes data on this computer only.

> **Note:** `code-work` / `code-personal` / `code-dev` only works when launching VS Code from the terminal. Opening VS Code from Spotlight, Dock, or Finder won't pick up the account.

### Status line

A status line covering account identity, model, git state, context usage and tokens left before auto-compact, subscription rate limits with a run-out time, the other accounts' usage when this one is running low, and session, daily and hourly cost. Icons, Catppuccin colours and dim `│` dividers are borrowed from [CCometixLine](https://github.com/Haleclipse/CCometixLine).

```
PERSONAL  chrisgen19 (chrisgen19)  ◆ [Opus 5.5] 1M hi think ◎ explanatory v NORMAL @ reviewer v2.1.330 id:4f7b85aa │ ▣ ~/claude-global │ ⎇ feature/statusline ^2 +1 ~3 ?2 │ ⑂ wt:icons │ ⇄ #42 approved
▰▰▰▰▰▰▰▰▱▱ 87% (in: 12k, cache: 180k) ⇲ 26k to compact ~3 turns │ ◷ 5h 72% ⇡34% ⇥ out 14:20 (2h05m)  7d 71% (1d6h) │ ≈ cache 14:02 hit 88% │ $ $9.84 │ ◷ 1h 14m │ +880 -212
⇆ other accounts: WORK 12% (8m ago)  DEV 3% (2h ago)
▶ localhost:3000 localhost:5173
```

Shown with the Unicode tier (`STATUSLINE_GLYPHS=unicode`). The default tier uses Nerd Font icons instead of these symbols, so a terminal without a Nerd Font shows boxes: set `STATUSLINE_GLYPHS=unicode` there.

**Line 1** — account label, git user with the Claude account in parens, model with context window size and session flags (`fast` / effort / `think`), output style (hidden when `default`), vim mode, agent name, Claude Code version, session id (first 8 characters, enough for [`claude-handoff`](#session-handoff-between-accounts-claude-handoff); `claude --resume` needs the full id, which `claude-handoff list` and `brief` resolve; the session name is not shown, since Claude Code puts it in the terminal tab title and `/rename` changes it there), working directory, git branch with dirty counts (`+staged ~modified ?untracked`), worktree (`wt:name`), and open PR number with its review state (`approved`, `changes`, `pending`, `draft`). The branch and PR number are OSC 8 links (Cmd+click in iTerm2): the PR uses `pr.url`, the branch is built from `workspace.repo` for github.com and gitlab.com, and is linked only when it tracks a branch on `origin` (the remote `workspace.repo` describes), pointing at that upstream branch rather than the local name. A branch tracking another remote, a local-only branch and a detached HEAD show plain text. If links show but do not click, Claude Code may not have detected the terminal's hyperlink support: launch it as `FORCE_HYPERLINK=1 claude`. Claude Code reads that variable, not this script ([docs](https://code.claude.com/docs/en/statusline#osc-8-links-not-clickable)).

Each group has an icon, and the folder, git, worktree and PR groups are separated by dim `│` dividers.

**Line 2** — context usage bar (10 cells, `▰▱`) with the tokens used (adds `(in: 12k, cache: 170k)` from 85%; reads 0% right after `/compact` until the next reply, because Claude Code sends no token counts until then), tokens left before auto-compact (`⇲ 26k to compact ~3 turns`, from 85% context), rate limit windows with reset countdowns, pace and run-out time, the gateway spend limit when one is set (`spend 63% $314/$500`), prompt cache expiry and hit rate (both hidden until a response has reported cache tokens), session cost (plus today's cost across all sessions and the current $/h with `CLAUDE_STATUSLINE_SHOW_TODAY=1`), elapsed wall clock, lines added/removed.

**Line 3**: the other accounts' last-known 5h usage (`⇆ other accounts: WORK 12% (8m ago)  DEV 3% (2h ago)`), only while this session's own 5h segment is yellow or red, which is the moment to switch. Each account shows its label in its own colour, its 5h percentage in its own severity colour and the age of that number, because it is only as fresh as that account's last render. A window that has already reset shows `reset` instead of a stale percentage. An account whose last payload had no 5h window (only 7d, so nothing is used in the current window) shows `fresh`, since it is the best one to switch to. A payload without a 5h window never wipes a reading whose window is still running: the stored one stands until it resets. An account whose 7d limit is at 100% shows `7d full` in red, whatever its 5h says, until that weekly window resets. An account with no data yet is left out, and so is one whose number is older than 5h. An account that shares this session's login email is never listed, so the account you are on is not offered as the one to switch to. A bare `claude` or VS Code session (the router, labelled `CLAUDE`) is matched to its real account by Claude email, and leaves that account out of the line.

**Line 4**: the dev servers running in the session's project (`▶ localhost:3000`, at most three, then `+N`), each an OSC 8 link to `http://localhost:<port>`. The line is left out when none are running, and moves up to line 3 when there is no other-accounts line. It used to end line 1, where a narrow terminal cut it off. See the Notes at the end of [iTerm2 tab status](#iterm2-tab-status) for how they are found.

**Pace and run-out time.** Pace is how far the window's used percentage is ahead of or behind the clock: `⇡34%` means 34 points more used than time elapsed, `⇣6%` means 6 points behind, `±0%` is on pace. When the current average rate would hit 100% before the window resets, `⇥ out 14:20` shows the local clock time it runs out (with the weekday, `out Thu 14:20`, when that is more than 24h away). It is coloured by the same severity as the segment: red above 100% projected or from 90% used, yellow from 70% used or 90% projected. Together they are the cue to switch accounts. Pace and the run-out time stay silent below 10% used, where a projection is noise, and the run-out time is hidden when the projection stays at or below 100%. The weekly and daily spend limits get the same treatment; a monthly one does not. The prompt cache shows the clock time it goes cold rather than a countdown, because the line is not redrawn between turns, exactly when the cache drains.

**Cost and today.** `$ $9.84` is this session's `cost.total_cost_usd`. `today` and `$/h` are hidden by default, since on a subscription they are not a bill and the 5h/7d pace already shows the burn; set `CLAUDE_STATUSLINE_SHOW_TODAY=1` to show them (`$ $9.84 · ∑ today $46.10 · ∂ $7.90/h`). The ledger below runs either way, because the compact `~N turns` estimate reads it. `∑ today $46.10` adds up every session's spend since local midnight, across all four accounts. On a Pro or Max subscription these figures are API-equivalent cost, what the same tokens would cost at API prices, not a bill. A session that started before midnight counts only what it spent since. After a cost drop (for example `/clear`) the spend so far is banked and counting restarts from zero, so `today` never goes down. `∂ $7.90/h` is the spend rate over the last hour of samples, shown once those cover at least 2 minutes, muted and turning yellow above $10/h. Each session keeps its own small state file (one per session, so concurrent sessions never overwrite each other), and cost samples are thinned to at most one every 2 minutes per session so the render time stays bounded. The state for earlier days is deleted on the first render of a new day. After midnight $/h starts low again, because only today's sessions count.

**Tokens to auto-compact.** From 85% context the line shows `⇲ 26k to compact`, yellow at 20k or less and `compact due` in red at 0, plus `~3 turns` (the left tokens divided by the average growth per turn over recent turns since the context last shrank, needing at least 3 samples). The compact point is the context window minus 20k (output reserve) minus 13k (buffer): 167k on a 200k window and 967k on 1M. It follows [CCometixLine](https://github.com/Haleclipse/CCometixLine)'s reading of Claude Code and **has not been checked against a real auto-compact**: treat the number as an estimate until that is done. The point moves with:

- `CLAUDE_CODE_AUTO_COMPACT_WINDOW` (env, clamped to 100k..1M) or `autoCompactWindow` in the account's `settings.json` or `.claude.json`: caps the window.
- `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` (env): moves the point earlier, never later.
- `DISABLE_COMPACT`, `DISABLE_AUTO_COMPACT` (env) or `autoCompactEnabled: false`: hides the segment.

The env vars are read from the status line's own environment, and the two settings from `$CLAUDE_CONFIG_DIR/settings.json` and `.claude.json`. Project-level `.claude/settings*.json` is not read. A corrupt `settings.json` hides the compact segment, and a corrupt `.claude.json` hides only the account email.

Every string from the payload is sanitised in the single `jq` pass: escape sequences, C0/C1 controls and bidi marks are stripped, so a crafted cwd, agent name or `pr.url` cannot recolour the line, move the cursor or plant a link.

Every segment hides itself when its data is absent, so the line stays short outside a git repo, on API billing, or early in a session.

#### Environment variables

| Variable | Values | Default | Effect |
|----------|--------|---------|--------|
| `STATUSLINE_GLYPHS` | `nerd`, `unicode`, `ascii` | `nerd` | Icon set. `unicode` swaps Nerd Font icons for plain symbols, `ascii` prints no icons and 7-bit text only (`\|` dividers, `^`/`v`/`+-` pace, `[==--]`-style bar, `>` for dev servers). An unknown value falls back to `nerd`. |
| `STATUSLINE_PALETTE` | `catppuccin`, `ansi` | `catppuccin` | `catppuccin` is 24-bit colour. `ansi` keeps the 8-colour output for a terminal without true colour, and ignores `ACCOUNT_COLOR`. There is no auto-detection, because whether Claude Code passes `COLORTERM` to the command is unverified and a wrong guess would silently drop the palette. |
| `CLAUDE_STATUSLINE_STATE_DIR` | a directory | `/tmp` | Where the per-session cost files, the per-account quota files and the context samples live. The tests point it at a throwaway directory. |
| `CLAUDE_STATUSLINE_SHOW_TODAY` | `1` | unset | Show today's cost across all sessions and the $/h rate after the session cost. Hidden otherwise; the session cost always shows. |

Set them in the `statusLine.command` string, per machine or per account:

```json
{
  "statusLine": {
    "type": "command",
    "command": "STATUSLINE_GLYPHS=unicode STATUSLINE_PALETTE=ansi bash ~/.claude-work/statusline.sh"
  }
}
```

or `export` them in the shell profile that starts `claude`.

#### Colours

Catppuccin Mocha, from CCometixLine's `catppuccin-mocha` palette (matches the published [Catppuccin](https://github.com/catppuccin/catppuccin) palette, MIT). Under `STATUSLINE_PALETTE=ansi` the categories that had no colour before stay plain and the rest keep the old 8-colour codes (green, yellow, red, cyan).

| Colour | Hex | Meaning |
|--------|-----|---------|
| ok | `#a6e3a1` | under 70%, staged, lines added, dev servers, DEV label |
| warn | `#f9e2af` | 70% or more, modified, ahead, $/h above $10, WORK label |
| crit | `#f38ba8` | 90% or more, projected over the limit, untracked, conflicts, lines removed, bypass mode |
| accent | `#89b4fa` | PR number, plan mode |
| muted | `#6c7086` | labels, ages |
| subtext | `#a6adc8` | secondary text: git user and account, context size, flags, version, `id:`, `wt:`, `draft`, token breakdown, spend amounts (plain dim under `ansi`) |
| separator | `#7f849c` | `│` and `·` |
| text | `#cdd6f4` | plain values |
| identity | `#b4befe` | model |
| workspace | `#94e2d5` | folder |
| vcs | `#74c7ec` | branch |
| context | `#cba6f7` | tokens to compact |
| quota | `#fab387` | quota icon, vim mode |
| cost | `#f9e2af` | cost, today |
| cache | `#89dceb` | cache icon, PERSONAL label |
| session | `#f5c2e7` | worktree |
| timing | `#f2cdcd` | duration |

The context bar and each rate limit window go green under 70%, yellow from 70% and red from 90%. `ACCOUNT_COLOR` is a 24-bit escape in the same ANSI-C quoted form, for example `ACCOUNT_COLOR=$'\033[38;2;249;226;175m'` for WORK.

Credits: layout ideas, icons and the palette come from [CCometixLine](https://github.com/Haleclipse/CCometixLine), the colours from [Catppuccin](https://github.com/catppuccin/catppuccin), the icon codepoints from [Nerd Fonts](https://www.nerdfonts.com/).

#### Setup

```bash
# Personal account
cp statusline.sh ~/.claude-personal/statusline.sh
# Edit ACCOUNT_NAME="PERSONAL" and ACCOUNT_COLOR=$'\033[38;2;137;220;235m' (Catppuccin sky)

# Work account
cp statusline.sh ~/.claude-work/statusline.sh
# Edit ACCOUNT_NAME="WORK" and ACCOUNT_COLOR=$'\033[38;2;249;226;175m' (Catppuccin yellow)

# Dev account
cp statusline.sh ~/.claude-dev/statusline.sh
# Edit ACCOUNT_NAME="DEV" and ACCOUNT_COLOR=$'\033[38;2;166;227;161m' (Catppuccin green)

# Yosh account
cp statusline.sh ~/.claude-yosh/statusline.sh
# Edit ACCOUNT_NAME="YOSH" and ACCOUNT_COLOR=$'\033[38;2;203;166;247m' (Catppuccin mauve)

# BR account
cp statusline.sh ~/.claude-br/statusline.sh
# Edit ACCOUNT_NAME="BR" and ACCOUNT_COLOR=$'\033[38;2;137;180;250m' (Catppuccin blue)
```

The `$'...'` quoting is required, not a style choice. The script prints its
lines with `printf '%s'`, so `ACCOUNT_COLOR` has to hold a real ESC byte
already. A plain-single-quoted `'\033[38;2;137;220;235m'` is literal characters
(backslash, zero, three, three, and so on), and the label renders as the
visible text `\033[38;2;137;220;235mPERSONAL`.

Then enable it in each account's `settings.json`:
```json
{
  "statusLine": {
    "type": "command",
    "command": "bash ~/.claude-work/statusline.sh",
    "refreshInterval": 60
  }
}
```

`refreshInterval` re-runs the script every 60 seconds so the rate limit countdowns stay honest while the session sits idle. Without it the status line only redraws when an assistant message arrives, and the countdown freezes. It runs locally and costs no tokens.

#### Terminal setup

Two terminal settings decide whether this looks right. Both live in the terminal's own config on each machine, not in this repo.

- **A Nerd Font**, for the default icons. Without one every icon renders as `?` or a box. Either install one (FiraCode Nerd Font is what these machines use) or set `STATUSLINE_GLYPHS=unicode` in the `statusLine` command.
- **App-set tab titles allowed.** Claude Code puts the session name in the tab title (`✳ <session name>`, a spinner while it works, renamed with `/rename`), which is why line 1 does not show it. The terminal has to let applications change the title.

**Windows Terminal (WSL).** In Settings, open the Ubuntu profile (or edit `settings.json` under `%LOCALAPPDATA%\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\`) and set:

```json
"font": { "face": "FiraCode Nerd Font" },
"suppressApplicationTitle": false
```

The second line matters even though `settings.json` may not mention the setting at all: WSL installs a profile fragment (`%LOCALAPPDATA%\Microsoft\Windows Terminal\Fragments\Microsoft.WSL\{<profile guid>}.json`) that sets `"suppressApplicationTitle": true`, so every tab just says `Ubuntu`. A value in `settings.json` overrides the fragment. Do not edit the fragment itself, as WSL rewrites it. The font family name is the one Windows lists (`FiraCode Nerd Font`), not the file name; a per-user font install works.

**iTerm2 (macOS).** In Settings → Profiles:

- **Text**: pick a Nerd Font as the font, or tick "Use a different font for non-ASCII text" and pick it there. To install one with Homebrew: `brew install --cask font-fira-code-nerd-font`.
- **General → Title**: keep "Applications in terminal may change the title" ticked (the default).

[iTerm2 tab status](#iterm2-tab-status) and the Windows Terminal hook only set tab colours and progress, never the title, so they do not compete with Claude Code's.

#### Keeping the five copies in sync

All five deployed scripts are identical except lines 14-15. Regenerate them from the root `statusline.sh` rather than hand-editing each, or they silently drift:

```bash
gen() {  # $1=account dir  $2=ACCOUNT_NAME line  $3=ACCOUNT_COLOR line
  { head -13 statusline.sh; printf '%s\n%s\n' "$2" "$3"; tail -n +16 statusline.sh; } > "$1/statusline.sh"
}

CC='# Catppuccin: PERSONAL 137;220;235, WORK 249;226;175, DEV 166;227;161, YOSH 203;166;247, BR 137;180;250'
AN='# or "PERSONAL" / "WORK" / "DEV" / "YOSH" / "BR"'

gen claude-personal "ACCOUNT_NAME=\"PERSONAL\"     $AN" \
  "ACCOUNT_COLOR=\$'\\033[38;2;137;220;235m'   $CC"
gen claude-work "ACCOUNT_NAME=\"WORK\"         $AN" \
  "ACCOUNT_COLOR=\$'\\033[38;2;249;226;175m'   $CC"
gen claude-dev "ACCOUNT_NAME=\"DEV\"          $AN" \
  "ACCOUNT_COLOR=\$'\\033[38;2;166;227;161m'   $CC"
gen claude-yosh "ACCOUNT_NAME=\"YOSH\"         $AN" \
  "ACCOUNT_COLOR=\$'\\033[38;2;203;166;247m'   $CC"
gen claude-br "ACCOUNT_NAME=\"BR\"           $AN" \
  "ACCOUNT_COLOR=\$'\\033[38;2;137;180;250m'   $CC"
```

Run it from the repo root: it regenerates the tracked `claude-*/statusline.sh`
copies, which is what CI diff-checks and what `./install.sh` deploys. Writing
straight into `~/.claude-*` instead would fix the live files while leaving the
tracked ones behind, and `./install.sh --check` would then report drift.

The `\$'\\033[38;2;137;220;235m'` escaping is what produces a literal `$'\033[38;2;137;220;235m'` in the
generated line, which is what the script needs. Regenerating with plain
`'\033[38;2;137;220;235m'` renders the label as visible text instead of colouring it.

The `head -13` / `tail -n +16` split assumes the config block sits on lines 14-15. Keep it there when editing the template header, or every regenerated copy loses its label.

Verify only the config block differs:
```bash
for a in personal work dev yosh br; do
  diff <(sed '14,15d' statusline.sh) <(sed '14,15d' ~/.claude-$a/statusline.sh) \
    && echo "$a: in sync"
done
```

#### Notes

- **Requires** bash 3.2+ (macOS stock `/bin/bash` works), `jq`, and `git`. Developed against Claude Code 2.1.235; the PR and rate limit fields need a recent version.
- Git state is cached for 5 seconds in `/tmp`, keyed per uid and per directory so concurrent sessions in different repos cannot overwrite each other's branch.
- Cost, quota and context state lives under `CLAUDE_STATUSLINE_STATE_DIR` (default `/tmp`) in files keyed by uid. A render where nothing changed rewrites no state file and adds no `mv`; the suite asserts the git, ledger, quota and formatting paths of a warm render stay under 5 times a baseline measured in the same run (a bash, one `jq` and one `date`; `STATUSLINE_PERF_FACTOR`), which catches a heavy regression but not a single extra fork. The dev-server section is excluded: a hot dev cache in the suite would write fixture servers into the shared `/tmp` cache, so a fork added there is not caught.
- The other-accounts line only knows what each account last rendered, so an account you have not used recently is missing or shows an old age.
- **Known limits.**
  - *Midnight gap:* a session that started before midnight starts counting `today` from its first render after midnight, so spend between midnight and that render is not counted. With `"refreshInterval": 60` an open session renders at least once a minute, so the gap is at most one refresh interval of activity.
  - *Daylight saving:* local times use the UTC offset at render time. On a daylight-saving change day, `today`'s midnight boundary can be an hour off, and an `out` time on the other side of a change (a 7d or weekly run-out days away) shows an hour off, near midnight possibly with the wrong weekday. Converting through the timezone would add a `date` fork per render. Timezones without daylight saving are not affected.
- All session data arrives as JSON on stdin from Claude Code. The script only formats it — see the [status line docs](https://code.claude.com/docs/en/statusline) for the full schema.

### iTerm2 tab status

Paints the iTerm2 tab of whichever session is running, so you can see at a glance which
of several tabs still needs you. Driven entirely by hooks — no polling, no daemon.

| State | Tab | Fired by |
|-------|-----|----------|
| Working | steady orange (`PULSE=1` for the breathing animation) | `UserPromptSubmit`, `PostToolUse` |
| Needs input or permission | red, dock bounces until focused, `input?` badge | `Notification` |
| Finished | blinks green x4 then stays green, one dock bounce, `done` badge | `Stop` |
| Idle / cleared | tab colour removed | `SessionStart`, `SessionEnd`, `StopFailure`, an interrupt with no queued next message |

#### Setup

One shared copy serves every account — the hooks reference it by absolute path:

```bash
mkdir -p ~/.local/bin
cp iterm-tab-status.sh ~/.local/bin/claude-iterm-tab-status.sh
chmod +x ~/.local/bin/claude-iterm-tab-status.sh
```

Then wire it into each account's `settings.json` (already present in the tracked copies):

```json
{
  "hooks": {
    "UserPromptSubmit": [{ "hooks": [{ "type": "command", "command": "bash ~/.local/bin/claude-iterm-tab-status.sh busy",    "async": true }] }],
    "PostToolUse":      [{ "hooks": [{ "type": "command", "command": "bash ~/.local/bin/claude-iterm-tab-status.sh busy",    "async": true }] }],
    "Notification":     [{ "hooks": [{ "type": "command", "command": "bash ~/.local/bin/claude-iterm-tab-status.sh waiting" }] }],
    "Stop":             [{ "hooks": [{ "type": "command", "command": "bash ~/.local/bin/claude-iterm-tab-status.sh done",    "async": true }] }],
    "StopFailure":      [{ "hooks": [{ "type": "command", "command": "bash ~/.local/bin/claude-iterm-tab-status.sh reset" }] }],
    "SessionStart":     [{ "hooks": [{ "type": "command", "command": "bash ~/.local/bin/claude-iterm-tab-status.sh reset" }] }],
    "SessionEnd":       [{ "hooks": [{ "type": "command", "command": "bash ~/.local/bin/claude-iterm-tab-status.sh reset" }] }]
  }
}
```

`async: true` on `busy` and `done` keeps the ~2s blink animation off the critical path.

> Because `CLAUDE_CONFIG_DIR` replaces the config home outright, the accounts share
> nothing — hooks added to one do **not** apply to the others. Every account needs its
> own entry, which is why all four tracked `settings.json` files carry the block.

#### How it works

The tab is painted with iTerm2's proprietary escape sequences — `OSC 6;1;bg;...` for the
tab colour, `OSC 1337;SetBadgeFormat` and `RequestAttention` for the badge and dock bounce.

The awkward part is getting those bytes to the terminal at all. **Hooks are spawned
detached from the controlling terminal**, so `/dev/tty` fails with `device not configured`,
and `ps -o tty= -p $PPID` reports `??` because the immediate parent is an intermediate
shell with no tty either. The script therefore walks up the process tree until it finds the
`claude` CLI, which does own the pty, and writes straight to that device:

```bash
find_tty() {
  local p=$PPID t a i=0
  while [ "$i" -lt 8 ] && [ -n "$p" ] && [ "$p" != 0 ] && [ "$p" != 1 ]; do
    read -r t a <<< "$(ps -o tty=,ppid= -p "$p")"
    case "${t:-??}" in
      '?' | '??') ;;
      *) printf '%s' "$t"; return 0 ;;
    esac
    p="$a"; i=$((i + 1))
  done
  return 1
}
# -> /dev/ttys006
```

The orange pulse is a detached background loop, tracked by a pidfile keyed to the tty in
`$TMPDIR`. Consequences worth knowing:

- **`busy` is idempotent.** It has to be — it is wired to `PostToolUse`, which fires
  constantly. A repeat call finds the running animation and returns immediately rather
  than stacking a second one. That is also what restores orange after you approve a
  permission prompt, since there is no "permission granted" event to hook.
  Two hooks *can* still race past that check and both spawn a loop, so ownership of the
  pidfile is re-tested every frame using shell builtins only (no fork): the loser exits
  within one 0.15s tick rather than fighting for the tab.
- **Every transition claims the tab** by writing its pid to a generation file, and the
  `done` path re-checks that claim before each write. Since `Stop` runs asynchronously,
  its ~1.8s animation would otherwise keep painting after a new prompt or a `SessionEnd`
  had already moved on, leaving a green tab over a session that is actually working.
  A superseded blink aborts mid-animation. The claim also gates the *teardown* that runs
  before the blink — stopping the pulse and writing the `done` state — because those are
  destructive: applied to a session that had already moved on they would strand it with
  no animation and suppress its red "needs input" tab. `done` additionally captures the
  pulse pid *before* claiming, so it can only ever stop the animation that was live when
  it started, never one a racing `busy` has since begun.
- **A pid is never signalled without confirming what it is.** Pidfiles can outlive their
  animation (the `claude` process died, the tty vanished, the iteration cap hit) and the
  OS reuses pids, so `kill` is gated on the target's command line actually being one of
  these animation processes. A self-exiting loop also clears its own pidfile, but only
  while it still owns it.
- **The animation cannot outlive its session.** Every ~2s it re-checks that the tty still
  exists and the `claude` process is alive, plus a hard iteration cap as a backstop.
- **Interrupting a turn (Esc or Ctrl+C) fires no hook.** `Stop` is documented not to run
  on a user interrupt, so the tab would stay orange. Claude Code does write a
  `[Request interrupted by user]` line to the session transcript, so `busy` starts a
  `__watch` process that follows the hook's `transcript_path` and resets the tab when that
  line appears. `done` and `reset` kill it, a `mkdir` lock stops concurrent `busy` hooks
  from starting two, and it exits on its own once `claude` does. API errors fire
  `StopFailure` instead of `Stop`, which is wired to `reset`.
  Esc with a message queued sends that message straight away as a new turn, so the
  watcher first checks for the queue's `dequeue` line: if one landed at the interrupt, it
  leaves the tab busy and keeps watching for that turn's own interrupt.
  `UserPromptSubmit` cannot be used for this, since it fires when a message is queued,
  not when it is sent.
- **Known gap: Esc before the response starts.** Esc pressed within about a second of
  Enter (measured up to 1.0s on Haiku 5.5; Esc at 1.5s interrupted normally) does not
  interrupt the turn: Claude Code cancels the submission and puts the prompt back in the
  input box. `UserPromptSubmit` has already turned the tab orange, and nothing records the
  cancel (no interrupt line, no `Stop`, no idle `Notification` within 80s), so the tab
  stays orange until you resubmit and that turn finishes, or run `/clear`.
- **Accounts in different tabs never collide**, because state is keyed by tty name.
- A state file stops Claude Code's 60-second idle `Notification` from flipping a finished
  green tab to red — `waiting` is ignored when the state is already `done`.

#### Knobs

At the top of the script:

| Variable | Default | Effect |
|----------|---------|--------|
| `PULSE` | `0` | `1` = breathing orange animation instead of steady orange — see warning below |
| `BADGE` | `1` | `0` = no translucent in-pane badge |
| `BLINKS` | `4` | Green blink cycles on completion |
| `BLINK_DELAY` / `PULSE_DELAY` | `0.22` / `0.15` | Animation timing, seconds |

Colours are the `tabcolor r g b` calls in each branch of the `case`.

| State | RGB | Contrast vs white tab text |
|-------|-----|----------------------------|
| Working | `178, 98, 0` | 4.53:1 |
| Needs input | `218, 58, 58` | 4.52:1 |
| Finished | `27, 134, 80` | 4.59:1 |

> **Keep these dark.** iTerm2 draws the tab label in light text, so a mid-bright
> fill leaves the label unreadable sitting on top of it. The original values
> (`255,140,0` and `40,200,120`) measured 2.33:1 and 2.18:1 — bright enough to
> require dark text, against a terminal drawing light text. Every colour above
> clears the 4.5:1 WCAG AA threshold, and the `PULSE=1` ramp is scaled so even
> its brightest frame lands exactly on the steady Working colour.

> **Do not turn `PULSE` back on.** The animation repaints the tab every
> `PULSE_DELAY` (0.15s) by writing an OSC sequence straight into `/dev/ttysNNN`,
> from a process with no coordination with Claude Code — which is rendering a
> fullscreen TUI (and, with `terminalProgressBarEnabled`, its own OSC progress
> sequences) to that same pty. Roughly 7 times a second, a pulse write can land
> mid-sequence; the pulse's leading `ESC` is then swallowed by the unterminated
> sequence and iTerm2 prints the payload as literal text at the cursor — a
> fragment like `6;1;bg;red;brightness;178` appears typed into the prompt input
> box.
>
> `PULSE=0` reduces this to one write per state transition. If a fragment does
> leak, the value names the state that wrote it: `178`/`98`/`0` Working,
> `218`/`58`/`58` Needs input, `27`/`134`/`80` Finished. The last comes from the
> `done` blink (`BLINKS` x 2 writes) — set `BLINKS=0` if you see it. Under
> `PULSE=1` the fragment instead carries a ramp frame from `84 + 94*L/100`
> (red 84–178). The original incident, before the colours were darkened, showed
> `136` — frame `L=12` of the old `120 + 135*L/100` ramp.

#### Notes

- **macOS + iTerm2 only.** The escape codes are iTerm2 extensions. The script exits
  cleanly when `$TERM_PROGRAM` is not `iTerm.app`, so it is harmless to install
  everywhere. For WSL in Windows Terminal, see
  [Windows Terminal tab status](#windows-terminal-tab-status-wsl) below.
- **Dev server links come from the status line, not footer badges.** No profile sets
  `footerLinksRegexes`. Footer badges are regex matches on conversation text and never
  check a port, so they showed whatever localhost URL was last printed, running or not
  (printing the badge list itself once filled all five slots with dead links), and a
  server started outside the session never got one. A GitHub Actions run badge had the
  same problem: CI run URLs from `gh pr checks` filled every slot.
- Instead, the last line of the status line (line 4, or line 3 when there is no other-accounts line) shows `▶ localhost:3000` for each dev server
  actually listening whose working directory is the session's project or inside it
  (`workspace.project_dir`, else the cwd), each an OSC 8 link to `http://localhost:<port>`,
  at most three, lowest port first. It works on any port with no list to maintain.
  Details:
  - Listeners come from `lsof` on macOS and `ss` on Linux, filtered to dev runtimes
    (`node`, `bun`, `deno`, `php`, `python`, `ruby`). On Linux the runtime is read from
    the executable (`/proc/PID/exe`), not the process name `ss` reports: the official
    Node 24 builds name their main thread `MainThread` and Next.js retitles itself
    `next-server`, and both show up as the process name there. Postgres, MySQL, nginx
    and mailpit are not shown. Docker-published ports and Herd/Valet `*.test` sites are
    out of scope.
  - Not `netstat`, although it is ~3ms against `lsof`'s ~27ms: on this Mac it printed
    nothing, exit 0, whenever an ancestor process was Homebrew's bash, which the
    `bash` in the status line command can be.
  - The listener list is cached for 10s in `/tmp/claude-statusline-devlisten-$UID`,
    shared by all sessions; each server's working directory is cached per pid for 10
    minutes (`devcwd-$UID-<pid>`). A warm render costs about 4ms more than without the
    segment, a rescan about 30ms, and a never-seen server one ~21ms `lsof` the first time.
    `CLAUDE_STATUSLINE_DEV_MAX_AGE=0` turns the listener cache off (the tests do).
  - A session in the home directory shows none: every server under `~` would match.
- For a cross-platform equivalent, Claude Code's built-in `"terminalProgressBarEnabled": true`
  emits `OSC 9;4`, which Windows Terminal renders as taskbar progress. It is emitted
  in-process, so it sidesteps the detached-terminal problem entirely.

### iTerm2 Claude Code integration

iTerm2 3.7 detects Claude Code sessions natively and shows their state (`working`,
`waiting`, `idle`) in the **Session Status** toolbelt tool and under the tab title.
It is driven by a `cc-status` hook, not escape codes — it talks to iTerm2 over a unix
socket, so unlike the tab-colour script above it cannot collide with the TUI's own
writes to the pty.

Turn it on with iTerm2's setup wizard, which also installs a **Workgroup** pairing a
Claude session with a diff pane and a code-review pane. Open the toolbelt with `⌘⇧B`
to see the status list; **Settings > Arrangements > Workgroups** to customise the
panes; **iTerm2 > Uninstall Claude Code Integration** to reverse the lot.

#### Why the hook is tracked here

The wizard writes its hook to `~/.claude/settings.json` only — it has no idea
`CLAUDE_CONFIG_DIR` exists. With the multi-account setup above that file is never
read as user settings, so the integration appears to do nothing: status shows up
only in sessions whose working directory happens to make `~/.claude/settings.json`
the *project* settings file. All four account files therefore carry the hook.

It is rewritten from the wizard's absolute path to a guarded form:

```
[ -x ~/.config/iterm2/cc-status ] || exit 0; exec ~/.config/iterm2/cc-status
```

`~` drops the hardcoded username, and the guard makes it a clean no-op (exit 0) on
any machine without iTerm2 — Linux and WSL included. Unguarded, the missing binary
exits 127 and reports a failed hook on all ten events. `exec` preserves stdin, so
the hook still receives its JSON payload.

Because these are tracked, `install.sh` will restore them — including after an
**Uninstall Claude Code Integration**, which only cleans `~/.claude/settings.json`.
Remove them from the four tracked files as well if you want the uninstall to stick.

### Windows Terminal tab status (WSL)

`wt-tab-status.sh` is the same indicator for Claude Code running in WSL inside Windows
Terminal. Same hooks, same states, same tty discovery and claim logic, different escape
codes. Tested on Windows Terminal 1.22, WSL2, Claude Code 2.1.274.

| State | Tab | Taskbar | Fired by |
|-------|-----|---------|----------|
| Working | orange, spinning ring | indeterminate | `UserPromptSubmit`, `PostToolUse` |
| Needs input or permission | red, red ring | red | `Notification` |
| Finished | blinks green x4 then stays green, full ring | full, green | `Stop` |
| Idle / cleared | colour and ring removed | cleared | `SessionStart`, `SessionEnd`, `StopFailure`, an interrupt with no queued next message |

#### Setup

`./install.sh` deploys it next to the iTerm2 script, and the tracked `settings.json` files
already call both. By hand:

```bash
mkdir -p ~/.local/bin
cp wt-tab-status.sh ~/.local/bin/claude-wt-tab-status.sh
chmod +x ~/.local/bin/claude-wt-tab-status.sh
```

The hooks block is the iTerm2 one with `claude-iterm-tab-status.sh` swapped for
`claude-wt-tab-status.sh`. Each script exits straight away on the wrong terminal
(`$TERM_PROGRAM` for iTerm2, `$WT_SESSION` for Windows Terminal), so one settings file
serves both machines.

#### How it works

| iTerm2 | Windows Terminal |
|--------|------------------|
| `OSC 6;1;bg;...` tab colour, any RGB | `DECAC` (`CSI 2;fg;bg,\|`), a 256-colour palette index |
| `OSC 1337;RequestAttention` dock bounce | `OSC 9;4` progress state on the tab and taskbar |
| `PULSE=1` background animation loop | `OSC 9;4;3`, animated by Windows Terminal itself |
| `OSC 1337;SetBadgeFormat` badge | none, dropped |

- **Tab colour.** `DECAC` item 2 ("window frame") is the tab colour in Windows Terminal.
  It takes palette indices, not RGB, so the colours are the xterm cube entries nearest the
  iTerm2 ones. Windows Terminal picks a contrasting label colour itself, so the iTerm2
  contrast rule does not apply here. The reset is `CSI 2;263;264,|`: 263 and 264 are
  Windows Terminal's own frame colour slots, so pointing the alias back at them restores
  the profile default (no colour, or the profile's `tabColor`). See
  `AdaptDispatch::AssignColor` and `Terminal::GetTabColor` in
  [microsoft/terminal](https://github.com/microsoft/terminal).
- **No animation loop.** The spinner is drawn by Windows Terminal, so there is no pidfile,
  no `kill`, and none of the `PULSE` leak risk. The only multi-write path left is the
  `done` blink, still guarded by the claim.
- **Linux tty names contain a slash** (`pts/6`), so the state files flatten it:
  `/tmp/claude-tab-pts-6.state`.
- **State lives in `${TMPDIR:-/tmp}`**, not `$XDG_RUNTIME_DIR`: WSL sets that variable
  without always creating `/run/user/<uid>`.
- **Interrupts** reset the tab through the same transcript watcher as the
  [iTerm2 version](#iterm2-tab-status), here a background subshell ended by GNU
  `tail --pid`, and have the same gap when Esc lands before the response starts.

#### Knobs

| Variable | Default | Effect |
|----------|---------|--------|
| `PROGRESS` | `1` | `0` = leave the tab ring and taskbar alone |
| `BELL` | `0` | `1` = also ring the bell on "waiting" (sound or flash, per Windows Terminal's `bellStyle`) |
| `BLINKS` / `BLINK_DELAY` | `4` / `0.22` | Green blink cycles and timing, seconds |
| `COLOR_BUSY` / `COLOR_WAITING` / `COLOR_DONE` | `130` / `160` / `29` | Palette indices: `#af5f00`, `#d70000`, `#00875f` |

#### Notes

- **WSL + Windows Terminal only.** Native Windows has no pty device to write to, and
  `windows/settings.json` carries no hooks anyway.
- A tab opened with `wt --tabColor` ignores `DECAC`: the command-line colour wins.
- Claude Code's own `terminalProgressBarEnabled` also writes `OSC 9;4`. If the ring
  flickers between the two, set `PROGRESS=0` and keep the tab colour only.
- Not tmux-aware: inside tmux the sequences would need passthrough wrapping.
- Codex drives the same two scripts from `codex/hooks.json`, but only when it runs with
  `--no-daemon`. See [Tab status hooks](#tab-status-hooks).

### Prisma production guard

`prisma-prod-guard.sh` is a `PreToolUse` hook on `Bash` in all four profiles (default,
personal, work and dev). When Claude runs `prisma migrate dev`, `migrate reset`,
`migrate resolve`, `db push` or `db execute` (via `npx`, `bunx`, `pnpm`, `yarn` or bare)
and the database URL points at a production host, it returns
`permissionDecision: "ask"`. You get a permission prompt naming the `.env` file, and the
command runs once you approve it. It **never blocks**: working against the live
databases on purpose is a normal workflow.

- **Package scripts count.** `pnpm db:push`, `npm run db:migrate`, `bun run build` or
  `npm start` are resolved against `package.json`, so a `build` or `start` script that
  runs `prisma db push` gets the same prompt. The prompt names the script.
- **Where it looks for the URL:** the command itself, `$DATABASE_URL`, and `.env`,
  `.env.local`, `.env.development`, `.env.development.local` and `prisma/.env` in the
  session directory and each directory the command `cd`s into. Chained relative `cd`s
  are followed, and quoted paths with spaces are kept whole.
- Only `*DATABASE*_URL`-style lines are read, so a site URL on the same domain does not
  trigger it. `generate`, `migrate deploy` and `studio` pass straight through.
- Without `jq` it reports a non-blocking hook error on Prisma and package commands
  instead of silently allowing them.

Not covered, on purpose: env files chosen explicitly on the command line
(`dotenv -e .env.production`, `--env-file`), a `.env` beside a `--schema` outside
`prisma/`, `pnpm -C <dir>` / `--filter`, and scripts that call other scripts. None of
the local projects use these; add them if that changes.

Production hosts are **machine-local** and never committed (this repo is public). Put
them in `~/.config/prisma-prod-guard/hosts`, one extended-regex fragment per line:

```bash
mkdir -p ~/.config/prisma-prod-guard
cat > ~/.config/prisma-prod-guard/hosts <<'EOF'
# Production DB hosts (extended regex, one per line)
203\.0\.113\.10
example\.dev
EOF
```

Without that file the hook exits immediately and does nothing, so deploying it to a
machine is safe before the hosts are set. `install.sh` deploys it to
`~/.local/bin/prisma-prod-guard`.

### Token profiler hooks

All four profiles run [claude-profiler](https://github.com/chrisgen19/claude-profiler) on
`PostToolUse`, `Stop`, `SessionEnd` and `SubagentStop`, all async:

```
[ -x ~/.local/bin/claude-profiler ] || exit 0; exec ~/.local/bin/claude-profiler hook <Event>
```

**This repo does not ship the profiler, and `install.sh` does not deploy it.**
`~/.local/bin/claude-profiler` comes from that repo's own `install.sh`, which symlinks
`token_profiler.py` there. Until it has run, the guard makes every profiler hook exit
quietly, so deploying these settings to a new machine is safe but records nothing. To turn
profiling on:

```bash
git clone https://github.com/chrisgen19/claude-profiler ~/projects/claude-profiler
~/projects/claude-profiler/install.sh
```

The profiler's installer also adds its own hooks to every `~/.claude*/settings.json`. Use a
version that recognises the `claude-profiler` command above as already installed, or it
adds a second set of `python3 ~/.claude/hooks/token_profiler.py` hooks and every event is
recorded twice. If that happens, `./install.sh --check` shows the extra hooks as drift.

### Worktree dev servers (`wt-dev`)

`wt-dev.sh` runs a dev server for each git worktree of a repo inside one tmux session, so
every branch's output is one keystroke away and its URL never moves. `install.sh` deploys
it to `~/.local/bin/wt-dev`. It needs tmux (`sudo apt install tmux` / `brew install tmux`).

```bash
wt-dev                   # every worktree of the current repo
wt-dev main feature/x    # only these branches
```

- **One window per worktree,** named `<branch> :<port>` and opened in that worktree. Running
  `wt-dev` again from any worktree re-attaches instead of starting a second copy. The
  session is named after the main worktree's directory.
- **Stable ports.** The port is `3100 + cksum(branch) % 900`, so a branch always gets the
  same URL, on both machines (POSIX `cksum` is the same on macOS and Linux). Next.js's own
  fallback hands out 3000, 3001, 3002 in whatever order the servers happened to start.
  Two branches can land on the same port (rare, there are 900): `wt-dev` warns when that
  happens, so start one of them on its own.
- **Per-repo dev command,** with `{port}` replaced by the worktree's port. First match wins:
  1. `WT_DEV_CMD` env var, for a one-off: `WT_DEV_CMD='pnpm dev --port {port}' wt-dev`
  2. `git config wt.devcmd '...'`, stored in the repo's `.git/config`: every worktree
     shares it and nothing is committed to the project
  3. `PORT={port} pnpm dev`
- Worktrees whose directory is gone are skipped, with a hint to run `git worktree prune`.

A dev script that hardcodes `--port` ignores `PORT`, and in a monorepo the root `dev`
script often starts every app at once. Point `wt-dev` at one app and pass a second
`--port`: pnpm appends extra args to the end of the script, and Next.js uses the last
`--port` it is given.

```bash
git config wt.devcmd 'pnpm --filter web dev --port {port}'
```

Inside the session every tmux key starts with `Ctrl-b`:

| Keys | Does |
|------|------|
| `Ctrl-b` `w` | Pick a window, with a live preview of its output |
| `Ctrl-b` `0`-`9` / `n` / `p` | Jump to a window / next / previous |
| `Ctrl-b` `[` | Scroll mode (`q` to leave). With the repo's [`.tmux.conf`](#tmux-config-tmuxconf), the mouse wheel scrolls too |
| `Ctrl-b` `d` | Detach. The servers keep running; `wt-dev` re-attaches |
| `Ctrl-c` | Stop that server. The shell stays, so up-arrow + Enter restarts it |

`tmux kill-session -t <session>` stops every server in the session.

#### Notes

- **Worktrees don't copy untracked files.** A new worktree has no `.env.local` and no
  `node_modules`: copy the env file in and run `pnpm install` before starting it.
- **Absolute URLs in env files still name the old port** (`BASE_URL`, auth callback URLs).
  Set them per worktree when a flow redirects, or it lands on another branch's server.
- **Cookies are not isolated by port,** so signing in on one `localhost` port can replace
  the session cookie of another.
- **Memory.** A Next.js dev server can hold a GB or more. Start the branches you are
  checking, not every worktree.
- While a session is running, `wt-dev <branch>` only re-attaches: it does not add that
  worktree. Kill the session and start it again with the branches you want.

### Session handoff between accounts (`claude-handoff`)

When one account hits its 5h limit mid-task, another account can pick up the work.
Every account stores a session under `projects/<cwd-slug>/`: `<session-id>.jsonl` is the
transcript and `<session-id>/` holds its subagents and tool results. The slug is the cwd
with every non-alphanumeric character turned into `-`. The status line shows the
first 8 characters of the id as `id:xxxxxxxx`.

`claude-handoff.sh` is deployed to `~/.local/bin/claude-handoff` by `install.sh`. It
needs bash 3.2+ and `jq`.

```bash
claude-handoff list                  # this project's sessions in every account, newest first
claude-handoff list --all            # every project (a session that ran in a worktree)
claude-handoff brief fff7b432        # Markdown handoff: last 12 messages, last todo list, git state now
claude-handoff brief fff7 -n 30      # any unique prefix works; -n sets how many messages
claude-handoff copy fff7 --to work   # copy the transcript so `claude-work --resume <id>` opens it
```

Two ways to carry a session over:

- **Brief (cheap, the default):** in the new account, run `/handoff` (or "pick up the dev
  session"). It reads the brief and checks it against git, PRs and CI before acting.
- **Copy (full context):** `claude-handoff copy <id> --to <account>`, then
  `claude-<account> --resume <full id>` from the session's directory. Resuming reloads the
  whole transcript (often 5 to 30MB), which uses a lot of the new account's limit, so use
  it only when the brief is not enough.

`copy` never moves or deletes the original. It refuses to overwrite an existing copy
without `--force`, and even with `--force` it refuses to replace a newer copy unless
`--from` names the source on purpose. It warns when the source was written in the last
2 minutes (it may still be running), and keeps the original timestamps. Once copied, the same id lives in
two accounts: commands use the newest copy, or the one `--from <account>` names. The
account's `memory/` folder is not copied, so each account keeps its own memory.

### tmux config (`.tmux.conf`)

`.tmux.conf` holds the tmux settings used with this setup. tmux reads `~/.tmux.conf`, so
copy it there (or merge it into an existing one) and reload a running tmux. `install.sh`
does not deploy it.

```bash
cp .tmux.conf ~/.tmux.conf
tmux source-file ~/.tmux.conf
```

- **`set -g mouse on`:** tmux runs on the terminal's alternate screen, which has no
  scrollback of its own. With the mouse off, Windows Terminal turns the wheel into Up/Down
  keys there, and tmux passes them to the program in the pane; agy and Codex read those as
  prompt history, so the wheel flips through old prompts. With it on, tmux takes the wheel.
  In a pane whose program does not ask for mouse events (agy, Codex, a shell), wheel up
  opens tmux's scroll view: scroll back to the bottom or press `q` to leave. A program that
  does ask (Claude Code) gets the wheel and scrolls itself. Dragging now selects in tmux:
  hold `Shift` to select with the terminal. Right-click opens tmux's menu.
- **`set -g history-limit 50000`:** lines kept per pane for that scroll view (tmux's default
  is 2000). It applies to panes created after the reload.
- **`alt+n`:** opens the next-steps menu in a popup and pastes the pick into the pane, see
  [herdr and tmux popups](#herdr-and-tmux-popups-optional). It needs a `next-steps` with the
  `popup` command; an older one exits with its usage message and the popup closes.

### fzf + zoxide

Fuzzy history, file and folder search ([fzf](https://github.com/junegunn/fzf)) and a `cd`
that learns where you go ([zoxide](https://github.com/ajeetdsouza/zoxide), replacing the
oh-my-zsh `z` plugin), with `Ctrl-T` listing files through ripgrep so gitignored files stay
out. The setup is a few lines in `~/.zshrc`, which this repo does not track or deploy.

See **[docs/fzf-zoxide.md](docs/fzf-zoxide.md)** for the keys, `**` completion, query
syntax, a test checklist and the WSL and Mac `~/.zshrc` lines. Mac setup steps: #116.

### next-steps for Codex and agy

A port of Claude Code's `next-steps` plugin (`next-steps@claude-community`) to Codex and
the Antigravity CLI (`agy`). After each turn the session's own model suggests up to three
likely next prompts; press `ctrl+g` on an empty prompt to pick one:

```
  next steps

  1  Handle codes in the API
     Update the checkout API route to accept and apply the discount code from the form...
  2  Add tests for discount codes
     Add tests for DiscountField validation and for submitting a discount code through...

  0 / esc  dismiss    e  open the editor
```

`1`-`3` puts that prompt in the prompt box as a draft to edit and send yourself; nothing is
ever submitted for you. `0` or `esc` closes the menu, `e` opens your real editor.

**Why `ctrl+g`.** The Claude plugin draws buttons above the prompt and fills the box through
Claude Code's function-hooks API. Neither Codex (0.162) nor agy (1.4) has anything like
it: their hooks are shell commands that can only inject context or block a turn, and cannot
draw UI or touch the prompt box. What both do have is `ctrl+g`, which opens the prompt in
`$VISUAL` / `$EDITOR` and puts the file's text back in the box when the editor exits. The
launchers point that at `next-steps-editor`: an empty prompt shows the menu, anything else
opens `NEXT_STEPS_EDITOR` (your previous `VISUAL` / `EDITOR`, else `nano`).

| | Codex | agy |
|---|---|---|
| Hooks | `UserPromptSubmit` keeps the prompt and hides old suggestions; `Stop` generates. Both `async` in `codex/hooks.json` | `Stop` in the `agy/next-steps` plugin. agy waits on hooks, so it answers `{}` at once and generates in a detached process |
| Side run | `codex exec --ephemeral` with no user config, hooks or shell tool, read-only sandbox | `agy -p --sandbox` in a folder whose own `PreToolUse` hook denies every tool but `finish`; its throwaway conversation is deleted afterwards |
| Model | the session's: `model` from the `Stop` hook, reasoning effort from the rollout file's latest `turn_context`. If that model fails, one retry on Codex's default | the session's: `modelName` from the `Stop` hook, an id that carries the effort (`gemini-4-argon-medium`) |
| Shown | only on `ctrl+g` (the status line takes built-in items only, [openai/codex#17827](https://github.com/openai/codex/issues/17827)) | also in the status line, under agy's own (`stack_with_default`) |
| Typical wait | about 10 s per answered turn on `gpt-6.1-sol` medium | about 17 s on `gemini-4-argon-medium` |

The side run gets the turn as quoted data (your prompt, head kept, and the reply, tail
kept) with the same instruction text as the plugin, and a JSON schema for the answer.
Suggestions are cleaned like the plugin's (escape sequences, control and invisible
characters stripped, tag characters refused) before they reach the screen or the prompt.

**Skills and commands.** The side run is also told which skills and commands the session
can run, in an `<available-skills>` block, so a suggestion can be one of them
(`$security-and-hardening Parameterize the raw SQL fallback in...`). The plugin gets that
list from Claude Code itself (`$.command.list()`); neither CLI exposes one, so it is read
off disk from the folders each documents.

The two CLIs do not run a skill the same way, so each entry is listed already prefixed with
the character it is typed with, and the side run is told to copy it:

| | How a skill is typed | Where it looks |
|---|---|---|
| Codex | **`$name`**, a mention ("run `/skills` or type `$` to mention a skill"). The slash namespace is its built-in commands only | `$CODEX_HOME/skills` including the bundled `skills/.system`, `$HOME/.agents/skills`, `.agents/skills` in every folder from the cwd up to the repository root, and each installed plugin's `skills/` |
| agy | **`/name`**: it turns every skill *and* workflow into a slash command, and namespaces a plugin's as **`/<plugin>:<skill>`** | `~/.gemini/config` (`skills/`, `workflows/`, `global_workflows/`, `plugins/*/skills`), the two CLI-only roots `~/.gemini/antigravity-cli/skills` and `~/.gemini/skills`, agy's installed `plugins/*/skills`, and the customization folders (`.agents`, `.agent`, `_agents`, `_agent`) in **every** workspace root the session holds, each walked up to its repository root |

`.codex/skills` is deliberately **not** a Codex root: that path belongs to Codex's importer
for other agents' layouts, not to its own discovery.

Codex's bundled skills (`$review-agent`, `$skill-installer`, ...) are included even though
the plugin skips `source === 'builtin'`. They are typed exactly like any other mention, so
leaving them out would not keep them off the screen, it would only drop a real suggestion
as if it were invented. Codex is not known to qualify a plugin's skill with its plugin
name, so those are offered plain: the SKILL.md files carry plain names and nothing in the
CLI documents or shows a `$plugin:skill` form.

**Which plugins count.** Neither cache can be read off disk: both keep removed plugins and
superseded versions in place, so a directory scan advertises skills the session cannot run.
Each CLI is asked instead, once per side run:

- `codex plugin list --json` gives the installed version and enabled flag per plugin, which
  is what resolves `plugins/cache/<marketplace>/<plugin>/<version>/skills`. If the call
  fails, Codex plugin skills are skipped rather than guessed at.
- `agy plugin list --json` gives the enabled flag, used to **filter** the global plugin
  roots. It is not used to enumerate: agy does not list a workspace plugin
  (`.agents/plugins/<name>`) even when it loads one, verified against agy 1.4.12, so
  absence there means "not loaded" for a global root and nothing at all for a workspace
  one. If the call fails, the plugin folders are scanned unfiltered, which cannot tell a
  disabled plugin from a live one.

Both failures are written to `~/.cache/next-steps/log`.

An agy session can hold several workspace roots (`--add-dir`, a multi-folder workspace).
The `Stop` hook carries all of them into the side run, so a skill or workflow from a
secondary root is suggested like any other; roots that overlap, or walk up into the same
repository, are scanned once. The state file is still keyed to the first root, since that
is the directory the `ctrl+g` editor and the popup look it up by.

Roots are collected in agy's own precedence order, workspace before global, because a
workspace skill that overrides a same-named global one is the implementation agy runs, so
it has to be the one described to the side run. Repeated names keep the first entry, so
that order is what decides it.

On top of what it finds, a short hand-written list names each CLI's own commands, always
slash-typed, so those are suggested too: `/review`, `/compact`, `/init`, `/diff` and
`/status` on Codex, and `/review-agent`, `/compact`, `/diff`, `/context` and `/plan` on agy
(it has no `/init`, and calls Codex's `/status` `/context` and its `/review`
`/review-agent`). They lead the block, so a large skills folder cannot push them out of it.
The plugin skips its own builtins because Claude Code lists them separately and its fork
sees them in the transcript; these side runs start cold and see nothing, so they have to be
named.

A suggestion that starts with one of that CLI's command characters is dropped unless the
whole token was listed, prefix included: on Codex `$review` is a skill and `/review` a
built-in, and neither stands in for the other. Prose suggestions are never checked, and on
agy a leading `$` is prose. Set `NEXT_STEPS_SKILLS=0` to send no list and do no filtering.

The two lists are in `next-steps.mjs` (`BUILTIN_COMMANDS`), verified against Codex 0.166
and agy 1.4.12. If a later release renames one, the cost is a suggestion dropped, never a
broken run.

#### Setup

1. `./install.sh` deploys `next-steps` and `next-steps-editor` to `~/.local/bin`, the Codex
   hooks, the agy plugin to `~/.gemini/config/plugins/next-steps`, and agy's `statusLine`
   when none is set (an existing one is left alone and the suggestions only show on
   `ctrl+g`). Needs `node` on `PATH` (tested with Node 24).
2. Trust the two new Codex hooks once in `codex` `/hooks`, then `./install.sh --pull` and
   commit `codex/hooks-trust.txt` (see [Tab status hooks](#tab-status-hooks)).
3. Use the launchers: the `codex` function in `.zshrc-codex` sets `VISUAL`, and `.zshrc-agy`
   adds an `agy` one that sets `EDITOR`. Both also set `NEXT_STEPS_TOOL`, which tells the
   editor which CLI opened it; without it, `next-steps-editor` is a plain editor.

Knobs (environment, read by the hooks and the editor):

| Variable | Default |
|----------|---------|
| `NEXT_STEPS_CODEX_MODEL` | the session's model; set it (e.g. `gpt-6-luna`) for a cheaper, faster side run |
| `NEXT_STEPS_CODEX_EFFORT` | the session's reasoning effort |
| `NEXT_STEPS_AGY_MODEL` | the session's model; e.g. `gemini-3.8-flash-low` for a cheaper, faster side run |
| `NEXT_STEPS_MIN_CHARS` | `80`: shorter answers get no suggestions |
| `NEXT_STEPS_SKILLS` | on; `0` stops the side run being told which skills and commands the session has (and stops the check on its slash suggestions) |
| `NEXT_STEPS_EDITOR` | set by the launchers from your `VISUAL` / `EDITOR`; else `nano`, else `vi` |

#### herdr and tmux popups (optional)

Inside [herdr](https://herdr.dev) or tmux, a key binding can open the same menu in a popup
over the CLI's pane. The pick is typed into that pane's prompt box at the cursor and never
sent. `ctrl+g` keeps working alongside; they differ when the box already holds text:
`ctrl+g` then opens your editor instead of the menu, while the popup still shows the menu
and adds the pick at the cursor, keeping that text. Add the binding you want:

```toml
# ~/.config/herdr/config.toml
[[keys.command]]
key = "alt+n"
type = "popup"
command = "next-steps popup herdr"
width = "90%"
height = 15
```

```
# ~/.tmux.conf
bind-key -n M-n display-popup -E -w 90% -h 15 'next-steps popup tmux'
```

Then press `alt+n`, no prefix. Codex and agy don't use it (agy's alt keys are `alt+enter`,
`alt+m` and `alt+j`). The binding takes it in every pane, shells included, where zsh would
otherwise use it for history search.

- **Ready notice:** when suggestions are saved, the hook says `next steps ready: alt+n`
  where the CLI runs. In herdr it is a notification, which herdr only draws with
  `delivery = "herdr"` under `[ui.toast]` in its config; with the default `off` it accepts
  the notification and shows nothing. That setting also turns on herdr's own pop-ups for
  agents in background workspaces. In tmux it replaces the status line for 4 s (a key press
  closes it sooner). When herdr runs inside tmux, only herdr shows it.
- **Which CLI:** the CLI does not start the popup, so the popup takes the one whose
  suggestions for the pane's folder changed last. Codex and agy running in the same folder
  at once can show each other's.
- **How the text gets in:** herdr's `pane send-text` types it as keystrokes; tmux pastes it
  with `paste-buffer -p`, a bracketed paste when the CLI asks for one. Suggestions hold no
  newline or control character, so neither can press Enter.
- **No extra cost:** the popups and `ctrl+g` read the same saved suggestions, generated once
  per answered turn. Picking from any of them clears the suggestions for all.
- Tested with herdr 0.9.3 and tmux 3.4 (popups need tmux 3.2 or later).

#### Notes

- **State is per CLI and directory,** in `~/.cache/next-steps/`. Two sessions of the same
  CLI in one directory share it, so the latest turn wins. Errors go to
  `~/.cache/next-steps/log`.
- **Stale suggestions are dropped.** Codex clears them on the next prompt; for agy the
  editor checks the transcript for a newer prompt. A side run that finishes after you
  have moved on is discarded.
- **The agy side run cannot use tools.** `agy -p` gets your own agy permissions and MCP
  servers (pre-approved commands, MCP tools, URL reads), there is no flag to turn tools off,
  and the prompt quotes untrusted text from the last reply. So the side run starts in
  `~/.cache/next-steps/agy-helper`, whose `.agents/hooks.json` (rewritten on every run)
  holds a `PreToolUse` hook, `next-steps agy-guard`. It allows only `finish`, the tool
  `--json-schema` makes the model answer with, and denies everything else, unreadable input
  included; if node itself fails, a shell fallback still denies. `--sandbox` confines any
  shell command on top of that.
- **A session model the side run can't reach** (Codex: one defined only by a custom provider
  or profile in `config.toml`, which the side run skips) gets one retry on Codex's default
  model, unless `NEXT_STEPS_CODEX_MODEL` is set. Timeouts are not retried.
- **agy has no ephemeral print mode**, so each `agy -p` is a conversation that would show in
  `/resume`. The generator deletes that conversation's files (only the ID its own run
  returned); a row stays in agy's summary cache but is never listed.
- **agy's status line reruns on agent-state changes and typing,** not on a timer. The turn
  ends a few seconds before the suggestions are ready, so it first shows
  `next steps: ctrl+g` and switches to the labels on your next keystroke. `ctrl+g` always
  reads the latest.
- The side runs use your Codex and Google plans. Raise `NEXT_STEPS_MIN_CHARS` to make them
  rarer.

### Shared MCP servers (`mcp-servers.json`)

MCP servers are configured in each profile's `.claude.json`, not `settings.json`,
so they are not covered by the settings files above. `mcp-servers.json` holds the
block every account should have, and `install.sh` merges it in:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"],
      "env": {}
    }
  }
}
```

Add a server by editing this file and deploying. The merge is per server name:

- Tracked servers are written into `.mcpServers`, replacing a live entry of the
  same name.
- Servers a profile added for itself (work's `atlassian` and `coolify`, dev's
  `budget`) are left alone. This file is the shared floor, not the whole set.
- Every other key in `.claude.json` is untouched. That file also holds the
  profile's project history, prompt counts and onboarding state, which is why
  the deploy merges one key rather than copying the file.

Two things to know:

- **Repo -> live only.** `--pull` skips it, because one tracked block is shared
  by all six profiles and there is no single live file to pull it back from.
  `--check` reports a tracked server that is missing or differs.
- **Close the profile's sessions first.** A running `claude` rewrites
  `.claude.json` from memory and can revert a deploy, the way it does with
  `.credentials.json`. Re-run the deploy once the sessions are closed.

No `--executablePath`: with none set, chrome-devtools-mcp hands puppeteer
`channel: 'chrome'` and lets it resolve the system Chrome, which keeps one
tracked block working on both Linux and macOS. Pinning the Linux path here
would need a matching path per platform in the deploy and in `--check`.

The default profile's file is `$HOME/.claude.json`, not
`$HOME/.claude/.claude.json`: it predates config directories. `mcp_target`
picks the right one, and the deploy and the drift check both go through it so
they cannot end up looking at different files.

Project-scoped servers stay out of this file: `.claude.json` keys those under
`projects["<abs path>"].mcpServers`, so they carry a home directory and are
specific to one machine. dev's `cloudflare` server is one of those.

### Install and drift check

The copy commands throughout this README are the manual equivalent of `install.sh`.
They are easy to run partially — which is exactly how the default `~/.claude` profile
ended up untracked, with an empty `CLAUDE.md` and one of the eleven skills.

```bash
./install.sh            # deploy repo -> ~/.claude, ~/.claude-{dev,personal,work,yosh,br}, ~/.local/bin
./install.sh --check    # report where the live profiles differ; exit 1 on drift
./install.sh --pull     # copy live settings back into the repo (machine-local keys stripped)

INSTALL_SKIP_PLUGINS=1 ./install.sh   # deploy without the plugin bootstrap (offline, or in a hurry)
```

**A deploy sets a brand-new profile up completely**, which is the point of adding one
being a single command: settings, status line, skills, a `CLAUDE.md` symlinked to the one
real file, and, when the profile has no plugins at all, the marketplaces plus the whole
`enabledPlugins` set. Adding an account is then `PROFILES` and `CLAUDE_MD_LINKED` in
`install.sh`, a tracked `settings.json`, a generated `statusline.sh`, and a deploy.

Two things about the plugin step. It is the only part that touches the network, and it is
slow: roughly a minute per profile, and on a machine where no profile has plugins yet it
runs for all of them, so use `INSTALL_SKIP_PLUGINS=1` when that is not what you want. And
it only ever bootstraps: a profile that already has any user-scope plugin is left alone,
because versions belong to the profile and are
[`claude-update-plugins`](#plugin-updates-update-pluginssh)' job, not a deploy's. It
registers `anthropics/claude-plugins-official` explicitly, since that marketplace is a
built-in and is deliberately absent from the tracked `extraKnownMarketplaces`; `claude
plugin marketplace add` writes it into the live `settings.json`, so the deploy removes it
again afterwards, or every later `--check` would report drift on a profile it had just set
up correctly.

**Direction matters.** Deploying a stale repo silently reverts real live state — a plugin
enabled since the last commit, an effort level raised in `/config`, a pinned model. Always
`--check` first: if a difference is something you changed live, `--pull` it into the repo
rather than deploying over it. Deploys back up the previous `settings.json` as
`settings.json.bak-<timestamp>` either way.

Only `settings.json` flows in both directions. `CLAUDE.md`, the skills, the status lines
and the shared tab scripts are generated from the repo, so `--pull` leaves them alone.

`--check` compares settings, status line, `CLAUDE.md` and skills for every profile, and
the shared scripts in `~/.local/bin` (both tab-status scripts, `prisma-prod-guard`,
`wt-dev`, `claude-update-plugins`, `claude-handoff` and the two `next-steps` names) plus `~/.claude/hooks/herdr-agent-state.sh`, and
the agy plugin and status line. It also lists every plugin a profile's live
`settings.json` enables that has no user-scope install: enabling a plugin there does not
install it, so after a deploy that adds one, run
`CLAUDE_CONFIG_DIR=~/.claude-<profile> claude plugin install <plugin>` for each one it
lists. A deploy installs these for a profile that has none at all, but not for one that is
partly set up, so this is how a newly enabled plugin surfaces. That part is skipped when
the `claude` CLI is not on `PATH`. It also compares
`codex/config.toml` with `~/.codex/config.toml`, see [Codex config](#codex-config-codex). The herdr hook is herdr's own file and a herdr update
rewrites it live: when `--check` flags it, copy the live file back into
`claude/hooks/` instead of deploying over it. Settings are
compared with sorted keys and without the machine-local keys (`autoMode`,
`skipDangerousModePermissionPrompt` and `skipWorkflowUsageWarning`, see [Account settings](#account-settings)), so
formatting noise and those keys never read as drift. Run it before editing a live file by
hand, and after.

`install.sh` covers macOS and Linux. The Windows profile is copied by hand — see below.
CI checks both: besides the Ubuntu job, a `macos-latest` job deploys into a scratch
`HOME` with the stock `/bin/bash` 3.2 and BSD `awk`, then requires a clean `--check`
and nothing on stderr.

### Plugin updates (`update-plugins.sh`)

Each profile keeps its own plugin installs, and `install.sh` never touches their
versions: the tracked `settings.json` only says which plugins are enabled. A profile's
local copy of a marketplace can lag behind the real one, and different profiles end up on
different versions. `update-plugins.sh` refreshes every marketplace, then
updates every user-scope plugin, in each profile. `install.sh` deploys it to
`~/.local/bin/claude-update-plugins`:

```bash
claude-update-plugins                # claude-dev, claude-personal, claude-work, claude-yosh, claude-br
claude-update-plugins claude-work    # only these profiles
```

It changes nothing in this repo, so there is nothing to commit afterwards. Restart running
Claude sessions to load the new versions. Project-scope installs are skipped: update those
with `/plugin` inside the project. It keeps going past a failure and lists every failed
profile or plugin at the end, exiting 1. Run it on each machine.

### Windows

Most of this setup is macOS-specific, and the split is not obvious from the settings file:

| Key | Windows |
|-----|---------|
| `attribution`, `model`, `theme`, `tui`, `effortLevel`, `terminalProgressBarEnabled` | work — plain config values |
| `statusLine` | needs Git Bash, and the script uses `ps` and `stat`; the dev server links show nothing there (no `lsof` or `ss`) |
| `hooks` | **do not copy** |

The `hooks` block is the trap. On Windows, Claude Code runs hooks through PowerShell
unless Git Bash is installed, and every command in this repo's hooks begins with `bash`.
Without Git Bash each one fails on every prompt, tool call and session start. The tab
scripts would exit cleanly on their own, but only after `bash` resolves. WSL is a
different case: Claude Code there is a Linux install, so use `install.sh` and the
[Windows Terminal tab status](#windows-terminal-tab-status-wsl) script.

`windows/settings.json` is that portable subset: the plain config values in the table
above plus `alwaysThinkingEnabled`, no hooks and no status line. Copy it to
`%USERPROFILE%\.claude\settings.json`.

It has no dev server links. The macOS and Linux ones come from the status line, which
does not run here, and the footer badges (`footerLinksRegexes`) it used to carry are gone
from every profile, this one included: they matched any localhost URL printed in the
conversation, so they linked to servers that were not running. Under WSL, `install.sh`
gives the full status line, links included.

`terminalProgressBarEnabled` is the closest cross-platform stand-in for the iTerm2 tab
indicator: Claude Code emits `OSC 9;4` in-process, which Windows Terminal renders as
taskbar progress. It sidesteps the detached-terminal problem entirely, so it works where
the tab script cannot.

### Codex config (`codex/`)

#### Separate Codex accounts

Like the `claude-*` launchers, `codex-yosh` sets an account-specific config home
and calls the existing launcher: `CODEX_HOME="$HOME/.codex-yosh" codex "$@"`.
Bare `codex` continues to use `~/.codex`. The shell function is also in
`.zshrc-codex`; copy it into `~/.zshrc` when restoring this setup.

Each home keeps its own `config.toml`, authentication, sessions, history, memory
and plugin installation state. Yosh starts with the tracked `codex/config.toml`
and `codex/hooks.json`, plus `cli_auth_credentials_store = "file"` at the top
of its config so its login stays in its own `auth.json`. Hook trust entries use
the Yosh home's absolute `hooks.json` path, which `install.sh` re-keys per home:
`./install.sh` walks its `CODEX_PROFILES` list (`~/.codex`, then `~/.codex-yosh`),
so one run deploys hooks and trust to both and `--check` reports both. Setting
`CODEX_HOME` narrows a run to that one home; `--pull` reads only the first home,
since the tracked copies are shared. `cli_auth_credentials_store` is treated as
account-local, so `--check` does not read it as config drift.
Its `skills` directory links to `~/.codex/skills`, so skill updates are shared.
Each account's installed plugins are tracked in their own file, see
[Installed plugins](#installed-plugins-codexplugins-hometxt).
The hook commands use the same scripts in `~/.local/bin` as the default account.
MCP definitions are copied, but OAuth credentials are not; environment-token MCP
servers still use the terminal's environment. This is account separation on one
computer, not an operating-system security boundary.

Codex does not create a missing `CODEX_HOME` (0.167.0 warns and carries on with
no home), so set the home up before the first login:

```bash
mkdir -p ~/.codex-yosh
{ printf '%s\n' 'cli_auth_credentials_store = "file"'; cat codex/config.toml; } > ~/.codex-yosh/config.toml
chmod 600 ~/.codex-yosh/config.toml
ln -s ~/.codex/skills ~/.codex-yosh/skills
./install.sh            # hooks.json and hook trust into every home in the list
```

After reloading the shell, run `codex-yosh login` and select the second account
in the browser. Then launch `codex` or `codex-yosh` in separate tabs. Plugins and
MCP services that require account authentication must be connected separately.
Never copy `auth.json`, `.credentials.json`, session databases or history between
the homes when creating an account.

#### Installed plugins (`codex/plugins-<home>.txt`)

Which plugins a Codex account has is **not** local state. `codex plugin list`
resolves it per account against the remote marketplace, so the same cache
directory under `plugins/cache/` reads as `installed` for one login and
`not installed` for another. There is therefore one tracked list per home,
named after it: `codex/plugins-codex.txt` for `~/.codex` and
`codex/plugins-codex-yosh.txt` for `~/.codex-yosh`. One
`<plugin>@<marketplace>` per line, sorted under `LC_ALL=C` so the order is the
same whichever machine ran `--pull`, comments allowed.

`install.sh` wires them in the same three directions as everything else:

- **deploy** installs what the tracked list has and the account lacks, with `codex plugin add`, and **never removes anything**: an extra plugin is that account's own choice, and uninstalling is `codex plugin remove`. Each add is a network call under that account's login, so a failure is reported (`plugins  installed 2, failed: foo@bar`) and never fatal.
- **`--check`** reports tracked-but-not-installed as drift, and lists installed-but-not-tracked as info only, with the hint to `--pull`.
- **`--pull`** writes each home's current set to its own file. Unlike `hooks.json` and the trust list, which are shared and come from the first home only, every home pulls its own plugin list.

The listing needs the network and that account's login, and `install.sh` refuses
to guess when it cannot get one: a home where `codex login status` reports no
login prints `no login in this home` (asking Codex, not looking for `auth.json`,
since a home can keep its credentials in the keyring instead), and a listing that
errors or comes back with nothing at all, neither installed nor available,
prints `WARNING marketplace listing unavailable`. Neither counts as drift - treating an
unreachable catalog as "nothing installed" would drift every tracked plugin on a
laptop in a tunnel. `INSTALL_SKIP_PLUGINS=1` skips this work in all three modes,
as it does for the Claude profiles, and a machine without the `codex` CLI is
skipped too.

Two things these lists deliberately do not cover:

- **`superpowers@openai-curated`**, from the local marketplace, never appears in the installed set the CLI reports, so it is tracked the other way: `[plugins."superpowers@openai-curated"] enabled = true` in `codex/config.toml`.
- **Entitlements.** An account can be refused a plugin another one has: `product-design` installs in `~/.codex` but 404s for the Yosh login, which is why the two tracked lists differ by exactly that line. A deploy will keep reporting it as a failed add for that account, which is the honest answer - remove the line from that home's list if you want the noise gone.

Authorization is separate from installation: connector-backed plugins (`github`,
`figma`, `atlassian-rovo`) and the `app-*` ones install fine and then ask for
access per account on first use.

#### Shared defaults

`codex/config.toml` is the Codex CLI counterpart to the Claude status line: model defaults, approval settings, the TUI status line segments, the hooks feature flag, five MCP servers (Atlassian Rovo, the OpenAI developer docs, shadcn, chrome-devtools and the budget tracker) and the enabled plugin.

Auto-review is enabled with these top-level settings:

```toml
approval_policy = "on-request"
approvals_reviewer = "auto_review"
sandbox_mode = "workspace-write"
```

Codex works inside the sandbox and sends eligible approval requests to a reviewer agent. Some actions still require direct consent or may be denied by the reviewer. Use a client that supports Auto-review; managed organization policy takes precedence. Restart Codex after restoring the config to load these settings. See the [official Auto-review documentation](https://learn.chatgpt.com/docs/sandboxing/auto-review).

```
[tui]
status_line = [
  "model-with-reasoning", "fast-mode", "codex-version",
  "current-dir", "git-branch", "branch-changes", "pull-request-number",
  "context-used", "context-remaining",
  "five-hour-limit", "weekly-limit", "estimated-thread-cost",
]
```

Segments render left to right and each one hides itself when its data is absent, so the line stays short outside a git repo or early in a session. It covers the same ground as the Claude status line - model and reasoning effort, git branch and dirty state, open PR, context usage, 5h/weekly limits, thread cost - but it is declarative config rather than a shell script, so there is nothing to keep in sync across accounts.

> **Sanitized.** The `[projects."<path>"]` trust entries are stripped before committing - they are machine-specific and leak local client paths. Codex rewrites them on its own the first time you trust a directory, so restoring this file loses nothing permanent. The same goes for `[hooks.state."<path>"]`: hook trust is tracked path-free in `codex/hooks-trust.txt` instead, and `./install.sh` writes it back. CI fails if a home path appears in any `codex/` file.

Restore with:
```bash
cp codex/config.toml ~/.codex/config.toml
```

That overwrites the file, so any directory you had already trusted has to be re-approved on next use (re-run `./install.sh` to restore hook trust). To keep both, merge instead - the repo config first, then the live `[projects.*]` and `[hooks.state.*]` tables appended back:

```bash
cp ~/.codex/config.toml ~/.codex/config.toml.bak
{ cat codex/config.toml
  echo
  awk '/^\[/ { keep = /^\[(projects|hooks\.state)[].]/ } keep' ~/.codex/config.toml.bak
} > ~/.codex/config.toml
```

The `awk` keeps a line only while the most recent table header was a `[projects...]` or `[hooks.state...]` one, so the trust entries come back and nothing else does. Order matters: the repo config has to come first, since every line after a table header belongs to that table.

`./install.sh --check` compares the two files setting by setting and reports
`codex config.toml` when they differ: switching models in Codex rewrites `model` live,
which is how this copy went stale before. It ignores key order, comments and array layout,
the machine-specific `[projects.*]` and `[hooks.state.*]` tables, and the keys Codex writes
for itself (`[tui.model_availability_nux]`, `screen_reader_detection_done`; the list is
`CODEX_MANAGED` in `install.sh`). Neither a deploy nor `--pull` copies this file, so bring a
live change into the repo, or a repo change into live, by hand.

Check the result before trusting it:
```bash
python3 -c 'import tomllib, os; d = tomllib.load(open(os.path.expanduser("~/.codex/config.toml"), "rb")); print(len(d.get("projects", {})), "projects,", len(d.get("hooks", {}).get("state", {})), "hook trust entries,", list(d))'
```

#### Three prerequisites the config cannot satisfy itself

Restoring `config.toml` only *declares* these three. None is installed or set by copying the
file, and `./install.sh --check` reports both sides as `ok` while any is missing, so check
them by hand on a new machine.

**The plugin is enabled, not installed.** `[plugins."superpowers@openai-curated"] enabled = true`
switches the plugin on; it does not fetch it. Install it separately:

```bash
codex plugin add superpowers@openai-curated
```

Confirm the files landed (an enabled plugin with no cache entry is the failure mode):

```bash
ls ~/.codex/plugins/cache/openai-curated/superpowers
```

This is the same split as Claude's plugins, which `--check` *does* catch per profile
("plugins enabled but not installed"). There is no equivalent check for Codex.

**`BUDGET_MCP_TOKEN` must be set before Codex starts.** `[mcp_servers.budget]` holds only the
variable *name* (`bearer_token_env_var`), never the token, so the value has to come from the
environment. If it is unset when Codex launches, Codex sends no bearer token and the budget
server fails to initialise or exposes no tools, with nothing in the config to explain why.
`.zshrc` exports it; a shell that skips `.zshrc` (a bare `sh -c`, a cron job, some editor
terminals) will not have it:

```bash
test -n "$BUDGET_MCP_TOKEN" && echo "set" || echo "MISSING: budget MCP will start without auth"
```

**The `shadcn` CLI must be on PATH.** `[mcp_servers.shadcn]` runs `command = "shadcn"`
directly (unlike chrome-devtools, which fetches itself through `npx`), so the server fails to
start without a global install. Under nvm the install is per Node version: switching
versions, or launching Codex from a shell that has not loaded nvm, loses it.

```bash
npm i -g shadcn
command -v shadcn && shadcn --version || echo "MISSING: shadcn MCP will not start"
```

#### Always use Auto-review from the terminal

The config sets the default, but an existing chat can retain its manual approval mode when resumed. `.zshrc-codex` adds a `codex` function that explicitly passes `--approve-for-me` on each launch, including `codex resume` and `codex fork`. It keeps the workspace sandbox enabled.

Add the contents of `.zshrc-codex` to `~/.zshrc` once, before the Powerlevel10k theme if present, then open a new terminal tab. `install.sh` deploys Claude profiles, shared scripts and the Codex hooks; the Codex config and shell block are restored separately using these instructions.

Use the usual commands:

```zsh
codex
codex resume --last
codex fork --last
```

Use a Codex CLI version whose `codex --help` lists both `--approve-for-me` and `--no-daemon` (verified with 0.160.0); an older one rejects the unknown flag and `codex` will not start. The function uses `command codex` internally to avoid recursion and preserves the arguments you pass, including quoted prompts and paths.

This launcher applies to terminal sessions that load `~/.zshrc`. The desktop app and IDE extension have their own active permission selection; select **Approve for me** there when needed. See the [official permissions instructions](https://learn.chatgpt.com/docs/permission-modes).

To remove the terminal override, delete the `codex` function from `~/.zshrc` and open a new tab. The settings in `~/.codex/config.toml` still apply as defaults.

The block also adds a `_reset_tui_modes` precmd hook. Quitting Codex with ctrl+c can leave the kitty keyboard protocol and mouse tracking switched on, so the prompt fills with text like `9;5u` and `35;142;16M` when you type or move the mouse. The hook turns both off before every prompt and does nothing when they are already off. Without the hook, run `reset` to fix an affected terminal. `.zshrc-agy` carries the same hook for agy; `add-zsh-hook` skips the duplicate when both blocks are in `~/.zshrc`.

#### Tab status hooks

`codex/hooks.json` wires the same `claude-iterm-tab-status.sh` and `claude-wt-tab-status.sh` scripts into Codex, so a Codex tab gets the same working / needs input / finished colours as a Claude tab. Both scripts are called for every event and each exits on the wrong terminal, so one file serves the Mac and WSL.

| Codex event | State | Note |
|-------------|-------|------|
| `SessionStart` (`startup`, `resume`, `clear`) | reset | `compact` is left out, so a compaction mid-turn does not clear the tab |
| `UserPromptSubmit`, `PostToolUse` | busy | `async` |
| `PermissionRequest` | waiting | Codex has no `Notification` event; this is the closest |
| `Stop` | done | `async` |
| `Interrupt`, `SessionEnd` | reset | Codex caps these at 3 s |

The same file carries the [next-steps](#next-steps-for-codex-and-agy) hooks, as the second
group of `UserPromptSubmit` and `Stop`.

**Needs `--no-daemon`.** Since Codex 0.157 the TUI is a thin client of a shared `codex app-server` daemon, and hooks run inside that daemon: its parent is init, it has no tty, and its environment belongs to whichever tab started it first. The scripts find their tab by walking up the process tree to a process that owns a tty, so under the daemon they silently exit. Launch Codex with `--no-daemon` (put it in the `codex` launcher from `.zshrc-codex`, including the `resume` / `fork` branch) and hooks run under the tab's own `codex` process. OpenAI treats the daemon behaviour as by design ([openai/codex#37537](https://github.com/openai/codex/issues/37537), [#48500](https://github.com/openai/codex/issues/48500)). `features.daemon_auto_start = false` is not a substitute: it stops Codex starting a daemon but still attaches to one that is running ([#48778](https://github.com/openai/codex/issues/48778)).

- **Trade-offs.** A `--no-daemon` session ends with its tab, `codex agents` cannot see it, and remote control is unavailable. `codex exec` already runs in the terminal's process tree and needs nothing. The desktop app and IDE extension do not load `~/.zshrc` and are unaffected.
- **A daemon that is already up keeps running** until `codex app-server daemon stop` or a reboot, and sessions started without the flag still use it.

**Trust is pre-seeded.** Codex skips a hook until it is trusted in `/hooks`, and records that in `config.toml` as `[hooks.state."<abs path>:<event>:<group>:<handler>"]` with a `trusted_hash`. The hash covers the hook definition (event, matcher, command, timeout, async), not the path, so it is the same on every machine. `codex/hooks-trust.txt` keeps the path-free part, and `install.sh` handles the rest:

- **deploy** copies `codex/hooks.json` to each home in `CODEX_PROFILES` (`~/.codex` and `~/.codex-yosh`, or just `$CODEX_HOME` when it is set) and adds or corrects each hook's `trusted_hash` in that home's `config.toml`, backing it up first and keeping other keys such as an `enabled = false` set in `/hooks`. A home that does not exist is skipped, so a machine with only the default account is unaffected.
- **`--check`** reports a hook whose trust is missing or stale.
- **`--pull`** copies `hooks.json` back from the first home in the list and regenerates the trust list from that home's live config, ignoring entries left behind by removed hooks. Later homes are skipped even when the first home is absent or has no `hooks.json`: one tracked copy serves every account, so nothing else may silently become its source. `CODEX_HOME` chooses a different home.

A `--pull` also rewrites each home's plugin list, so commit those with it.

After editing `hooks.json`: deploy, trust the changed hooks once in `/hooks`, then `./install.sh --pull` and commit both files. `--pull` reads the first home in the list, so when the hooks were trusted in another account, pull from that one: `CODEX_HOME="$HOME/.codex-yosh" ./install.sh --pull`. Pulling from the wrong home records its stale hashes, and a later deploy then cannot seed the new trust. If a Codex upgrade changes how hooks are hashed, this fails safe: `/hooks` shows them as modified and asks again.

Verified on Codex 0.160.0 (WSL2, Windows Terminal): after `./install.sh` into a fresh `CODEX_HOME` at a different path, the app-server `hooks/list` call reports all 14 hooks as `trusted`.

### Account settings

`claude/settings.json`, `claude-personal/settings.json`, `claude-work/settings.json`, `claude-dev/settings.json`, `claude-yosh/settings.json`, and `claude-br/settings.json` are copies of the live files from each account directory.

`claude/` is the **default** profile — the one used when `CLAUDE_CONFIG_DIR` is unset, i.e. bare `claude`, VS Code, or the desktop app. It is easy to forget precisely because the `claude-*` shell functions never touch it, but it carries the same hooks and status line as the named accounts and is just as much a part of the setup.

Its status line is a 24-line **router** rather than a copy of the template: it reads `CLAUDE_CONFIG_DIR`, delegates to that account's `statusline.sh`, and otherwise renders the shared script under a neutral `CLAUDE` label via `ACCOUNT_LABEL_OVERRIDE`. That way a default session never mislabels itself as an account it is not, and there is no extra copy of the template to keep in sync.

```bash
cp claude/statusline-command.sh ~/.claude/statusline-command.sh
```

> **Sanitized.** The `autoMode` block is stripped before committing. It holds auto-generated environment context about whichever client repo was last worked in (org name, CI secret names, protected branches, internal hostnames) and does not belong in a public repo. Re-add it locally by simply using Claude Code; it regenerates on its own. `skipDangerousModePermissionPrompt` stays out too: it records that you accepted the bypass-permissions dialog, which also lets bypass mode start without asking (background sessions, launches that request it), and that consent should be given on each machine rather than carried to another by a deploy. `skipWorkflowUsageWarning` is the same kind of consent: it records that you accepted the multi-agent workflow usage warning, after which auto mode runs workflows without asking first. `--pull` strips all three keys, `--check` ignores them, and a deploy keeps each live file's own values.

Restore with:
```bash
cp claude/settings.json          ~/.claude/settings.json
cp claude-personal/settings.json ~/.claude-personal/settings.json
cp claude-work/settings.json     ~/.claude-work/settings.json
cp claude-dev/settings.json      ~/.claude-dev/settings.json
cp claude-yosh/settings.json     ~/.claude-yosh/settings.json
cp claude-br/settings.json       ~/.claude-br/settings.json
```

### Global config
The root `CLAUDE.md` contains shared preferences. There is **one real file**,
`~/.claude-personal/CLAUDE.md`, and every other profile holds a symlink to it, so an edit
reaches every account at once. `./install.sh` sets this up: the profiles listed in
`CLAUDE_MD_LINKED` get the link, and a real copy found where a link belongs is saved as
`CLAUDE.md.bak-<timestamp>` first, since it may hold a live edit that was never copied
back here.

The manual equivalent:
```bash
cp CLAUDE.md ~/.claude-personal/CLAUDE.md
for a in .claude .claude-work .claude-dev .claude-yosh .claude-br; do
  ln -sfn ~/.claude-personal/CLAUDE.md ~/$a/CLAUDE.md
done
ls -l ~/.claude*/CLAUDE.md   # five should show -> ~/.claude-personal/CLAUDE.md
```

To give one account its own `CLAUDE.md` instead, take it out of `CLAUDE_MD_LINKED`;
otherwise the next deploy replaces the copy with a link again (after backing it up).

`./install.sh --check` reports each of the five in a **CLAUDE.md links** section: `-> ~/.claude-personal/CLAUDE.md` when linked, `own copy, not linked`, `links elsewhere: <target>` or `missing`. It is information only and never counts as drift: a deploy creates these links, so an own copy means the profile has not been deployed since, and the content check above it already flags a copy whose text differs from the repo.

`install.sh` and `--check` work with the symlinks: `cp` writes through a link to the real file. Edit the real file, not a link: `sed -i` (without `--follow-symlinks`) and editors that save by replacing the file turn a link back into a regular copy, and that account silently stops getting updates. Live edits to `CLAUDE.md` still have to be copied back into the repo by hand, since `--pull` only handles `settings.json`.

### Global skills
Copy skills to every account directory:
```bash
cp -r .claude/skills/* ~/.claude/skills/
cp -r .claude/skills/* ~/.claude-personal/skills/
cp -r .claude/skills/* ~/.claude-dev/skills/
cp -r .claude/skills/* ~/.claude-yosh/skills/

# Work and br get everything except nextjs-conventions, which is personal-stack only
for s in .claude/skills/*/; do
  [ "$(basename "$s")" = "nextjs-conventions" ] && continue
  cp -r "${s%/}" ~/.claude-work/skills/
  cp -r "${s%/}" ~/.claude-br/skills/
done
```

### Project-level config
Each project directory (`wp-projects/`, `nextjs-projects/`) has its own `CLAUDE.md` and `.claude/skills/`. When running Claude Code from within a project directory, it automatically loads:
1. `~/.claude-{account}/CLAUDE.md` (global preferences)
2. The project's own `CLAUDE.md` (project-specific standards)
3. Skills from `.claude/skills/` (auto-discovered)

A project gets the template by copying it in, so its copy stops tracking this repo.
`./install.sh --check` ends with a **project templates** section listing every copy of a
template skill (`nextjs`, `wordpress`) it finds under `~/projects` and `~/Sites`
(override with `PROJECT_DIRS="dir1 dir2"`), each as `current`, `current + project override`
(the current template with lines added in the project, such as a note that it uses
`next-auth`, and nothing removed or changed), `behind` (a copy of an older template
commit, with how many template changes since) or `differs` (edited in the project). It is
information only and never counts as drift: a project adapts the template
to its own stack, so read the template's changes before copying it over. For example, a
project on `next-auth` should not take the Better Auth patterns.

## Using Skills

Skills provide scaffold and runtime code patterns that Claude loads on-demand.

### Automatic
Claude reads each skill's `description` field and auto-triggers when your prompt matches. For example, asking "add a contact form" in a Next.js project will automatically load the `nextjs` skill — no action needed.

### Manual
Type `/nextjs` or `/wordpress` in the chat to invoke a skill directly.

### What loads when
| Layer | When loaded |
|-------|-------------|
| Skill descriptions (YAML frontmatter) | Always in context — used for matching |
| Skill body (SKILL.md content) | When triggered (auto or manual) |
| Supporting files (scaffold.md, patterns.md) | On-demand — only when Claude reads them per the SKILL.md instruction |

## Tech Stack

- **WordPress:** Custom themes, custom plugins, WooCommerce, ACF Pro, Contact Form 7
- **Next.js:** App Router, TypeScript, Tailwind CSS, Prisma, Zod, React Hook Form
- **Deployment:** Vercel, cPanel/VPS, Coolify, Docker
