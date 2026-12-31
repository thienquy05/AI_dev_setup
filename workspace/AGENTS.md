# Workspace rules (master)

The one rules file for every repo in this folder. Claude Code loads it through `CLAUDE.md` (`@AGENTS.md`); Codex reads it directly. The global rules (`~/.codex/AGENTS.md`, from AI_dev_setup) apply too. Order: global rules, then **Shared project rules** (every repo), then the repo's own section, which may tighten or override the shared rules but never loosens a global hard rule. Repo paths in a section are relative to that repo; `.agents/<repo>/…` paths are in this workspace folder, never in the repo.

## Before working in a repo
1. Read **Shared project rules** and the repo's section (table below). Where the Rules column names a file instead, read that file: it wins over the shared rules. No row: global and shared rules only.
2. Run commands inside the repo (`cd <repo>` or `git -C <repo>`). One repo per task unless the task names several.
3. Agent notes, memory and process docs go in `.agents/<repo>/`.

| Repo | Rules | Notes |
|---|---|---|
| [REPO] | § [REPO] | [public/private; team repo; harness-os; anything that must stay tracked and why] |
| [REPO_WITH_OWN_FILE] | `[REPO_WITH_OWN_FILE]/CLAUDE.md` | [why its rules must stay in its own file, e.g. cloud routines clone it] |

## Adding a repo
Clone it into this folder and read its existing instructions first. If it needs rules, offer to adopt `~/.codex/templates/` (follow its `README.md`) and get the owner's approval before copying; then add a `## <repo>` section below holding only what differs from the shared rules, and add its row above.

---

## Shared project rules (every repo here)

Team repos and other people's repos keep their own rules where these conflict. This block is the same on every machine: its source is `AI_dev_setup/workspace/AGENTS.md`. Change it there, then copy it into the workspace file.

### Tools (same set everywhere)
- **Ponytail** (owner, 2026-10-26): always on for Claude and Codex. If the banner "PONYTAIL MODE ACTIVE" is missing, run `/ponytail full`. Mark a deliberate shortcut with a `ponytail:` comment naming its limit and when to upgrade, whatever a tool's own default is. It never waives test-first, privacy, accessibility or a repo's design rules.
- **context7** (owner, 2026-10-24): use it for every library, framework or API question before writing code.
- **graphify** (owner, 2026-10-25): once a repo is in its coding phase, use it to orient before reading or changing code. Refresh the graph after structural changes. Keep its output folder git-ignored and never send it to Codex. Not used during planning-only phases.
- **UI**: verify every UI change in a real browser (Playwright MCP or the built-in browser, whichever is connected). Look at what renders, check the console and the key flows. Viewports and app-specific runners are in the repo section.
- **Codex** (standing rule, owner, 2026-10-22): Claude runs the Codex review itself (`/codex:adversarial-review`) after each design or plan unit Claude wrote and at phase gates (a repo's gate order replaces this timing), fixes every valid finding without asking, and gives the owner a summary (what, why, how). Privacy-check anything before it goes to Codex. Codex makes no file edits unless the owner or Claude asks.
- **No tool for the job**: search GitHub for a suitable tool and report what it is, how it is used and why; installing it waits for owner approval under the repo's install rule.

### Model routing
- **Opus**: design, architecture, security-relevant changes, bugs that cross modules or have no clear cause, reviews of risky or large diffs.
- **Sonnet**: single-file or mechanical changes, docs, test scaffolding, small fixes with a known cause.
- When unsure, start with Sonnet; escalate after one failed attempt, or as soon as the change touches security or data.

### Sandbox and approvals
Prefer the sandbox; when a command fails because of it, use a narrow allowance rather than running unsandboxed (outside the sandbox there is no network restriction). Destructive git, deploys, migrations on shared data and installs always ask; a merge that triggers a production deploy is a deploy.

### Tests
- Test-first (owner, 2026-10-21): every unit of work and every bug fix starts with a test run and seen failing for the expected reason (RED), then the code makes it pass (GREEN). Record the RED run in the progress file. Docs, config, copy and refactors already covered by tests need no RED. When reviewing, flag any change whose tests could not have failed.
- Verify by running: tests plus a real run, not by reading the code.
- Iterate on the affected tests; run the full suite once at the end of a unit. Never pipe a test command (`| tail`): it hides the exit code.

### Reviews
After each unit, a read-only reviewer with fresh context (the repo's `reviewer` subagent if it has one) reviews `diff -u baseline current` (or the PR diff) with the plan section and the test results, not the author's conversation. Fix valid findings test-first and re-review the fix diff only. A change's author cannot satisfy its own required review.

### Cleanup
Start anything long-running (dev server, watcher, database, browser) with `scripts/run-bg.sh` where the repo has it, otherwise as a background task you can stop, and stop it when the task is done. Where the repo has `scripts/janitor.sh`, run it (report) before ending a task and close what nothing needs; `--system` reaches other projects' tools, so it is a manual step, never automatic.

### harness-os repos (marked in the table)
- Claude may start in the workspace: the hook router (`~/.claude/hooks/harness-router/`, registry `governed.json`, wired in the workspace `.claude/settings.json`; source and setup in the harness_os repo) runs the repo's harness hooks for every call that touches it. Without the router, start Claude inside the repo: changing directory does not load its hooks. Run test commands from the repo root (`cd <repo>` as its own call) so harness records RED/GREEN.
- Run the configured test command bare, once: never pipe or chain it (`2>&1 | …`, `&& build`). The hook runs only the configured command, drops everything after it and ignores any flag other than `--` and existing paths. It runs the suite itself and then blocks the identical call: that block is the result (exit code, last 80 lines, full log path), not an error. Read the log path instead of re-running; run anything chained as a separate call.
- The gate fails closed: while Docker or its containers are down, the router can block Bash calls in any repo. Tell the owner; do not work around it.
- harness gates source files: spec, test seen failing, implement, passing, review.
- Rules come from `get_constitution` plus the repo's `.claude/constitution/<repo>.md` if present (read it: the MCP server does not merge it).
- `harness init` (writes `.claude/` and makes a commit), `reconcile-config` and `approve` are the owner's to run (interactive terminal); ask first. Any change to the repo's `.claude/harness.config.json`, `.claude/settings.json` or hooks blocks gated writes until the owner reconciles.
- Files a protection hook blocks (for example `eslint.config.js`) are the owner's to edit: give the exact lines to add, then continue.

---

## [REPO]

[Only what is specific to this repo: source-of-truth docs, roles, hard rules, current phase, stack, test commands. Start from `~/.codex/templates/AGENTS.template.md`.]
