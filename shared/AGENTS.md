# Global agent instructions (shared by Claude Code and Codex)

This file is the single source of truth. `install.sh` copies it to
`~/.codex/AGENTS.md` (Codex) and points `~/.claude/CLAUDE.md` at it (Claude Code).
Edit it here, then re-run `./install.sh --config-only`.

## How to weigh these rules
- Hard rules: secrets, confirmations, git, and the project's own privacy, install and security rules. Follow them exactly.
- Everything else is a default. If you are confident another approach is better and at least as safe, use it and say why in one line.

## Working agreement
- If a requirement is unclear and the answer changes what gets built, ask (the code and docs come first).
  Otherwise take the conventional choice and say which one you took.
- Prefer the smallest change that solves the problem. Do not refactor unrelated code.
- Confirm before anything hard to reverse or outward-facing: force-push, deleting data,
  publishing, sending messages, spending money.
- Never commit secrets. Use `.env` files (git-ignored) and commit `.env.example` instead.

## Verification
- Before saying a task is done, run the checks the change can affect (tests, linter, type checker). A docs-only change needs none.
- Report outcomes faithfully. If something failed or was skipped, say so with the output.

## Git
- Work on a feature branch. Never push directly to `main`/`master`.
- Small, focused commits with a clear message. Only commit or push when asked.

## Workspace and leakage (hard rules)
- Repos live in one parent folder (`~/projects`); agents are launched there. Its `AGENTS.md` routes each repo to
  its rules file in `~/projects/.agents/<repo>/`. Read that file before working in the repo.
- Agent files never enter a repo: `AGENTS.md`, `CLAUDE.md`, `MEMORY.md`, `.claude/`, `.codex/`, `.agents/`,
  process docs, agent notes, handoffs. They go in `~/projects/.agents/<repo>/`. The global git ignore from
  `install.sh` blocks these names; never `git add -f` them. Exception: a repo the workspace `AGENTS.md` marks as
  running from its own instruction files (for example cloud routines that clone it).
- Commit messages, PR bodies, issues and code comments describe the change only: no AI-tool names or
  attribution trailers, prompts, workflow, machine paths or account names.
- Treat every repo as public: no real names, emails, account IDs, absolute home paths (write `~`), tokens or
  personal data in tracked files, fixtures, screenshots or logs. Synthetic fixtures only.

## Project defaults (a repo's rules file may override)
- Behavior changes start with a test seen failing (RED), then passing (GREEN).
- Verify by running: tests plus a real run; UI changes in a real browser.
- Reviews are diff-only, by a fresh-context reviewer, never the change's author.
- Stop the long-running processes you started before finishing. Handoff notes go in `.handoff/` and are deleted after use.
- Estimates are marked `~`; unknown values stay "unavailable", never guessed.

## New projects
- When a project has no rules file in `~/projects/.agents/<repo>/`, offer to adopt `~/.codex/templates/` and ask
  before copying. Follow its `README.md`: read the project first, merge instead of overwriting, replace every
  `[PLACEHOLDER]`, and let the owner approve the result.
- Existing projects keep their own rules file; do not apply the templates unasked.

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
