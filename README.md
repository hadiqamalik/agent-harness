# agent-harness

Shared instructions, roles and runbooks for AI agents coordinated in Multica.
This repo is the source of truth. Multica only points at it, so the same setup
can be rebuilt on another machine or run by another LLM.

## What lives where

| Path | Purpose |
|---|---|
| `AGENTS.md` | The shared contract every agent reads first, whichever tool runs it |
| `CLAUDE.md` | Entry point for Claude Code. Points to `AGENTS.md`, holds no rules of its own |
| `roles/` | One file per agent role: scope, working rules, permission limits |
| `registry/agents.md` | Which agents exist in Multica and whether each was tested |
| `runbooks/` | Repeatable procedures, including machine setup and the agent smoke test |

## Reusing this for another project

1. Copy or fork the repo.
2. Keep `AGENTS.md` and `CLAUDE.md` as they are, apart from the owner line.
3. Rewrite `roles/` and `registry/agents.md` for the new project.

## Setting up a machine

See `runbooks/setup-multica-mac.md`.
