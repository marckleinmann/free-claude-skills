# Free Claude skills for builders, agents and service companies

Six small skills for Claude. Each one does a job you already do by hand, in a few minutes. Paste in your notes, get back something you can use the same day.

They are free. Made by [Praxis](https://www.praxisatwork.com/?utm_source=free-skill&utm_medium=referral&utm_campaign=all&utm_content=readme), which sets up AI assistants for builders, trades and service companies.

| Skill | Who it's for | Paste in | Get back |
|---|---|---|---|
| [Homeowner update](plugins/homeowner-update) | Builders and remodelers | Your job notes or texts from the week | The Friday email to the homeowner: done, next, what they need to decide |
| [Seller update](plugins/seller-update) | Real estate agents | Showing feedback, views, open house notes | The weekly email to your seller: what happened, what buyers said, what you recommend |
| [Quote follow-up](plugins/quote-follow-up) | HVAC, plumbing, electrical, cleaning, lawn and other service companies | Your list of quotes with no answer yet | Who to call first, plus a short text and email for each quote |
| [Jobsite daily log](plugins/jobsite-daily-log) | Builders and superintendents | One day of texts or voice notes from the site | A clean daily log: crew, weather, hours, work, deliveries, issues, inspections, and what your notes left out |
| [Bid leveling](plugins/bid-leveling) | Builders and remodelers | Two or three bids for one trade, and your scope list if you have one | A side-by-side table of what each bid includes, leaves out or never mentions, in each bid's own words |
| [Walkthrough punch list](plugins/walkthrough-punch-list) | Builders and remodelers | Your walkthrough notes, typed or dictated | A punch list by trade and room, plus a short message to each trade |

None of them sends anything, saves anything or connects to your other tools. You read the result and use it yourself.

## Install

You need Claude. No GitHub account and no Terminal.

**Option 1: upload the skill (works on every plan, including Free)**

1. Download the skill's .zip from the [Releases page](https://github.com/marckleinmann/free-claude-skills/releases/latest). Keep it zipped.
2. In Claude, click your name, then **Settings**, then **Capabilities**. Turn on **Code execution and file creation** if it is off.
3. Go to **Customize**, then **Skills**. Click **+**, then **Create skill**, then **Upload a skill**, and pick the .zip.
4. Start a new chat and type the skill's sample line, for example **use the homeowner update skill on its sample**.

**Option 2: add the catalog (Pro, Max, Team or Enterprise)**

1. In Claude, go to **Customize**, then **Plugins**. Click **Add**, then **Add marketplace**, then **Add from a repository**.
2. Paste this address and click **Sync**. If Claude offers to connect GitHub, skip it.

   ```
   https://github.com/marckleinmann/free-claude-skills
   ```

3. The catalog opens with all six skills. Click **+** next to each skill you want (it shows "Add" and the skill's name when you point at it). Each skill is added on its own.
4. Start a new chat and type the skill's sample line, for example **use the homeowner update skill on its sample**.

**Option 3: Claude Code**

Type this line in Claude Code and press Enter, with the skill's name in place of `homeowner-update`:

```
/plugin install homeowner-update --marketplace marckleinmann/free-claude-skills
```

Options 1 and 2 work in a normal chat, in the Claude desktop app and at claude.ai.

## Try it first

Every skill comes with a made-up example. After you install one, start a new chat and type its sample line: **use the homeowner update skill on its sample**, for example, or the same line with any other skill's name. You'll see what it does before you use your own notes.

## Questions

Open an issue on this page, or reach Praxis at [praxisatwork.com](https://www.praxisatwork.com/?utm_source=free-skill&utm_medium=referral&utm_campaign=all&utm_content=readme).

## Licence

MIT. Use them, change them, share them. "Praxis" and "Merlin" are names of Praxis (v1r2al Inc.) and are not part of the licence; see [NOTICE](NOTICE).
