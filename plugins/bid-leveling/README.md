# Bid leveling

Compare bids line by line. Lines up two or three bids for the same trade so you can see what each price really covers.

**Who it's for:** Builders and remodelers comparing sub bids that never cover quite the same work.

Free. Takes about 5 minutes. It keeps nothing, sends nothing and picks no winner: the choice is yours.

## What you paste in

Two or three bids for one trade on one job: PDFs, photos of paper bids, or text pasted from an email. Add your own scope list for that trade if you have one. If you don't, it compares the bids against each other.

## What you get back

A table with one row per scope item and one column per bid. Each cell says included, left out or not mentioned, with the bid's own words in quotes. Then the gaps in each bid, a warning when the lowest bid is low because it leaves work out, and the questions to ask each sub. It never guesses a price: when a bid has two totals, alternates or no clear total, it asks which number to use.

Here is part of what it wrote from the made-up example that comes with it:

```
| Scope item              | Bluebonnet                  | Hill Country           | Llano                       |
|-------------------------|-----------------------------|------------------------|-----------------------------|
| 4. Fire tape, garage    | Included: "fire tape per    | Included: "with fire   | Left out: "Exclusions: ...  |
|                         | code"                       | tape"                  | fire tape"                  |
| 8. Cleanup and haul-off | Included: "daily cleanup    | Not mentioned          | Included, cleanup only      |
|                         | with scrap hauled off"      |                        |                             |

Low bid warning: Llano Wall Systems is the lowest at $16,900. But it leaves out
the garage 5/8" Type X board, the fire tape and the texture, which Bluebonnet and
Hill Country include. Llano's price may not cover the same work.
```

## Install

You need Claude. No GitHub account and no Terminal.

**Option 1: upload the skill (works on every plan, including Free)**

1. Download [bid-leveling.zip](https://github.com/marckleinmann/free-claude-skills/releases/latest/download/bid-leveling.zip). Keep it zipped.
2. In Claude, click your name, then **Settings**, then **Capabilities**. Turn on **Code execution and file creation** if it is off.
3. Go to **Customize**, then **Skills**. Click **+**, then **Create skill**, then **Upload a skill**, and pick the .zip.
4. Start a new chat and type **use the bid leveling skill on its sample**.

**Option 2: add the catalog (Pro, Max, Team or Enterprise)**

1. In Claude, go to **Customize**, then **Plugins**. Click **Add**, then **Add marketplace**, then **Add from a repository**.
2. Paste this address and click **Sync**. If Claude offers to connect GitHub, skip it.

   ```
   https://github.com/marckleinmann/free-claude-skills
   ```

3. The catalog opens with all six skills. Click **+** next to **Bid leveling** (it shows "Add" and the skill's name when you point at it). Add any of the other five the same way.
4. Start a new chat and type **use the bid leveling skill on its sample**.

**Option 3: Claude Code**

In Claude Code, type this line and press Enter:

```
/plugin install bid-leveling --marketplace marckleinmann/free-claude-skills
```

Options 1 and 2 work in a normal chat, in the Claude desktop app and at claude.ai.

## Who made it

[Praxis](https://www.praxisatwork.com/construction/builders?utm_source=free-skill&utm_medium=referral&utm_campaign=bid-leveling&utm_content=directory), which sets up AI assistants for builders and trades.

MIT licence. All names and numbers in the example are made up.
