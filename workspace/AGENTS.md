# Workspace

Every repo lives in this folder. Launch Claude Code or Codex here, then work in the repo the task names. The global rules (`~/.codex/AGENTS.md`, from AI_dev_setup) apply too; this file only routes.

## Before working in a repo
1. Read its rules file below (paths are relative to this folder). No row: global rules only.
2. Run commands inside the repo (`cd <repo>` or `git -C <repo>`). One repo per task unless the task names several.
3. Agent notes, memory and process docs go in `.agents/<repo>/`, never in the repo. Short-lived handoffs go in the repo's git-ignored `.handoff/`.

| Repo | Rules | Notes |
|---|---|---|
| [REPO] | `.agents/[REPO]/AGENTS.md` | [public/private; team repo; anything that must stay tracked and why] |

## Adding a repo
Clone it into this folder. If it needs rules, copy `~/.codex/templates/AGENTS.template.md` to `.agents/<repo>/AGENTS.md`, fill it in, and add a row above.
