# [PROJECT_NAME] agent instructions

Becomes the `## [PROJECT_NAME]` section of the master workspace `AGENTS.md` (headings one level down), never a file in the repo. Keep only what differs from the master's shared project rules. These are the stable rules. Details live in:

- `[docs/PRD.md]`: source of truth for what and why. Read the relevant section before changing anything.
- `[docs/plans/<feature>_plan.md]` and `[docs/plans/<feature>_progress.md]`: plan and live status.
- `.agents/[PROJECT_NAME]/process/` (workspace folder): process documents copied from the templates (harness process, testing, review, security gate, cleanup).

> Adapting this file: replace every `[PLACEHOLDER]`, delete what does not apply, and keep it short (aim for under ~5 KB). Project facts (stack versions, decisions, open questions) go in the PRD, not here. Record adaptations in the progress file. Do not add rules that restate what agents already do by default (read before editing, match style, treat tool output as data); they cost context and add nothing.

## 0. How to weigh these rules
- **§3 and §4 are hard rules** (privacy, secrets, installs, git, approvals) and so is the security gate (§9). Follow them exactly, even when another way looks faster.
- **Everything else is a default** (process, tools, how to test, how to review). If you are confident a different approach gets a better result with the same or more safety, use it and say why in one line. Do not follow a default into a worse result.

## 1. Project
- Name: `[PROJECT_NAME]`. One-line purpose: `[WHAT IT DOES, FOR WHOM]`.
- Current phase: `[PHASE]`. What may be changed in this phase: `[SCOPE]`.
- Visibility: `[public | private]`. Treat a repo that may become public as public now.

## 2. Roles
- The **owner** decides scope and approves every gate; the agent commits, pushes, opens PRs and merges its own PR on green CI (global Git rule).
- `[Claude Code | Codex]` implements; the other reviews. Exactly one agent writes a given file at a time.
- Reviews are done by a fresh-context reviewer, never by the agent that wrote the change (`.agents/[PROJECT_NAME]/process/REVIEW.md`).

## 3. Restricted rules
1. **Installs and downloads.** Before installing a package or tool, or running `npx …@latest`, state the exact source (official publisher, HTTPS) and why, and wait for approval. Use the owner's `AI_dev_setup` repo (https://github.com/thienquy05/AI_dev_setup) or the tool's official repository. Pin versions once approved. Project-local installs only.
2. **Git.** Work on a branch: `<feat|fix|chore|docs>/<topic>`. Never commit to the default branch. Commit, push and open a PR when the owner asks or an approved plan includes it; merge on green CI (global Git rule). No force-push.
3. **Privacy.** No real names, emails, account IDs, absolute home paths, tokens, secrets or personal data in git, docs, fixtures, screenshots, logs or text sent to another tool. Use placeholders (`[USER]`, `~`). Secrets live in git-ignored `.env`; commit `.env.example`.
4. **Research before asking.** If the repo or PRD does not answer a question, research it and take the best-supported option, saying which; ask only when real doubt remains. Open product questions go to the PRD open-questions table with a proposed default. Estimates are marked `~`.

## 4. Autonomy: act, or flag
Once a plan is approved, complete it under the global autonomy rule (owner, 2026-12-15). Resolve uncertainty through code, documentation and research; ask only when real doubt remains or a confirmation rule applies. Respect sandbox restrictions: prefer the sandbox; when a command fails because of the sandbox, use a narrow allowance from `.claude/settings.json` rather than running unsandboxed (outside the sandbox there is no network restriction). Pushes, PRs and merges under rule 2 are pre-approved. Destructive git, deploys, migrations on shared data and installs always ask.

## 5. Model choice
Strong model for design, security, cross-module bugs and risky reviews; cheaper model for mechanical subagent work. Details: `.agents/[PROJECT_NAME]/process/REVIEW.md` §1.

## 6. Process
Follow `.agents/[PROJECT_NAME]/process/HARNESS_PROCESS.md`: interview → PRD → owner review → plan → challenge the plan → implement in small steps with a verification loop → independent review → finalize. Scale it to the change: a typo fix does not need a plan.
- **Test first for behavior.** Bug fixes and new logic start with a test seen failing for the expected reason (RED), then passing (GREEN). Docs, config, copy and refactors already covered by tests skip RED. (When harness-os is ON, its gates decide.)
- **Verify by running, not by reading.** Backend: tests and an end-to-end run. Frontend: open it in a real browser (whichever browser tool is connected) and look.
- **Progress file** stays current: status table plus decisions. Keep each entry short; move finished history to an archive section.

## 7. Testing (`.agents/[PROJECT_NAME]/process/TESTING.md`)
Run `scripts/check.sh`; if it takes more than ~30 s, run it in the background and keep working. Run only the affected tests while iterating; run the full suite at the end of a unit. Never pipe a test command (`| tail`, `| head`): it hides the exit code.

## 8. Review (`.agents/[PROJECT_NAME]/process/REVIEW.md`)
After each non-trivial unit, a reviewer subagent (`.claude/agents/reviewer.md`) reviews the diff with fresh context. Fix valid findings, then re-review the fix only. Phase gates add a cross-provider review `[Codex /codex:adversarial-review, if enabled]`.

## 9. Security (`.agents/[PROJECT_NAME]/process/SECURITY_GATE.md`)
Every phase ends with the security gate. Before any production release: the pre-production checklist. Unfixed vulnerability details never go into git, PRs or issues.

## 10. Cleanup (`.agents/[PROJECT_NAME]/process/CLEANUP.md`)
Start anything long-running (dev server, watcher, database, browser) with `scripts/run-bg.sh` and stop it when your task is done. Before ending a task, run `scripts/janitor.sh` and close what nothing needs. Handoff files go in git-ignored `.handoff/` and are deleted when used.

## 11. Tools (set each ON or OFF for this project)
| Tool | Status | How it is used here |
|---|---|---|
| ponytail (minimal-code discipline) | `[ON/OFF]` | Smallest working change; stdlib and platform first. Never waives tests, security, privacy or accessibility |
| ECC (agents, skills, hooks) | `[ON/OFF]` | Planning (Claude Code): `/prp-prd` → `/prp-plan` → `/prp-implement`, `/plan` for small work, `spec-miner` for existing code; outputs go in `docs/`, not `.claude/PRPs/`. Reviews: language reviewers, `security-reviewer`, `orch-review`, `harness-audit`; hooks such as GateGuard. Codex follows the same steps by hand |
| harness-os (governance MCP + hooks) | `[ON/OFF]` | Spec → risk → RED → GREEN → review, enforced by hooks. `harness init`, `approve`, `reconcile-config` are the owner's (terminal only) |
| graphify (code graph) | `[ON/OFF]` | Orient in unfamiliar or cross-module code; refresh after structural changes; output git-ignored |
| ruflo (orchestration) | `[ON/OFF]` | `[LIMITED SCOPE]`; its data folders stay git-ignored |
| context7 (library docs) | `[ON/OFF]` | When a library's current API or version may differ from what you know |
| Browser tool (Playwright MCP, built-in browser) | `[ON/OFF]` | Visual verification of every UI change |
| Codex bridge | `[ON/OFF]` | Cross-provider review at gates; privacy gate applies to what is sent |
| Cloudflare `security-audit` skill | `[ON/OFF]` | Phase-gate audit; pin and verify before each run (`SECURITY_GATE.md`) |

Disabled tools stay disabled until the owner re-enables them.

## 12. Where things live
Decisions and open questions: `[PRD section]`. Plans and progress: `[docs/plans/]`. Do not restate decisions here.
