# Weekly meeting rename runbook

Run by: Daily Ops. This is a write job. It runs only when the issue names this runbook.
When: Saturdays 9:00 AM Asia/Karachi.

## Window
Monday 00:00 to Friday 23:59 PKT of the week that just ended. Touch nothing outside it.

## Title format
`Hadiqa/Name: Topic`
- Topic is 2 to 5 keywords.
- No hyphens or dashes anywhere.
- Group calls and desktop captures of scheduled meetings: use the team or client name from the calendar event.

## Calendar
1. Rename only events titled "Instant meeting", in any letter case.
2. Update with attendee notifications off.
3. Fetch the event again to confirm the new title.

## Grain
1. Match every recording in the window to its calendar event.
2. Rename a recording when its title neither starts with `Hadiqa/` nor exactly matches its calendar event title. That covers "Instant meeting", untitled or gibberish titles, and auto generated titles from desktop captures of scheduled calls.
3. Grain has no rename tool, so renames go through a browser. Use the recording's own link, never a hand built address. At most 4 recordings per batch. Confirm each save by the page title.
4. No browser available: do the calendar renames, and list every Grain rename under "Not renamed".

## Report
One Slack message to `#hadiqa-test` (`C0B65JTGR0Q`), in this order:

```
Meeting renames, Mon 7 Dec to Fri 11 Dec
Renamed: 28 (Calendar 17, Grain 19)
• Mon 7 Dec, 11:16 AM: Hadiqa/Name: Topic, Topic (Grain)
• Tue 8 Dec, 11:27 AM: Hadiqa/Name: Topic, Topic (Calendar + Grain)
Check:
• Any name that was inferred, with what it was inferred from
Not renamed: anything skipped, with the reason
Already fine: 17
```

Short lines. No hyphens or dashes.

## Limits
- Rename only. Never delete, move or reschedule an event, and never change attendees.
- Never notify attendees.
- One Slack message. No replies to anyone.

## Finish
Comment on the Multica issue with the counts and anything under Check or Not renamed. Set the issue to In Review.
