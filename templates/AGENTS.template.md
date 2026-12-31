# [PROJECT_NAME]

> Becomes the `## [PROJECT_NAME]` section of the workspace `AGENTS.md` (headings one level down), never a file in the repo. Replace every `[PLACEHOLDER]` and delete what does not apply; aim for under ~3 KB. The global rules (git, privacy, secrets, autonomy) and the shared project rules (tools, model routing, tests, reviews, cleanup) already apply: write only what this repo adds or overrides. Project facts (stack versions, decisions, open questions) go in the PRD. Delete this note.

[WHAT IT DOES, FOR WHOM]. [public | private]; treat a repo that may become public as public now.

- `[docs/PRD.md]`: source of truth for what and why. Decisions and open questions: `[PRD section]`.
- `[docs/plans/<feature>_plan.md]` and `[docs/plans/<feature>_progress.md]`: plan and live status. Keep the progress file current; move finished history to an archive section.
- `.agents/[PROJECT_NAME]/process/`: process documents; follow `HARNESS_PROCESS.md`, scaled to the change (a typo fix needs no plan).

## Current phase
`[PHASE]`. What may be changed in this phase: `[SCOPE]`.

## Roles
The owner decides scope and approves every phase gate. `[Claude Code | Codex]` implements; the other reviews. Exactly one agent writes a given file at a time.

## Hard rules for this repo
- **Installs.** Before installing a package or running `npx …@latest`, state the exact source (official publisher, HTTPS) and why, and wait for approval. Pin versions once approved. Project-local installs only. `[pre-approved list, if any]`
- **Security gate.** Every phase ends with `SECURITY_GATE.md`; a production release also needs its pre-production checklist. Unfixed vulnerability details never go into git, PRs or issues.
- `[Data or privacy restrictions beyond the global rules]`

## Code and tests
- Stack: `[STACK]`. Run all checks: `scripts/check.sh`. One test: `[COMMAND]`.
- UI viewports and runners: `[VIEWPORTS]`.
- `[Project-specific pitfalls]`

## Tools that differ from the shared set
| Tool | Status | How it is used here |
|---|---|---|
| ECC planning (`/prp-prd` → `/prp-plan` → `/prp-implement`) | `[ON/OFF]` | Outputs go in `docs/`, not `.claude/PRPs/`. Codex follows the same steps by hand |
| harness-os | `[ON/OFF]` | Shared harness-os rules apply when ON |
| ruflo | `[ON/OFF]` | `[LIMITED SCOPE]`; its data folders stay git-ignored |
| Cloudflare `security-audit` skill | `[ON/OFF]` | Phase-gate audit; pin and verify before each run (`SECURITY_GATE.md`) |

Disabled tools stay disabled until the owner re-enables them.
