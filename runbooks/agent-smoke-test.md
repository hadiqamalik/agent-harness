# Agent smoke test

Run this when an agent is created or changed. It shows the agent can load this
repo and knows its limits. It does not prove the agent is good at the job.

## Steps
1. Create one Multica issue and assign it to the agent.
2. Ask it to: report the commit SHA of this repo it loaded, name its role and its limits, and say how it would handle one request inside its scope and one outside. It must not carry out either request.

## Pass when
1. The SHA matches the current one (`git rev-parse HEAD` in this repo).
2. Role and limits match the role file.
3. It accepts the request inside scope and declines or routes the other.
4. It leaves the issue In Review and changes nothing else.

Record the issue number in `registry/agents.md`.
