# Ad hoc ClickUp ticket runbook

Run by: Jarvis. A write job. Runs when H asks for a ticket in plain words.

## Steps
1. From H's message take: what the work is, which project, and any due date or estimate she gave.
2. Check for an open ticket covering the same work. If one exists, show it and ask before creating another.
3. Pick the list from "ClickUp lists" in `registry/projects.md`. Not clear which: ask.
4. Create the ticket, assigned to H.

## The ticket
- Title: a prefix, then a short plain description. Prefix is one of `[etl]` `[dashboard]` `[fix]` `[optimize]` `[validation]` `[reverse-etl]` `[deliverables]` `[prod]` `[research]` `[admin]` `[ops]`.
- Description: what needs doing and what done looks like, from H's words. Do not add scope she did not mention.
- No hyphens, dashes or emojis in the title or description, apart from the prefix.
- Use the list's real statuses and existing tags.

## Limits
- One ticket per request unless H asks for more.
- Never edit, close or delete an existing ticket.
- Never assign a ticket to anyone but H unless she names the person.

## Finish
Reply with the ticket link, its list and its title.
