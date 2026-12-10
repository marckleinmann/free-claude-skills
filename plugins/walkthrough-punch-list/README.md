# Walkthrough punch list

Turns your walkthrough notes into a punch list by trade and room, plus a short message to each trade.

**Who it's for:** Builders and remodelers walking a job before closeout, alone or with the homeowner.

Free. Takes about 5 minutes. It keeps nothing and sends nothing: you fill in the names and send each message yourself.

## What you paste in

Your notes from the walkthrough, typed or dictated as you walked, however they came out.

## What you get back

A punch list grouped by trade, then by room, with a box to check off on every item. It counts the items in your notes and on the list, so nothing gets lost. When it has to guess which trade fixes something, it says so. Then one short, friendly message per trade with that trade's items, and a blank for the sub's name.

Here is part of what it wrote from the made-up example that comes with it:

```
ELECTRICAL
Kitchen
[ ] Under-cabinet light on the right side of the sink doesn't come on
Addition
[ ] Outlet cover missing next to the TV wall
Hall
[ ] Light switch is crooked

Items in your notes: 19. Items on this list: 19.
```

```
Hi [drywall sub's name], walked the Patel job at 1180 Juniper Bend on Jan 29. A few drywall items to finish:

- Addition: two nail pops on the ceiling by the window
- Garage: fire tape at the ceiling, one corner isn't finished

Can you let me know when you can get these done?

Dan
```

## Install

You need Claude. No GitHub account and no Terminal.

**Option 1: upload the skill (works on every plan, including Free)**

1. Download [walkthrough-punch-list.zip](https://github.com/marckleinmann/free-claude-skills/releases/latest/download/walkthrough-punch-list.zip). Keep it zipped.
2. In Claude, click your name, then **Settings**, then **Capabilities**. Turn on **Code execution and file creation** if it is off.
3. Go to **Customize**, then **Skills**. Click **+**, then **Create skill**, then **Upload a skill**, and pick the .zip.
4. Start a new chat and type **use the walkthrough punch list skill on its sample**.

**Option 2: add the catalog (Pro, Max, Team or Enterprise)**

1. In Claude, go to **Customize**, then **Plugins**. Click **Add**, then **Add marketplace**, then **Add from a repository**.
2. Paste this address and click **Sync**. If Claude offers to connect GitHub, skip it.

   ```
   https://github.com/marckleinmann/free-claude-skills
   ```

3. The catalog opens with all six skills. Click **+** next to **Walkthrough punch list** (it shows "Add" and the skill's name when you point at it). Add any of the other five the same way.
4. Start a new chat and type **use the walkthrough punch list skill on its sample**.

**Option 3: Claude Code**

In Claude Code, type this line and press Enter:

```
/plugin install walkthrough-punch-list --marketplace marckleinmann/free-claude-skills
```

Options 1 and 2 work in a normal chat, in the Claude desktop app and at claude.ai.

## Who made it

[Praxis](https://www.praxisatwork.com/construction/builders?utm_source=free-skill&utm_medium=referral&utm_campaign=walkthrough-punch-list&utm_content=directory), which sets up AI assistants for builders and trades.

MIT licence. All names and numbers in the example are made up.
