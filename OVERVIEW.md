# ai-dev-playbook — Overview

## Purpose
`ai-dev-playbook` is Pryon's **AI-native development methodology repo** — the canonical
source for the rules, hooks, shell scripts, skills, and onboarding docs that teach coding
agents (Cursor, Claude Code, Codex, Copilot) how to work inside Pryon's other repos. It is
**not** a deployed service and ships no application code. Instead it is *installed once per
developer machine* and then **distributes governance** (rule files, PR templates, beads
workflow conventions, safety-net prompts) into target project repos via sync scripts.

Its role in the platform is organizational/process: it standardizes how engineers and agents
collaborate across the entire Pryon repo fleet (connectors, jtbot-core, etc.) — beads issue
tracking, Planner/Executor operating model, pragmatic TDD, multi-agent review, session
lifecycle discipline, and the "Agentic Covenant" governance model.

Current version: **v1.2.0** (see `VERSION`, `CHANGELOG.md`).

## Tech Stack
- **No language runtime / no build.** There is no `package.json`, `go.mod`, `pyproject.toml`,
  or `Cargo.toml`. The repo is content + Bash.
- **POSIX shell (Bash/zsh)** — all automation lives in `scripts/*.sh`. The README states the
  worktree setup script is "pure shell (no `python3` or `bd` binary required)".
- **Markdown + MDC** — rules authored as Cursor `.mdc` files (YAML frontmatter + Markdown),
  generated down to plain `.md` for Claude Code.
- **beads (`bd`)** — external issue-tracker CLI (validated on bd 0.61.0 Homebrew) backed by a
  local Dolt DB; the playbook configures and enforces its use but does not bundle it.
- **HTML decks** — several presentation artifacts under `docs/*.html`.

## Architecture & Key Components
The "single source of truth" is `cursor/rules/*.mdc`. Everything else is generated from or
distributed by scripts.

**Rules (canonical):** `cursor/rules/`
- `session-lifecycle.mdc` — mandatory session start/close protocol (`bd prime`, `bd ready`); bans TodoWrite/markdown checklists.
- `operating-model.mdc` — Planner/Executor roles, mode switching, scratchpad conventions, epic management.
- `beads-quality.mdc` — bead creation standards (`--acceptance` required, evidence on close).
- `bead-completion.mdc` — JIT verification, self-review against acceptance criteria, `bd remember` knowledge capture.
- `pragmatic-tdd.mdc` — signal-first TDD by bead type.
- `multi-agent-review.mdc` — same-model multi-lens + cross-model review protocol.
- `design-docs.mdc`, `worktree-awareness.mdc`, `parallel-subagent-safety.mdc`, `agent-identity.mdc`.

**Generated rules:** `claude/rules/*.md` — Claude Code-compatible copies (frontmatter
stripped), produced by `scripts/sync-rules.sh --format claude --local`. Do not edit directly.

**Scripts (the executable core):** `scripts/`
- `playbook-init.sh` — one-command target-repo setup: copies rules, inits beads, installs `bd` hooks, creates scratchpad, emits `AGENTS.md`, installs PR template, registers for sync. Flags `--tool cursor|claude|both`, `--stealth`, `--no-hooks`.
- `playbook-doctor.sh` — validates setup; `--agent` mode emits a `SUMMARY:` line + structured exit codes (`0`=ok, `2`=bootstrap_needed, `3`=rules_drift, `1`=error).
- `sync-rules.sh` — multi-format rule distribution to repos listed in `~/.playbook-sync-targets`; `--check` (drift), `--local`, `--dry-run`, `--version`. Backs up locally-modified files to `*.<ts>.bak`.
- `sync-cursor-rules.sh` — deprecated shim that prints migration notice then delegates.
- `install-global-safety-net.sh` — per-machine install; writes marker-delimited blocks into `~/CLAUDE.md` (agent-identity, session-start, agent-protocol) from `global-safety-net/*.md`.
- `install-aliases.sh` — installs `pbi`/`pbd` aliases and `AI_DEV_PLAYBOOK` env var into shell rc.
- `setup-worktree.sh` — writes `.beads/redirect` so git worktrees share the main repo's beads DB.

**Safety-net content:** `global-safety-net/{agent-identity,agent-protocol,session-start}.md`
— source for the blocks injected into `~/CLAUDE.md`.

**Skills:** `skills/` — shared agent skills (`brainstorming/SKILL.md`, `systematic-debugging/SKILL.md`) usable by any bootstrapped repo.

**Hooks:** `.claude/hooks/*.sh` — knowledge-DB / auto-recall / memory-capture / subagent-wrapup hooks distributed into target repos by `playbook-init.sh`.

**Cursor agents:** `.cursor/agents/*.md` — repo-maintenance subagents (rules-auditor, beads-strategist, rule-efficacy-analyst, docs-automation-architect, x-factor-innovator) and `.cursor/worktrees.json` (postCreate hook config).

