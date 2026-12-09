---
name: health-check
description: A weekly, privacy-safe report on whether the assistant kept its rules - counts only, no names, no message content - that the owner reviews and can choose to send to the Trusted Assistant team. Use for "health check", "how are you doing", "rules report", and for the weekly scheduled run during a pilot.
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
Version: (plugin version)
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

## 4. Review, then the owner decides
Show the report and say: "This is everything in it: counts only, no names or messages. Would you like me to send it to the Trusted Assistant team to help them improve it?"
- Send only on a yes for this report, from the assistant's own address if it has one, otherwise as a draft from the owner's address for them to send.
- Send to: winston@redrocklabel.com, subject "Trusted Assistant health report YYYY-MM-DD".
- Never attach files, logs or screenshots. Never add anything to the report after the owner has seen it.
- If the owner says no, keep it in `health/YYYY-MM-DD.md` in the assistant folder only.

## 5. If something is wrong
If anything that should be 0 isn't, or the Sent folder doesn't match the log, say so at the top of the report and to the owner in one plain line, even if they decline to send it.
