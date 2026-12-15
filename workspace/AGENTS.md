# Workspace rules (master)

The one rules file for every repo in this folder. Claude Code loads it through `CLAUDE.md` (`@AGENTS.md`); Codex reads it directly. The global rules (`~/.codex/AGENTS.md`, from AI_dev_setup) apply too. Order: global rules, then **Shared project rules** (every repo), then the repo's own section, which may tighten or override the shared rules but never loosens a global hard rule. For Claude gated work in a repo whose hooks load only at launch, start a new Claude session inside that repo before gated edits or commands: changing directory in a running session does not load them.

## Before working in a repo
1. Read **Shared project rules** and the repo's section (table below). Where the Rules column names a file instead, read that file: it wins over the shared rules. No row: global and shared rules only.
2. Run commands inside the repo (`cd <repo>` or `git -C <repo>`). One repo per task unless the task names several.
3. Agent notes, memory and process docs go in `.agents/<repo>/`, never in the repo. Short-lived handoffs go in the repo's git-ignored `.handoff/`.

| Repo | Rules | Notes |
|---|---|---|
| [REPO] | § [REPO] | [public/private; team repo; anything that must stay tracked and why] |
| [REPO_WITH_OWN_FILE] | `[REPO_WITH_OWN_FILE]/CLAUDE.md` | [why its rules must stay in its own file, e.g. cloud routines clone it]; that file wins over the shared rules |

## Adding a repo
Clone it into this folder and read its existing instructions first. If it needs rules, offer to adopt `~/.codex/templates/` and get the owner's approval before copying; then add a `## <repo>` section below holding only what differs from the shared rules, and add its row above.

---

## Shared project rules (every repo here)

Rules that apply to every repo in this folder, written once so every repo gets the same instruction (for example: which tools are always on, how UI changes are verified, how reviews and cleanup run). Team repos and other people's repos keep their own rules where these conflict.

- [SHARED_RULE]

---

## [REPO]

[Only what is specific to this repo: source-of-truth docs, roles, hard rules, current phase, stack, test commands. Start from `~/.codex/templates/AGENTS.template.md`.]
