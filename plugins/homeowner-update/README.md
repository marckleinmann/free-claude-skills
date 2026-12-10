# Homeowner update

Turns your week of job notes into the Friday update email to the homeowner.

**Who it's for:** Builders, remodelers and general contractors who send the homeowner a weekly update, or mean to.

Free. Takes about 5 minutes a week. It never sends anything: you read the draft and send it yourself.

## What you paste in

Your notes from the week, however messy: texts to yourself, a voice note typed out, a list. Who the homeowner is, what got done, what's next, what they need to pick.

## What you get back

A short plain email: the headline (a delay goes first, said plainly), done this week, next week with days, what the homeowner must decide and by when. Plus a list of anything it was unsure about, so you can check it.

Here is part of what it wrote from the made-up example that comes with it:

```
Subject: Kitchen and addition update, week of Nov 16

Hi Priya and Sam,

The addition passed framing inspection on Monday. One delay: the supplier says the addition windows are a week late, now Monday, Dec 14 instead of Dec 7. Drywall in the addition waits for the windows.

Done this week:
- Framing inspection on the addition passed (Monday)
- Rough plumbing for the island sink (Tuesday)
- Electrical rough-in in the kitchen (finished Thursday)

Next week:
- Tuesday, Nov 24: electrical inspection
- Wednesday, Nov 25: insulation crew is booked, if electrical passes

Need from you:
- Pick the backsplash tile by Wednesday, Dec 9, so the tile installer can order it

Dan
```

## Install

You need Claude. No GitHub account and no Terminal.

**Option 1: upload the skill (works on every plan, including Free)**

1. Download [homeowner-update.zip](https://github.com/marckleinmann/free-claude-skills/releases/latest/download/homeowner-update.zip). Keep it zipped.
2. In Claude, click your name, then **Settings**, then **Capabilities**. Turn on **Code execution and file creation** if it is off.
3. Go to **Customize**, then **Skills**. Click **+**, then **Create skill**, then **Upload a skill**, and pick the .zip.
4. Start a new chat and type **use the homeowner update skill on its sample**.

**Option 2: add the catalog (Pro, Max, Team or Enterprise)**

1. In Claude, go to **Customize**, then **Plugins**. Click **Add**, then **Add marketplace**, then **Add from a repository**.
2. Paste this address and click **Sync**. If Claude offers to connect GitHub, skip it.

   ```
   https://github.com/marckleinmann/free-claude-skills
   ```

3. The catalog opens with all six skills. Click **+** next to **Homeowner update** (it shows "Add" and the skill's name when you point at it). Add any of the other five the same way.
4. Start a new chat and type **use the homeowner update skill on its sample**.

**Option 3: Claude Code**

In Claude Code, type this line and press Enter:

```
/plugin install homeowner-update --marketplace marckleinmann/free-claude-skills
```

Options 1 and 2 work in a normal chat, in the Claude desktop app and at claude.ai.

## Who made it

[Praxis](https://www.praxisatwork.com/construction/builders?utm_source=free-skill&utm_medium=referral&utm_campaign=homeowner-update&utm_content=directory). Praxis builds Merlin for Construction, which keeps the daily logs and schedule an update like this comes from, and handles takeoffs, bid packages, budgets and bills.

MIT licence. All names and numbers in the example are made up.
