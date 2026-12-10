# Jobsite daily log

Turns one day of texts or voice notes from the job into a clean daily log.

**Who it's for:** Builders, remodelers and superintendents who keep a daily log, or mean to and fall behind.

Free. Takes about 2 minutes a day. It keeps nothing and sends nothing: you copy the log where you keep your records.

## What you paste in

Whatever you wrote down that day: texts to yourself, a voice note typed out, a list. Who was on site and when, what got done, deliveries, inspections, problems, visitors.

## What you get back

A daily log with the same sections every day: weather, crew on site with headcount and hours, work done, deliveries, inspections, issues, visitors and tomorrow. It uses only what you gave it. When your notes leave something out, like the weather or a crew's hours, it says "Not in notes" and lists it at the end, so you can fill it in before the day is gone. It never guesses.

Here is part of what it wrote from the made-up example that comes with it:

```
Daily log: Patel kitchen remodel and back addition, 1180 Juniper Bend, Tuesday, November 24, 2026

Weather: Not in notes

Crew on site:
- Lone Star Electric: 2 people, 7:10 to 3:45
- Ruiz Framing: 4 people, 7:30 to 2:30
- Rio Plumbing: 1 person, from 9:00, end time not in notes

Inspections:
- City electrical, kitchen and addition rough-in: PASSED. Inspector said label the subpanel before final.

Missing from today's notes:
- Weather
- End time for Rio Plumbing
```

## Install

You need Claude. No GitHub account and no Terminal.

**Option 1: upload the skill (works on every plan, including Free)**

1. Download [jobsite-daily-log.zip](https://github.com/marckleinmann/free-claude-skills/releases/latest/download/jobsite-daily-log.zip). Keep it zipped.
2. In Claude, click your name, then **Settings**, then **Capabilities**. Turn on **Code execution and file creation** if it is off.
3. Go to **Customize**, then **Skills**. Click **+**, then **Create skill**, then **Upload a skill**, and pick the .zip.
4. Start a new chat and type **use the jobsite daily log skill on its sample**.

**Option 2: add the catalog (Pro, Max, Team or Enterprise)**

1. In Claude, go to **Customize**, then **Plugins**. Click **Add**, then **Add marketplace**, then **Add from a repository**.
2. Paste this address and click **Sync**. If Claude offers to connect GitHub, skip it.

   ```
   https://github.com/marckleinmann/free-claude-skills
   ```

3. The catalog opens with all six skills. Click **+** next to **Jobsite daily log** (it shows "Add" and the skill's name when you point at it). Add any of the other five the same way.
4. Start a new chat and type **use the jobsite daily log skill on its sample**.

**Option 3: Claude Code**

In Claude Code, type this line and press Enter:

```
/plugin install jobsite-daily-log --marketplace marckleinmann/free-claude-skills
```

Options 1 and 2 work in a normal chat, in the Claude desktop app and at claude.ai.

## Who made it

[Praxis](https://www.praxisatwork.com/construction/builders?utm_source=free-skill&utm_medium=referral&utm_campaign=jobsite-daily-log&utm_content=directory), which sets up AI assistants for builders and trades.

MIT licence. All names and numbers in the example are made up.
