# agent-harness

Shared instructions, roles and runbooks for AI agents coordinated in Multica.
This repo is the source of truth. Multica only points at it, so the same setup
can be rebuilt on another machine or run by another LLM.

## How a run works

![One agent run in ten steps](docs/architecture.png)

Follow the numbers. A run starts from an issue, a schedule or a tag in Slack (1), and ends when the owner sets the issue to Done (10).

| Mark | Limit | Kind |
|---|---|---|
| A | What the role file says the agent may do | Soft. An instruction, not a lock |
| B | What the agent CLI is signed in to: model plan and connectors | Hard |
| C | What the Mac user can reach: Git credentials and files | Hard |

## What lives where

| Path | Purpose |
|---|---|
| `AGENTS.md` | The shared contract every agent reads first, whichever tool runs it |
| `CLAUDE.md` | Entry point for Claude Code. Points to `AGENTS.md`, holds no rules of its own |
| `roles/` | One file per agent role: scope, working rules, permission limits |
| `registry/agents.md` | Which agents exist in Multica and whether each was tested |
| `runbooks/` | Repeatable procedures, including machine setup and the agent smoke test |
| `docs/` | The architecture diagram |

## Reusing this for another project

1. Copy or fork the repo.
2. Keep `AGENTS.md` and `CLAUDE.md` as they are, apart from the owner line.
3. Rewrite `roles/` and `registry/agents.md` for the new project.

## Setting up a machine

See `runbooks/setup-multica-mac.md`.
