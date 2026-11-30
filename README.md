# Free Claude skills for builders, agents and service companies

Three small skills for Claude. Each one does a weekly job you already do by hand, in about 5 minutes. Paste in your notes, get back something you can send the same day.

They are free. Made by [Praxis](https://www.praxisatwork.com?utm_source=github&utm_medium=free-skill&utm_campaign=readme), which sets up AI assistants for builders, trades and service companies.

| Skill | Who it's for | Paste in | Get back |
|---|---|---|---|
| [Homeowner update](plugins/homeowner-update) | Builders and remodelers | Your job notes or texts from the week | The Friday email to the homeowner: done, next, what they need to decide |
| [Seller update](plugins/seller-update) | Real estate agents | Showing feedback, views, open house notes | The weekly email to your seller: what happened, what buyers said, what you recommend |
| [Quote follow-up](plugins/quote-follow-up) | HVAC, plumbing, electrical, cleaning, lawn and other service companies | Your list of quotes with no answer yet | Who to call first, plus a short text and email for each quote |

None of them sends anything. You read the draft and send it yourself.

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

3. The catalog opens with all three skills. Click **+** next to each skill you want (it shows "Add" and the skill's name when you point at it). Each skill is added on its own.
4. Start a new chat and type the skill's sample line, for example **use the homeowner update skill on its sample**.

Both work in a normal chat, in the Claude desktop app and at claude.ai.

## Try it first

Every skill comes with a made-up example. After you install one, start a new chat and type its sample line: **use the homeowner update skill on its sample**, **use the seller update skill on its sample** or **use the quote follow-up skill on its sample**. You'll see what it does before you use your own notes.

## Questions

Open an issue on this page, or reach Praxis at [praxisatwork.com](https://www.praxisatwork.com?utm_source=github&utm_medium=free-skill&utm_campaign=readme).

## Licence

MIT. Use them, change them, share them. "Praxis" and "Merlin" are names of Praxis (v1r2al Inc.) and are not part of the licence; see [NOTICE](NOTICE).
