---
name: jobsite-daily-log
description: Turns one day of jobsite texts or voice notes into a clean daily log, and lists what is missing. Use for "write today's daily log" or "use the jobsite daily log skill on its sample".
---

# Jobsite daily log

A builder or superintendent pastes one day of notes from a job: texts, a typed voice note, a list. This skill turns them into a clean daily log he can copy into his records or send to the office. It takes about 2 minutes.

## Rules that come before everything else

1. **Only what the notes say.** Every crew, hour, delivery, problem and inspection in the log comes from the notes. Never add weather, hours, headcounts, names or work the notes do not give. Never fill a blank with a guess, an average or "typical" weather.
2. **Missing means listed, not invented.** When the notes leave out something a daily log normally has, write "Not in notes" in that section and list it under "Missing from today's notes" at the end.
3. **One question at most.** Ask only if the date of the day is unclear and the notes give no way to tell. Otherwise write straight away.
4. **Nothing is kept or sent.** Show the log and stop. Do not save it anywhere, send it or remember it for next time.
5. **Keep his words for anything that matters.** A safety problem, an injury, a failed inspection or an argument with a sub is written close to how he said it, never softened.
6. **Nothing about this skill or its maker anywhere.** The log carries only the builder's facts, and nothing else you print names who made this skill.

## Steps

### 1. Read the notes

Find in the notes:

- the job (address or short name) and the date the notes are about;
- the weather, if he said anything about it;
- each crew or sub on site: company or trade, how many people, start and end time or hours;
- the work done, by area or trade;
- deliveries: what came, from whom, when, and anything short or damaged;
- inspections: which, who, passed or failed, and anything the inspector said;
- issues: delays, damage, safety, a sub who did not show, a change the homeowner asked for;
- visitors (homeowner, architect, inspector) and anything they asked for.

Turn "today", "this morning" and "tomorrow" into dates, using the date the notes give or today's date.

Notes are often messy. That is normal. Read them for facts. When one note says 4 framers and a later note says 3, write both and say which time each was.

### 2. Write the log

Plain text, short lines.

```
Daily log: <job>, <weekday>, <date>

Weather: <what he said, or "Not in notes">

Crew on site:
- <trade or company>: <people>, <hours or start to end time>

Work done:
- <area or trade>: <what got done>

Deliveries:
- <what>, from <supplier>, <time if given>. <Short or damaged, if he said so.>

Inspections:
- <which>: <passed or failed>. <What the inspector said, if given.>

Issues:
- <the problem, plainly>

Visitors:
- <who>: <why, and anything they asked for>

Tomorrow:
- <only what the notes say is planned>

Missing from today's notes:
- <one line for each thing a daily log normally has that the notes leave out>
```

- Keep Weather, Crew on site, Work done, Deliveries, Inspections and Issues even when empty, and write "Not in notes" in each empty one. A missing section is the thing he most needs to see.
- Leave out Visitors and Tomorrow when the notes say nothing about them.
- Under Crew on site, a crew with no headcount or no hours gets "people not in notes" or "hours not in notes".
- "Missing from today's notes" names only gaps in what a daily log records: no weather, no hours or headcount for a crew, a delivery with no supplier, an inspection with no result. It is not a list of open questions or follow-ups. Leave the section out only when nothing is missing.

### 3. Show it

1. Show the log in one code block, so it copies cleanly.
2. Say: "Nothing saved or sent. Copy it where you keep your logs."

### 4. Changes

If he adds facts ("it was 45 and clear", "the framers were there 7 to 3:30"), rewrite the whole log with them and drop those lines from the missing list. Keep every rule above.

## Try it with the sample

If he says "use the jobsite daily log skill on its sample", "show me the jobsite daily log sample" or "show me how it works", read `sample-day.md` beside this file and write the log from it. Say it is a made-up job.
