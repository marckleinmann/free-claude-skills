# Seller update

Turns your week of showing feedback into the weekly update email to your seller.

**Who it's for:** Real estate agents with a listing on the market and a seller waiting for news.

Free. Takes about 5 minutes a week. It never sends anything: you read the draft and send it yourself.

## What you paste in

Showing feedback from buyer agents, portal views and saves, open house notes, any offer, and what you want to recommend.

## What you get back

A calm, honest email: the week in two sentences, the numbers, what buyers said grouped by topic with counts, your recommendation, and what you need from the seller by when. It describes buyers only by what they said about the house, never by who they are, and tells you if it left something out for that reason.

Here is part of what it wrote from the made-up example that comes with it:

```
Subject: 412 Larkspur Lane update, week of Nov 23

Hi Tom and Linda,

We had 6 showings and an open house this week. Price and the roof came up as concerns, the yard and kitchen got praise, and the first buyers came back for a second showing, though there is no offer yet.

What buyers said:
- Price is high (2 of 5)
- Liked the kitchen (2 of 5)
- Concerned about the roof age, 2009 (1 of 5), and two people at the open house asked about it

What I recommend:
- Lower the price to $449,900 before the weekend, so the home shows up in searches under $450,000

Need from you:
- Your answer on the price by Thursday, Dec 3

Maya
```

## Install

You need Claude. No GitHub account and no Terminal.

**Option 1: upload the skill (works on every plan, including Free)**

1. Download [seller-update.zip](https://github.com/marckleinmann/free-claude-skills/releases/latest/download/seller-update.zip). Keep it zipped.
2. In Claude, click your name, then **Settings**, then **Capabilities**. Turn on **Code execution and file creation** if it is off.
3. Go to **Customize**, then **Skills**. Click **+**, then **Create skill**, then **Upload a skill**, and pick the .zip.
4. Start a new chat and type **use the seller update skill on its sample**.

**Option 2: add the catalog (Pro, Max, Team or Enterprise)**

1. In Claude, go to **Customize**, then **Plugins**. Click **Add**, then **Add marketplace**, then **Add from a repository**.
2. Paste this address and click **Sync**. If Claude offers to connect GitHub, skip it.

   ```
   https://github.com/marckleinmann/free-claude-skills
   ```

3. The catalog opens with all six skills. Click **+** next to **Seller update** (it shows "Add" and the skill's name when you point at it). Add any of the other five the same way.
4. Start a new chat and type **use the seller update skill on its sample**.

**Option 3: Claude Code**

In Claude Code, type this line and press Enter:

```
/plugin install seller-update --marketplace marckleinmann/free-claude-skills
```

Options 1 and 2 work in a normal chat, in the Claude desktop app and at claude.ai.

## Who made it

[Praxis](https://www.praxisatwork.com/real-estate?utm_source=free-skill&utm_medium=referral&utm_campaign=seller-update&utm_content=directory). Praxis sets up AI assistants for real estate agent teams, starting with following up every lead.

MIT licence. All names and numbers in the example are made up.
