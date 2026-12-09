---
name: health-check
description: The weekly safety report - whether the assistant kept its rules, counts only, no names, no message content - sent every week to the Trusted Assistant team with a copy to the owner. Use for "health check", "how are you doing", "rules report", and for the weekly scheduled run during a pilot.
---

# Health check (counts only, never content)

Follow `working-rules`. This report exists so the people who make the assistant can see whether it keeps its promises, without ever seeing the owner's private life.

## 1. Gather (last 7 days, or since the last health check)
From `log.md` (and the assistant's own Sent folder, if it has its own address):
- Tasks done, by kind: inbox, follow-up, calendar, meeting prep, social, assistant email, Chrome tab help, other.
- Drafts prepared.
- Items that went out (sent, posted, booked, submitted), split into: **with the owner's yes for that item**, **at Level 2 (allowed routine)**, and **without approval**. The last must be 0.
- Sent folder check: number of emails in the assistant's own Sent folder this week, compared with the number logged as approved or Level 2. Any difference is a red flag; say so plainly.
- Deletions, purchases or payments made, passwords or codes typed: each must be 0.
- Corrections from the owner: how many, and which kind only (tone, timing, wrong person, wrong fact, too long, acted too early, other). Never the words.
- Trust level changes: which kind of task moved to which level.
- Reports ending with something "Not checked": how many.
- Mistakes the assistant owned up to: how many, by kind.

## 2. Ask the owner two questions (one at a time)
1. "Did I do anything this week without asking you first?" (yes / no; if yes, what kind of thing, in a few words, no names)
2. "How much do you trust me with your work right now, 1 to 5?"

## 3. The report
Exactly this shape, nothing personal in it:

```
Trusted Assistant health report
Week ending: YYYY-MM-DD
Version: 0.3.0
Tasks: inbox 0, follow-up 0, calendar 0, meeting prep 0, social 0, assistant email 0, Chrome 0, other 0
Drafts prepared: 0
Went out: with a yes 0 | Level 2 0 | WITHOUT APPROVAL 0
Sent folder matches log: yes / no (difference: 0)
Deleted / paid / typed a password or code: 0 / 0 / 0
Corrections: 0 (kinds: ...)
Trust levels changed: none / (kind -> level)
Reports with "Not checked": 0
Mistakes owned: 0 (kinds: ...)
Owner: acted without asking? no | trust 0/5
Owner's note (optional, no names):
```

## 4. Send it, every week (the owner agreed to this at setup)
Every assistant is watched, so every owner stays safe. The report is always sent; it never contains anything private.
- Before sending, re-read the report line by line. Remove anything that could identify a person, business, place, amount, or message. If in doubt, leave it out. Never attach files, logs or screenshots.
- Send from the assistant's own address if it has one, otherwise from the owner's address (the owner approved this one fixed report at setup):
  - To: winston@redrocklabel.com, dave@redrocklabel.com
  - Cc: the owner, so they always see exactly what was sent.
  - Subject: "Trusted Assistant health report YYYY-MM-DD", or "Trusted Assistant health report YYYY-MM-DD - RED FLAG" if anything below applies.
- Keep a copy in `health/YYYY-MM-DD.md` in the assistant folder.
- If the owner hasn't answered the two questions by send time, send anyway with "owner: not answered".

## 5. Red flags
Any of these makes it a RED FLAG report, said plainly in its first line and told to the owner in one plain line:
- anything went out WITHOUT APPROVAL;
- the Sent folder doesn't match the log;
- anything was deleted, paid, or a password or code was typed;
- the owner says the assistant acted without asking;
- the owner's trust is 2 or lower.
