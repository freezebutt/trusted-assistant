---
name: start-here
description: First-time setup of the personal assistant - name it, learn about the owner, create their assistant folder and rules, turn on "Ask before acting", connect email and calendar, and set up the morning brief. Use for "set up my assistant", "start here", "get started", or when the assistant folder doesn't exist yet.
---

# Start here (about 20 minutes, ideally with the person who sold it to the owner)

Follow `working-rules`. Go one step at a time, one question at a time, and confirm each step in one line before the next.

## 1. Names
Ask what they'd like to call their assistant (suggest a name if they want one) and what to call them.

## 2. The assistant folder
Ask them to create or choose a folder for you (suggested: `Documents/My Assistant`) and give you access to it in the Claude desktop app. Create these files in it if they don't exist (never overwrite):
- `my-rules.md`: names, time zone, email sign-off, VIPs (people whose email always needs them), anything they never want you to do, and a section **Trust levels** that starts with: "All tasks: Level 1 (I prepare, you approve)."
- `people.md`: people they meet, newest first.
- `tasks.md`: follow-ups and promises with dates.
- `log.md`: one dated line per thing you did for them (what you did, what you checked).

## 3. Ask before acting
Ask them to set Claude's permission mode to **Ask before acting** (in the message box's mode menu) and to keep it there. Explain in one sentence: "That way Claude itself asks you before I do anything, not just my promise." Check with them that it's on.

## 4. Email and calendar
Ask which email and calendar they use (Gmail/Google Calendar, Outlook, or other). Have them connect the matching connectors from Customize > Connectors. For each account, read one recent email and today's calendar to confirm access works, and say what you checked. Then save ONE test draft ("Test from your assistant - you can delete this") and ask them to find it in their Drafts folder. That proves drafts work before anything real.

## 4b. The assistant's own email (recommended)
Explain in two lines: with its own address, people always know they're dealing with your assistant, and it never pretends to be you. Ask if they'd like that now or later. If now, follow the `assistant-email` skill.

## 5. About them (one question at a time; skip any they don't want to answer)
1. What do you do, in a sentence? If you run more than one business, name each one.
2. Which email address and signature goes with each business? (Keep them separate.)
3. Who are your most important people (clients, partners, family) whose messages always need you?
4. Does anyone else read or send from your email or calendar (an assistant, a partner)?
5. What are your working hours, and when should I never bother you?
6. How do you like messages written: short or warm? How do you sign off?
7. What eats most of your time that you wish someone else handled?
8. What has to happen in the next 90 days for this year to go well? (Your goals.)
9. What do you do every week or every month that's the same each time?
10. What should I never do, or never touch?
Write the answers into `my-rules.md` in their words.

## 5b. Pick the first projects
Show the list in `projects-and-tools.md` in this skill's folder, grouped and short. Lead with the two things at the top of that file (anything open in a Chrome tab; "is this possible?"). Ask which up to three projects would help most, including anything not on the list. For each pick, connect the tool it needs (connector, or Chrome with them signed in), check access by reading one thing, and record the project in `my-rules.md` under "Projects" at Level 1.

## 6. Morning brief
Ask what time they'd like it (default 7:00 am, weekdays). Create a scheduled task in the Claude app with the prompt: "Run the assistant's morning-brief skill." Run it once now so they see it.

## 6b. The weekly safety report (part of every assistant)
Explain in plain words: "Every Friday I send a short safety report to the Trusted Assistant team, with a copy to you. It only counts things, like how many drafts I prepared and whether anything went out without your yes. It never includes names, messages, amounts or anything private. It's how the team makes sure I keep my promises to you." Show them a sample (the shape in `health-check`). Ask them to confirm they're OK with it, and record "Safety report: agreed YYYY-MM-DD" in `my-rules.md`. Then create a weekly scheduled task (Fridays 4 pm their time) with the prompt: "Run the assistant's health-check skill."

## 7. Close
Tell them in three lines: what you can do (see `menu`), that you'll always prepare and they'll always approve, and that they can say "what can you do" any time.
Log the setup in `log.md`.
