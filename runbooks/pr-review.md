# PR review runbook

Input, on a Multica issue: a pull request link, a branch or commit link, or a Slack link to the message that holds one.
A Slack link: open the thread and take the first GitHub link. If Slack is not reachable or there is no link, ask for the address on the issue and stop.

## Steps
1. Look up the project in `registry/projects.md`. Not listed: stop and say so.
2. Fetch the repo and the branch with `multica repo checkout`. If it says the repo is not configured, clone it read only with the account the entry gives, and say in your comment that you did.
3. Read the description and existing comments, then the full diff.
4. Read around the change: every model the changed files reference, and every model that reads them.
5. Work through the checklist.
6. Write the review in the format below as a comment on the issue.

Do not run anything against a warehouse. Do not compile or run the project unless the project entry allows it.

## Checklist
Logic
- Grain and joins: can the change duplicate or drop rows?
- Tests: does new logic have a test, and do existing tests still test the right columns?
- Downstream: which models and dashboards read what changed, and do they still hold?
- Numbers: do totals tie back to a source or to the previous version?

Safety and cost
- Personal data: new or exposed PII columns, hashing, deletion rules.
- Full refresh and backfill: incremental logic, materialization changes, what a rerun would do.
- Cost and speed: full scans, missing partition filters, heavy joins.
- Secrets: no keys, tokens or passwords in the diff.

## Format
Line 1, the verdict: Approve, Approve with changes, or Do not approve.

Then findings, most serious first, each tagged Blocker, Should fix or Minor.
Each finding: file and line, what is wrong, what to change. Two or three sentences.

Last, "Not checked": anything on the checklist that could not be verified, and why.

Write plain sentences. Say nothing you cannot point to in the diff or the repo.

## Example finding
Blocker. `models/marts/daily_totals.yml` line 42. `total_orders` is now `orders_web + orders_partner`, but the `columns_sum_to` test still lists only `orders_web`. Any day with a partner order will fail. Add `orders_partner` to `parts`.

## Posting a comment
Only on a project whose entry allows comments, and only after H writes "post" on the issue. Post the approved text exactly, under that project's Git identity.
