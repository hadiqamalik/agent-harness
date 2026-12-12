# PR requests sweep

Finds pull requests waiting on H's review. Needs Slack, so it runs on an agent that has Slack connected.

## Steps
1. Read the Slack channels listed per project in `registry/projects.md`, plus H's DMs, for the last 3 days.
2. Collect every message that asks H to review or approve a pull request and has no reply or green tick from her.
3. Post one comment on the issue: one line per request with the pull request link, the project, who asked and when.

Do not review anything here. H picks one and hands it to the PR Reviewer.

## Reply draft
After a review, if H asks for a reply: save it as a Slack draft in the thread where the request was made. Never send it.
