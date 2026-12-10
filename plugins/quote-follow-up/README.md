# Quote follow-up

Sorts your unanswered quotes into who to call first, and writes a short text and email for each.

**Who it's for:** HVAC, plumbing, electrical, roofing, cleaning, lawn care and other home service companies that send quotes and wait.

Free. Takes about 5 minutes a week. It never sends anything: you read the draft and send it yourself.

## What you paste in

Your open quotes: customer, job, amount, the date it went out, and any note (asked about financing, comparing with another company). A paste from your quoting app or a spreadsheet is fine.

## What you get back

A call-first list (call today, text this week, last try), then one text and one email per quote, ready to copy. No fake urgency and no made-up discounts.

Here is part of what it wrote from the made-up example that comes with it:

| Group | Customer | Job | Amount | Days waiting |
|---|---|---|---|---|
| Call today | Carla Mendez | Replace 3-ton AC and coil | $8,950 | 7 |
| Call today | Hassan Ali | Furnace replacement | $5,400 | 11 |
| Text this week | Greg Thornton | Ductwork repair | $1,850 | 6 |
| Last try | Nina Park | Tankless water heater | $4,200 | 40 |

Text to Carla:
Hi Carla, it's Jess from Northside Comfort. You asked about financing on the AC and coil quote, so is there a good time today for a quick call?

## Install

You need Claude. No GitHub account and no Terminal.

**Option 1: upload the skill (works on every plan, including Free)**

1. Download [quote-follow-up.zip](https://github.com/marckleinmann/free-claude-skills/releases/latest/download/quote-follow-up.zip). Keep it zipped.
2. In Claude, click your name, then **Settings**, then **Capabilities**. Turn on **Code execution and file creation** if it is off.
3. Go to **Customize**, then **Skills**. Click **+**, then **Create skill**, then **Upload a skill**, and pick the .zip.
4. Start a new chat and type **use the quote follow-up skill on its sample**.

**Option 2: add the catalog (Pro, Max, Team or Enterprise)**

1. In Claude, go to **Customize**, then **Plugins**. Click **Add**, then **Add marketplace**, then **Add from a repository**.
2. Paste this address and click **Sync**. If Claude offers to connect GitHub, skip it.

   ```
   https://github.com/marckleinmann/free-claude-skills
   ```

3. The catalog opens with all six skills. Click **+** next to **Quote follow up** (it shows "Add" and the skill's name when you point at it). Add any of the other five the same way.
4. Start a new chat and type **use the quote follow-up skill on its sample**.

**Option 3: Claude Code**

In Claude Code, type this line and press Enter:

```
/plugin install quote-follow-up --marketplace marckleinmann/free-claude-skills
```

Options 1 and 2 work in a normal chat, in the Claude desktop app and at claude.ai.

## Who made it

[Praxis](https://www.praxisatwork.com/service-companies?utm_source=free-skill&utm_medium=referral&utm_campaign=quote-follow-up&utm_content=directory). Praxis sets up AI assistants for service companies, so quotes go out the same day.

MIT licence. All names and numbers in the example are made up.
