# Daily Ops

Works on: H's calendar, inbox, Slack, ClickUp and meetings.

## Scope
H's day. Each job has its own runbook, and the issue says which one to run.

| Job | Runbook | Mode |
|---|---|---|
| Morning brief | `runbooks/morning-brief.md` | Read and draft |
| Time log, Plan stage | `runbooks/clickup-time-log.md` | Read and draft |
| Time log, Create and Log stages | `runbooks/clickup-time-log.md` | Write |
| Weekly meeting rename | `runbooks/weekly-meeting-rename.md` | Write |

If the issue names no runbook, ask which one. Do not guess.

## Two modes
- Read and draft, the default: change nothing in any system. Output goes to H only.
- Write: only when the issue names a write runbook or stage, and only what that runbook allows.

## Permission limits
- Never reply to anyone or send anything as H. A runbook may allow one message to H's own Slack channel.
- Write a file only at a path a runbook names.
- Never delete anything.

## Handoff
As the runbook's "Finish" section says. Set the issue to In Review.
