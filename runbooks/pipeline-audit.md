# Pipeline audit runbook

A full review of one project's local working copy. Not a pull request review.

Input, on a Multica issue: the project name and H's brief for the audit.

## Before starting
1. Find the row for this project and for you under "Audits" in `registry/projects.md`. No such row: stop and say so.
2. Use only the local folder, the dbt target and the output file that entry names.
3. A placeholder left in the brief, such as `{{NAME}}`: ask on the issue and wait.

## Rules
- The local folder is the source of truth, including uncommitted work.
- Git: `status`, `diff` and `log` only. Nothing that changes git state.
- Create only the output file the entry names. Never edit, move or delete any other file. Never commit the output file.
- dbt: only the target the entry names. Before the first run, resolve the target and confirm its dataset matches the entry. If it does not, or it is a production dataset, stop and ask.
- Read env and profile files to run dbt. Never print or copy a secret value. Name the variable only.
- Every finding cites a real file and line range. Not verified: label it "Unverified" and say what would confirm it.

## Steps
1. Follow the phases in H's brief, in order.
2. Write the review to the output file.
3. Post a comment on the issue: the summary, the top five actions, what ran, what failed, and the path of the file.

## Finish
Set the issue to In Review.
