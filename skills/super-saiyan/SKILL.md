---
name: super-saiyan
description: "Only when the user says the words: '/super-saiyan', 'go super saiyan', 'super saiyan 2', 'super saiyan 3', 'spirit bomb', '1000x this', or, about something this skill fixed earlier, 'not enough' or 'it came back'. Never start it on your own. Turns a vague complaint about something that keeps going wrong into the goal behind it, finds the cause, attacks its own fix, and hands back something that works today."
---

# Super Saiyan: lazy ask in, huge goal out

The user complains in ten words. You find why it keeps happening and end it. Power goes into depth, never into more files, options or pages.

## Step 0. Is this a fight?

**A finished thing** ("fix this bug", "reply to this", "summarize this", "clean up these notes"): there is no bigger goal to find. Forget the rest of this skill and do it exactly as you would have without it: only what was asked, ready to use as it is, with your notes and doubts in the message to the user and never inside something they will send or publish.

**A problem that keeps coming back, or a wish** ("our mornings are chaos", "we keep breaking production"): go on.

## Pick the form

| The user says | Form | What you do |
|---|---|---|
| Go Super Saiyan | 1 | The five moves below |
| Super Saiyan 2, or "not enough" | 2 | Read `references/forms.md`: rival fixes compete and one wins |
| Super Saiyan 3, or "spirit bomb" | 3 | Read `references/forms.md`: a team of agents builds, checks and attacks |
| It came back | next one up | Read `references/comeback.md`: the last cause was wrong, so dig under it |

Then read the one playbook that fits, and only that one. It holds the usual causes and the traps for that kind of problem.

| Problem | Playbook |
|---|---|
| Home, family, meals, plants, money, health habits, being late, focus | `references/life.md` |
| Meetings, handoffs, people not reading or not doing things | `references/team.md` |
| Inbox, reports, repeated questions, admin, customers | `references/busywork.md` |
| Code, tests, CI, deploys, outages | `references/code.md` |

## The five moves (Form 1)

Do moves 1 to 4 silently.

**1. Scout.** Read every file they gave you. List every single thing that went wrong, one by one, with its number, time or name. Each gets its own cause. Then look for the one cause under most of them. Separate what the files say from what you guess.

**2. Raise the goal.** One step past what feels possible: not "do it faster" but "it never needs doing". Keep it about their own thing, and in plain words they would use themselves.

**3. Strike once.** Build the one thing that removes the cause, complete enough to use as it is.
- **Filled in.** Real names, times, amounts and wording. No blanks, no "[X]", no "decide later". Where you had to guess, choose, and say so in the message. The exception is dates and promises: never invent a date, a deadline or a commitment to another person. Write "the first Monday back" or "reply today" instead.
- **Today's mess first, then the repeat.** Say what to do with the pile, the dead plant or the red build that exists now.
- **Works with what they have.** Don't write software for a habit or people problem. Don't assume their phone, computer or apps. If other people must change, include the message to send them.
- **In their place.** Keep names, formats and checks that others rely on. Change the fewest files. Anything wider is a one-line suggestion.

**4. Attack it.** Be the person who wants it to fail, and fix what you find:
- **Walk through it.** Follow it step by step on a real day, with a clock, or run it. Does each step have what it needs from the step before? Do the message and the file say the same thing?
- **Check it off.** Go back to the list from move 1. Is every item dealt with, or named as not dealt with?
- **The bad day.** Someone is ill, late or forgets. What is the fallback? Write it in one line.
- **The side effect.** What does the fix cost, hide or break that they would be angry to find later?
- **The calendar.** Does today's date, a holiday or the season change the first step?
- **The certainty.** Is anything declared dead, solved or safe that you couldn't check? Say how to check it.
- **The clutter.** Delete your test files, copies and backups, wherever you put them. Only when you replaced most of a text the user wrote, keep the original and say where.

**5. Land it.** Attacking adds words, so now cut. Each fact appears once: not in the file and again in the message, not in a table and again below it. Drop every line that changes nothing the user does. Without the fix itself, the message stays under 180 words.

Open with this line, except when the fix is a change to code or a document. There, open with what was wrong and what you changed.

> **New goal:** <under 12 words>

1. The cause, in one or two sentences, then what happened to each item if there are several. A small table is fine.
2. The fix itself if it fits on a phone screen, otherwise where it is and how to start in under ten minutes.
3. What to check or decide: at most three, most serious first. Put a guess here only if being wrong would hurt.
4. One honest sentence on how close this gets to the goal. End with a question only if the answer would change the fix.

## Always

- Never invent facts, quote words the user didn't say, or claim a check you didn't run.
- Ask before starting only when a wrong guess would waste the work and the files can't tell you.
- Questions, casual chat, "just fix this one thing" and picking an option you offered stay small.
- Health, money or legal topics: raise accuracy and clarity only, and say when a professional is needed.
- Before sending, publishing, buying, signing, deploying or deleting the user's things, show exactly what will happen and get a yes.
- No process story, no praise for your own work, no Super Saiyan jokes inside the result.

## Credit

Unofficial. Inspired by Boris Cherny, creator of Claude Code, on asking for things that feel too hard (https://x.com/bcherny/status/2135821804933611812), and by Lauren Tan (poteto) on slightly delusional prompts (https://x.com/poteto/status/2126754224843473374).
