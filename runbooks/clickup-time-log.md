# ClickUp time log runbook

Run by: Daily Ops. Three stages. The issue says which stage to run.
Timezone: Asia/Karachi.

Status legend: 📝 planned, not in ClickUp · 🕓 in ClickUp, no time logged · ✅ in ClickUp, time logged

## Rules for every stage
- Existing ClickUp tasks and time entries are protected. Add around them. Never edit or delete one.
- Only log time there is a record for. Never pad a day to reach the target.
- One time entry per task per day. Several sessions on the same task in one day are added together into a single entry.
- Place entries between 11:00 and 20:00. No overlaps, including with entries already logged.
- Target 8 hours a day. Hard ceiling 9 hours a day.
- If a task is still open from earlier, log against it. Do not create a duplicate.

## Balancing a long day
When the records show more than 9 hours on one day:
1. Keep 9 hours on that day.
2. Move the rest to the working day before or after, whichever has fewer hours. Stay inside the same week when possible.
3. Move whole tasks first. Split a task's hours only if no whole task fits.
4. In the draft, mark every moved row "moved from <day>". Totals for the week must not change.
5. If the week cannot hold the hours at 9 a day, stop and show H the overflow. Never drop hours silently.

Weekend work follows the same rule: move it to the nearest weekday with room, marked "moved from Sat" or "moved from Sun".

## Stage 1, Plan (read and draft)
1. Week: the one the issue names. No week named: the current one.
2. Take a snapshot of what is already in ClickUp for the week: H's tasks and her time entries. This is the protected set.
3. Collect what H did:
   - Calendar events she attended. Skip declined events and breaks.
   - Grain recordings. Read notes first, the transcript only if notes are too thin.
   - Slack messages she sent: updates, deliverables shared, requests answered.
   - Git commits by H in the local repos under `/Users/app/Documents`. Fetch first. Separate her own work from pull requests she only reviewed.
   - ClickUp tasks assigned to her that changed in the week.
4. Merge records about the same piece of work into one task. One task per deliverable, not per message or commit.
5. For each task decide: already covered by the snapshot, time to add to an existing task, or a new task.
6. Build the rows, apply the rules above, then balance.
7. Label each row's hours "calendar" (an exact meeting block) or "estimated" (framed by commits, messages or edits), and give the basis for estimates.
8. Write the weekly file and post the summary and the daily totals on the issue.

Plan changes nothing in ClickUp.

## Stage 2, Create (write)
Only rows H approved on the issue.
- List: as given under "ClickUp lists" in `registry/projects.md`. Not clear which list: ask.
- Title prefix, one of: `[etl]` `[dashboard]` `[fix]` `[optimize]` `[validation]` `[reverse-etl]` `[deliverables]` `[prod]` `[research]` `[admin]` `[ops]`.
- No hyphens, dashes or emojis in a title or description, apart from the prefix.
- Use the list's real statuses and existing tags. A new tag needs H's approval first.

## Stage 3, Log (write)
Only rows H approved on the issue. Order per task: create the task if missing, add the time entry, then set the time estimate and assignee.
- Time entry: date, start time, duration, one line on what was done that day.
- Then mark the row ✅ in the file.

## The weekly file
Path: `/Users/app/Documents/claude-hub/clickup/timesheets/YYYY-MM-DD-weekly-time-log.md`, using Monday's date.

Plain Markdown, no HTML:
1. Title and week range.
2. Summary table: Day, Date, Est., Actual, Target, Filled %, Status. One row per day and a week total.
3. One table per day: Project, Task, Time, Est., Actual, Basis, Status.
4. Daily totals: already logged, new, total against 8 hours, and any hours moved in or out.
5. Open items.

If the file exists, add rows and update totals. Never change or remove an existing row. Do not commit or push. H does that.

## Finish
Comment on the issue: stage run, source coverage (one line per source, or its error), hours per day, hours moved, and the file path. Set the issue to In Review.
