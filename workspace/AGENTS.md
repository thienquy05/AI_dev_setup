# Workspace

Every repo lives in this folder. Start here and read the routing table before working in a repo. For Claude gated work in a repo whose hooks load only at launch, start a new Claude session inside that repo before gated edits or commands: changing directory in a running session does not load them. The global rules (`~/.codex/AGENTS.md`, from AI_dev_setup) apply too; this file only routes.

## Before working in a repo
1. Read its rules file below (paths are relative to this folder). No row: global rules only.
2. Run commands inside the repo (`cd <repo>` or `git -C <repo>`). One repo per task unless the task names several.
3. Agent notes, memory and process docs go in `.agents/<repo>/`, never in the repo. Short-lived handoffs go in the repo's git-ignored `.handoff/`.

| Repo | Rules | Notes |
|---|---|---|
| [REPO] | `.agents/[REPO]/AGENTS.md` | [public/private; team repo; anything that must stay tracked and why] |

## Adding a repo
Clone it into this folder and read its existing instructions first. If it needs a workspace rules file, offer to adopt `~/.codex/templates/` and get the owner's approval before copying; then merge with the existing rules, fill every placeholder and add its row above.
