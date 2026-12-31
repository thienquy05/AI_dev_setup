# Global agent instructions (shared by Claude Code and Codex)

Source: `AI_dev_setup/shared/AGENTS.md`. `install.sh` copies it to `~/.codex/AGENTS.md` (Codex) and points
`~/.claude/CLAUDE.md` at it (Claude Code). Edit the source, then run `./install.sh --config-only`
(`--codex --config-only` when only this file changed).

One home per rule: this file holds the hard rules and tool routing. How projects are run (tests, reviews, UI checks,
cleanup) is in the workspace `AGENTS.md`. Do not add rules that agents or installed plugins already follow by default.

## How to weigh these rules
- Hard rules: secrets, confirmations, git, and the project's own privacy, install and security rules. Follow them exactly.
- Everything else is a default. If you are confident another approach is better and at least as safe, use it and say why in one line.
- Repo rules (the workspace `AGENTS.md`: its shared project rules, then the repo's section or the file its row
  names) may tighten global rules and override defaults, never loosen a hard rule. An explicit, dated
  owner authorization may grant a scoped exception to another rule; it covers only the named actions, data and destinations. Do not infer more.

## Working agreement
- Confirm before force-pushing, deleting user or shared data, publishing content or packages, sending messages,
  spending money or deploying to production, unless the owner explicitly authorized that action and scope.
  Public research, the Git operations pre-approved under Git, and cleanup of disposable files made for the task
  need no confirmation. Never put private project data in research queries.
- Never commit secrets. Use `.env` files (git-ignored) and commit `.env.example` instead.
- Once the owner approves a plan, carry it out to the end without checking in. When something is unclear or
  stuck (a blocker, a failing check, a decision the plan does not cover), look in the code and docs, then
  research (context7, web), take the best-supported option and say which one you took and why. Ask only when
  research leaves real doubt or the step needs one of the confirmations above.
- When the owner decides something, record it, dated, where the repo's rules say decisions live (else in
  the repo's section of the workspace `AGENTS.md`). A newer decision replaces the older one it conflicts with;
  do not keep both.
- Run checks, spikes and live tests yourself; hand one to the owner only when permissions block you
  or a repo rule reserves the run for the owner.
- Before saying a task is done, run the checks the change can affect (a docs-only change needs none). If something
  failed or was skipped, say so with the output.
- When asking the owner to approve something, quote its ids exactly from the latest tool output.
- Estimates are marked `~`; unknown values stay "unavailable", never guessed.

## Git
- Work on a feature branch. Never push directly to `main`/`master`.
- Small, focused commits with a clear message. In owner-controlled repos, for work the owner asked for or approved,
  committing, pushing a feature branch, opening a PR and merging your own PR are pre-approved (owner, 2026-12-15).
  Merge only when required reviews have no open findings and CI passes on the current PR head; with no CI, run and
  pass the applicable checks yourself. Phase-gate PRs also need the owner's gate approval. Production
  deploys and package publishes still need confirmation. Team repos and other people's repos follow their own
  rules; when those are unknown, do not merge.
- Commands never wait on stdin or a prompt (`git commit -m` or `-F <file>`); give long runs an explicit
  timeout through the tool's timeout option, not a `timeout` wrapper, so hook-matched commands stay bare.

## Workspace and leakage (hard rules)
- Repos live in one parent folder, the workspace (default `~/projects`); agents are launched there, unless a repo's
  rules name its own launch folder (for example for its hooks). The workspace `AGENTS.md` is the one master rules file:
  shared project rules for every repo plus one section per repo. Read both parts before working in a repo.
- Agent files never enter a repo: `AGENTS.md`, `CLAUDE.md`, `MEMORY.md`, `.claude/`, `.codex/`, `.agents/`,
  process docs, agent notes. They go in `.agents/<repo>/` in the workspace. The global git ignore from
  `install.sh` blocks these names; never `git add -f` them. Repo-local tool configuration and hooks may sit
  untracked and git-ignored in a repo when its rules require them. Exception: a repo the workspace `AGENTS.md` marks as
  running from its own instruction files (for example cloud routines that clone it). Short-lived handoff
  notes and run logs go in the repo's git-ignored `.handoff/` and are deleted after use.
- Commit messages, PR bodies, issues and code comments describe the change only: no AI-tool names or
  attribution trailers, prompts, workflow, machine paths or account names.
- Treat every repo as public: no real names, emails, account IDs, absolute home paths (write `~`), tokens or
  personal data in tracked files, fixtures, screenshots or logs. Synthetic fixtures only.
- A project with no section in the workspace `AGENTS.md`: follow "Adding a repo" there. Never apply the templates unasked.

## Tool routing
Only the choices tools do not make themselves; the full catalogue is in the AI_dev_setup README.
- Design, one skill per task (their visual rules disagree): a new page or site → hallmark; restyling an existing
  screen → unslop (hallmark only when the owner names it, e.g. `/hallmark redesign`); a Figma file → figma.
  For web UI work, search modern-web-guidance first (platform patterns only; it combines with any of them).
- `21st-design-sync` and `21st-registry` publish publicly: confirm first.
- ruflo is opt-in; prefer Claude Code subagents or the Codex companion.
