# Agent registry

Record of what is configured in H's Multica workspace. Multica is the
authority; check with `multica agent list` before relying on this table.
No secrets in this file.

Last updated: 2026-12-13.

## Workspace
| Name | ID | Server |
|---|---|---|
| Hadiqa | `50943e6e-a6b8-4204-b698-019366f649a8` | Self hosted on H's MacBook Pro, http://localhost:3000 |

This repo is listed under Settings, Code, Repositories as `https://github.com/hadiqamalik/agent-harness`. Agent Git identity: Runtime host.

## Runtimes
| Runtime | Host | Notes |
|---|---|---|
| Claude (Claude Code) | apps-MacBook-Pro.local | Signed in on the Claude Team plan. Runs only while Docker and the daemon are running |
| Cursor (cursor-agent) | apps-MacBook-Pro.local | Signed in as hadiqa@datumlabs.io. Used by PR Reviewer |

## Owner
| Name | Slack handle |
|---|---|
| Hadiqa Malik (H) | `U054K7ME4H4` |

## Agents
| Agent | Slack handle | Runtime / model | Role file | Status |
|---|---|---|---|---|
| Mika | None | Claude / runtime default | `roles/mika-coordinator.md` | Configured. First task passed (HADI-2, README written to a test folder). Not yet pointed at this repo |
| Jarvis | `U0CS35BQN2E` | Claude / runtime default | `roles/daily-ops.md` | Configured. Loads this repo with `multica repo checkout` |
| Cap | `U0CS8CLLH1S` | Claude / runtime default | `roles/cap.md` | Slack app connected. No runbooks yet |
| PR Reviewer | None | Cursor / runtime default | `roles/pr-reviewer.md` | Configured. First review done (HADI-5) |

## Autopilots
| Name | Schedule | Assigned to | Runbook | Status |
|---|---|---|---|---|
| Morning brief | Weekdays 9:00 AM Asia/Karachi | Jarvis | `runbooks/morning-brief.md` | Not created yet |
