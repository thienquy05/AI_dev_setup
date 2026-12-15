# Global agent instructions (shared by Claude Code and Codex)

Source: `AI_dev_setup/shared/AGENTS.md`. `install.sh` copies it to `~/.codex/AGENTS.md` (Codex) and points
`~/.claude/CLAUDE.md` at it (Claude Code). Edit the source, then run `./install.sh --config-only`
(`--codex --config-only` when only this file changed).

## How to weigh these rules
- Hard rules: secrets, confirmations, git, and the project's own privacy, install and security rules. Follow them exactly.
- Everything else is a default. If you are confident another approach is better and at least as safe, use it and say why in one line.
- Repo rules (the workspace `AGENTS.md`: its shared project rules, then the repo's section or the file that section
  names) may tighten global rules and override Project defaults, never loosen a hard rule. An explicit, dated owner authorization may grant
  a scoped exception to another rule; it covers only the named actions, data and destinations. Do not infer more.

## Working agreement
- Prefer the smallest change that solves the problem. Do not refactor unrelated code.
- Confirm before force-pushing, deleting user or shared data, publishing content or packages, sending messages,
  spending money or deploying to production, unless the owner explicitly authorized that action and scope.
  Public research, the Git operations pre-approved under Git, and cleanup of disposable files made for the task
  need no confirmation. Never put private project data in research queries.
- Never commit secrets. Use `.env` files (git-ignored) and commit `.env.example` instead.
- Once the owner approves a plan, carry it out to the end without checking in. When something is unclear or
  stuck (a blocker, a failing check, a decision the plan does not cover), look in the code and docs, then
  research (context7, web), take the best-supported option and say which one you took and why. Ask only when research leaves real doubt or the step needs one
  of the confirmations above.
- When the owner decides something, record it, dated, where the repo's rules say decisions live (else in
  the repo's section of the workspace `AGENTS.md`). A newer decision replaces the older one it conflicts with; do not keep both.
- Run checks, spikes and live tests yourself; hand one to the owner only when permissions block you
  or a repo rule reserves the run for the owner.
- When asking the owner to approve something, quote its ids exactly from the latest tool output.

## Verification
- Before saying a task is done, run the checks the change can affect (tests, linter, type checker). A docs-only change needs none.
- Report outcomes faithfully. If something failed or was skipped, say so with the output.

## Git
- Work on a feature branch. Never push directly to `main`/`master`.
- Small, focused commits with a clear message. In owner-controlled repos, for work the owner asked for or approved,
  committing, pushing a feature branch, opening a PR and merging your own PR are pre-approved (owner, 2026-12-15).
  Merge only when required reviews have no open findings and CI passes on the current PR head; with no CI, run and
  pass the applicable Verification checks yourself. Phase-gate PRs also need the owner's gate approval. Production
  deploys and package publishes still need confirmation. Team repos and other people's repos follow their own
  rules; when those are unknown, do not merge.
- Commands never wait on stdin or a prompt (`git commit -m` or `-F <file>`); give long runs an explicit
  timeout through the tool's timeout option, not a `timeout` wrapper, so hook-matched commands stay bare.

## Workspace and leakage (hard rules)
- Repos live in one parent folder (`~/projects`); agents are launched there, unless a repo's rules name its
  own launch folder (for example for its hooks). The workspace `AGENTS.md` is the one master rules file: shared project
  rules for every repo plus one section per repo. Read the shared rules and the repo's section before working in it.
- Agent files never enter a repo: `AGENTS.md`, `CLAUDE.md`, `MEMORY.md`, `.claude/`, `.codex/`, `.agents/`,
  process docs, agent notes. They go in `~/projects/.agents/<repo>/`. The global git ignore from
  `install.sh` blocks these names; never `git add -f` them. Repo-local tool configuration and hooks may sit
  untracked and git-ignored in a repo when its rules require them. Exception: a repo the workspace `AGENTS.md` marks as
  running from its own instruction files (for example cloud routines that clone it). Short-lived handoff
  notes and run logs go in the repo's git-ignored `.handoff/` instead (see Project defaults); process docs still go
  in `~/projects/.agents/<repo>/`.
- Commit messages, PR bodies, issues and code comments describe the change only: no AI-tool names or
  attribution trailers, prompts, workflow, machine paths or account names.
- Treat every repo as public: no real names, emails, account IDs, absolute home paths (write `~`), tokens or
  personal data in tracked files, fixtures, screenshots or logs. Synthetic fixtures only.

## Project defaults (repo rules may override)
- Behavior changes start with a test seen failing for the expected reason (RED), then passing (GREEN).
- Verify by running: tests plus a real run; UI changes in a real browser.
- Reviews are diff-only, by a fresh-context reviewer, never the change's author.
- Stop the long-running processes you started before finishing. Handoff notes go in `.handoff/` and are deleted after use.
- Estimates are marked `~`; unknown values stay "unavailable", never guessed.

## New projects
- When a project has no section in the workspace `AGENTS.md`, offer to adopt `~/.codex/templates/` and ask
  before copying. Follow its `README.md`: read the project first, merge instead of overwriting, replace every
  `[PLACEHOLDER]`, and let the owner approve the result.
- Existing projects keep their own section; do not apply the templates unasked.

## Tools available (categories; see the repo README for details)
- core: context7 (current library docs, when an API or version may differ from what you know);
  plugins ponytail (minimal-code discipline), code-review, codex bridge (Claude Code only), ECC.
- dev: playwright (real Chrome), chrome-devtools (via ECC), token-optimizer, github, vercel.
- design: magic (UI components), ui-ux-pro-max (UI/UX rules), modern-web-guidance (current HTML/CSS/client-JS platform patterns; search first for web UI work), hallmark (new pages), unslop (existing UI that looks AI-generated), figma (Figma files), 21st (21st.dev React/shadcn components, skills + MCP; 21st-design-sync and 21st-registry publish publicly, so confirm first), excalidraw (diagrams), design plugin skills.
  Which design skill to use: a new page or site → hallmark; restyling an existing screen → unslop
  (hallmark only when the user names it, e.g. `/hallmark redesign`); reading or editing a Figma file → figma.
  One design skill per task: do not stack their visual rules, since they disagree on details.
- ruflo (opt-in, `--ruflo`): swarms, orchestration. Prefer Claude Code subagents or the Codex companion.
- video / audio: remotion (React video, skill pack), ffmpeg-llm, watch-video, transcribe-so, ElevenLabs.
- docs: pdf, Claude Docs, Google Drive, docx/pdf/pptx/xlsx skills.
- Only use a tool that is actually connected in the current session; do not assume the full list is present.
