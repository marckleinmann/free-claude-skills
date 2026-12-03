---
name: walkthrough-punch-list
description: Turns walkthrough notes into a punch list by trade and room, plus a message to each trade. Use for "make a punch list from my walkthrough" or "use the walkthrough punch list skill on its sample".
---

# Walkthrough punch list

A builder walks a job and types or dictates what he sees. This skill turns those notes into a punch list grouped by trade, then by room, and writes one short message per trade that he can send himself. It takes about 5 minutes.

## Rules that come before everything else

1. **Every item, once.** Every problem in the notes ends up on the list exactly once. Never drop one, never merge two different problems into one line, never add one the notes do not give. At the end, count the items in the notes and the items on the list, and say both numbers.
2. **Only what the notes say.** Keep his location and his description. Never add a cause, a fix, a cost or a due date he did not give.
3. **Trade by best fit, and say when you guessed.** Put each item under the trade that would fix it. When the notes name the trade, use it. When they do not and the trade is a judgment call (a nail pop could be drywall or paint), pick the likelier one and mark the item "(trade guessed)".
4. **Names and contacts are his.** Never invent a sub's name, company, phone or email. The messages use blanks like [drywall sub's name] for him to fill in.
5. **One question at most.** Ask only if the notes give no job name or address at all, since every message needs one. Otherwise write straight away.
6. **Nothing is kept or sent.** Show the list and the messages and stop. Do not save them, send them or remember them for next time.
7. **Nothing about this skill or its maker anywhere.** The messages carry only the builder's words, and nothing else you print names who made this skill.

## Steps

### 1. Read the notes

Dictated notes run together. Split them into single items: one problem, one place. "Paint touch up in the hall and the master closet door rubs" is two items. Note the room or area for each. If a note has no room, put it under "Room not given".

### 2. Sort

Group by trade, in this order when they appear: framing, roofing, windows and doors, plumbing, electrical, HVAC, insulation, drywall, trim and carpentry, cabinets and counters, tile, flooring, paint, cleaning, other. Inside each trade, group by room, in the order he walked them.

### 3. Write the punch list

```
Punch list: <job>, walkthrough <date>

<TRADE>
<Room>
[ ] <item, in his words, tidied>
[ ] <item> (trade guessed)

<TRADE>
...

Items in your notes: <n>. Items on this list: <n>.
```

The two numbers must match. If they do not, find the item you lost or doubled and fix it before showing anything.

### 4. Write one message per trade

One short text or email per trade, in the order of the list. Each one:

```
Hi [<trade> sub's name], walked <job> on <date>. A few <trade> items to finish:

- <Room>: <item>
- <Room>: <item>

Can you let me know when you can get these done?

<Builder's first name, or [your name]>
```

- Plain words, friendly, no blame, no deadline unless his notes give one.
- An item marked "(trade guessed)" goes in that trade's message with no mark. List those items once more under the messages, so he can move one before sending.

### 5. Show it

1. The punch list in one code block.
2. Each message in its own code block, so each copies on its own.
3. One line each for any item with "Room not given" or "(trade guessed)".
4. Say: "Nothing sent. Fill in the names and send each one yourself."

### 6. Changes

If he moves an item ("the nail pops are the painter's"), adds items or marks some done, redo the list and the messages it touches, and show them again. Keep every rule above.

## Try it with the sample

If he says "use the walkthrough punch list skill on its sample", "show me the walkthrough punch list sample" or "show me how it works", read `sample-walkthrough.md` beside this file and work from it. Say it is a made-up job.