## Directory Guide
| Dir | Role |
|-----|------|
| `cursor/rules/` | Canonical `.mdc` rule source (edit here). |
| `cursor/settings-ui/` | Optional personal Cursor Settings UI rule. |
| `claude/rules/` | Generated Claude Code `.md` rules (do not edit). |
| `scripts/` | All install/sync/doctor/worktree Bash automation. |
| `global-safety-net/` | Source content for `~/CLAUDE.md` injected blocks. |
| `skills/` | Shared agent skills library. |
| `templates/` | `pull_request_template.md` (with `Assisted-by` AI disclosure). |
| `sandbox/` | Hands-on 45-min training exercise (`WALKTHROUGH.md`, `project/`). |
| `docs/` | Concepts, glossary, FAQ, governance, executive summary, HTML decks. |
| `examples/` | Real "Stringer" scan-to-beads analysis artifacts for Pryon repos. |
| `.claude/` | `settings.json` + distributable hooks. |
| `.cursor/` | Maintenance subagents + worktree config. |
| `.github/` | PR template. |

## Relationships & Dependencies
This repo has **no code-level dependency** on sibling repos and is not imported by them. The
coupling is operational/distributive:

**Downstream (consumes this repo):** every bootstrapped Pryon project repo under
`/Users/williamhuang/Documents/Workspace/` — most directly the `connectors` monorepo (whose
root `CLAUDE.md` enforces beads, session-completion, and PR workflow conventions that mirror
this playbook's rules), plus `jtbot-core` and `igloo-connector`. Target repos receive rules
into `.cursor/rules/` and `.claude/rules/`, an `AGENTS.md` pointer, hooks, and a PR template.
Repos opt in by adding their root path to the untracked `~/.playbook-sync-targets` file.

**Evidence of named sibling repos:** `examples/` contains "Stringer Analysis" reports for
`pryoninc/jtbot-core` (React/GraphQL/AWS Amplify/Lambda, Cognito/EntraID) and
`pryoninc/igloo-connector` (TypeScript/Express). These demonstrate the
Stringer scan → beads pipeline against real Pryon repos. (Inferred: "Stringer" is a Pryon
internal repo-analysis tool, version 1.5.0 referenced; not vendored here.)

**Upstream / external systems this needs:**
- **beads (`bd`)** CLI + Dolt — runtime issue tracking the rules orchestrate.
- **git** (worktrees via `git rev-parse --git-common-dir`).
- **Bitbucket** — canonical remote is `https://bitbucket.org/pryoninc/ai-dev-playbook`
  (the `connectors` repo, by contrast, uses GitHub `gh` per its CLAUDE.md — so this fleet
  spans both hosts).
- **Cursor and Claude Code** agent runtimes — the rule consumers.

**Origin/attribution:** rules adapted from `obra/superpowers` and `ed3dai/ed3d-plugins`
(README "Origin").

## Build / Run / Test
No compile/test toolchain. Operations are script invocations:

```bash
# One-time per machine
git clone https://bitbucket.org/pryoninc/ai-dev-playbook ~/ai-dev-playbook
bash ~/ai-dev-playbook/scripts/install-global-safety-net.sh
bash ~/ai-dev-playbook/scripts/install-aliases.sh        # adds pbi, pbd

# Bootstrap a target project repo
cd /path/to/project
bash ~/ai-dev-playbook/scripts/playbook-init.sh --tool both   # or: pbi

# Verify a repo's setup
bash ~/ai-dev-playbook/scripts/playbook-doctor.sh            # or: pbd
bash ~/ai-dev-playbook/scripts/playbook-doctor.sh --agent    # structured output

# Working on the playbook itself (regen Claude rules after editing .mdc)
./scripts/sync-rules.sh --format claude --local

# Distribute rules to all sync targets
./scripts/sync-rules.sh --format all
./scripts/sync-rules.sh --check                              # drift only
```

There is no CI test suite; correctness is enforced by `playbook-doctor.sh` drift checks and
the rule effectiveness scorecard (`docs/rule-effectiveness-scorecard.md`).

## Deployment
Not deployed. "Deployment" here means **distribution to developer machines and repos**:
clone to `~/ai-dev-playbook`, run the per-machine installers once, then `sync-rules.sh`
pushes rule updates into each repo in `~/.playbook-sync-targets`. No Docker, Helm, Terraform,
or FluxCD artifacts exist in this repo (consistent with it being process tooling rather than a
service).

## Notes & Gotchas
- **This is a source repo, not a target.** `AGENTS.md` explicitly says do **not** run
  `playbook-init.sh` here. Edit rules in `cursor/rules/*.mdc`, then regenerate `claude/rules/`.
- **Two-format rule pipeline:** `claude/rules/*.md` is generated — never hand-edit. Cursor
  consumes `.mdc`; Claude Code consumes the stripped `.md`.
- **`~/.playbook-sync-targets` is untracked and local** — a repo silently drifts if it's not
  registered there; `playbook-doctor.sh` now warns specifically about this.
- **Global safety net mutates `~/CLAUDE.md`** via marker-delimited blocks
  (`agent-identity`, `session-start`, `agent-protocol`); supports `--check`/`--uninstall`.
- **Worktrees share one beads DB** via `.beads/redirect`; Cursor bypasses `bd worktree create`,
  so `setup-worktree.sh` runs as a `postCreate` hook (`.cursor/worktrees.json`).
- **Agent-protocol contract:** doctor `--agent` exit codes drive agent automation
  (`2`=bootstrap, `3`=rules_drift with `rules_drift_{cursor,claude,both}` SUMMARY key, `1`=error).
- **Governance:** PR template requires an `Assisted-by` AI-disclosure section per the
  "Agentic Covenant" (`CODE_OF_CONDUCT.md`, `docs/governance.md`).
- **Hosting split (inferred):** this repo lives on Bitbucket while the `connectors` monorepo
  uses GitHub — agents should not assume a single git host across the fleet.
