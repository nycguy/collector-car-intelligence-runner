---
name: engineering-recovery
description: Recover an interrupted software-development session from Git and a compact project checkpoint.
---

Read the repository's AGENTS.md, PROJECT_STATE.json, git status and exact branch HEAD. Compare code_sha with the actual commit. If divergent, inspect new commits and uncommitted changes before doing work. Identify accepted scope, last demonstrated test, blockers and release state. State the next concrete action. After a coherent tested change, commit code, then update and commit the checkpoint in a second commit. If access fails, save a clearly marked unpublished local bundle. Do not claim that an unpublished state is durable in GitHub. Never store credentials or private data in state.
