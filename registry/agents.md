# Agent registry

Record of what is configured in H's Multica workspace. Multica is the
authority; check with `multica agent list` before relying on this table.
No secrets in this file.

Last updated: 2026-12-12.

## Workspace
| Name | ID | Server |
|---|---|---|
| Hadiqa | `50943e6e-a6b8-4204-b698-019366f649a8` | Self hosted on H's MacBook Pro, http://localhost:3000 |

This repo is listed under Settings, Code, Repositories as `https://github.com/hadiqamalik/agent-harness`. Agent Git identity: Runtime host.

## Runtimes
| Runtime | Host | Notes |
|---|---|---|
| Claude (Claude Code) | apps-MacBook-Pro.local | Signed in on the Claude Team plan. Runs only while Docker and the daemon are running |
| Cursor (cursor-agent) | apps-MacBook-Pro.local | Signed in as hadiqa@datumlabs.io. No agent uses it yet |

## Agents
| Agent | Runtime / model | Role file | Status |
|---|---|---|---|
| Mika | Claude / runtime default | `roles/mika-coordinator.md` | Configured. First task passed (HADI-2, README written to a test folder). Not yet pointed at this repo |
| Briefing agent | Claude / runtime default | `roles/briefing-agent.md` | Configured. Loads this repo with `multica repo checkout`. Manual brief posted to Slack on 2026-12-12. Smoke test passed (HADI-4, commit `2bd75a2`) |
| PR Reviewer | Cursor / runtime default | `roles/pr-reviewer.md` | Not created yet |

## Autopilots
| Name | Schedule | Assigned to | Runbook | Status |
|---|---|---|---|---|
| Morning brief | Weekdays 9:00 AM Asia/Karachi | Briefing agent | `runbooks/morning-brief.md` | Not created yet |
