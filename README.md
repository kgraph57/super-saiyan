<h1 align="center">Super Saiyan</h1>

<p align="center"><strong>Lazy ask in. Huge goal out.</strong><br>A Claude skill for people who are bad at prompting.</p>

<p align="center">
  <img src="assets/demo.webp" width="380" alt="Typing 'Clean my room. Go Super Saiyan.' into Claude. Everything in a messy room floats up, and the room puts itself in order.">
</p>

<p align="center">English · <a href="README.ja.md">日本語</a></p>

## Try it in 3 seconds

No install. Paste this after any prompt:

```text
Go Super Saiyan. However lazy my ask, turn it into a goal 1000x bigger. Then go do it.
```

## The problem: we ask small

Look at what we actually type:

> Clean my room. · Make this email nicer. · Fix this one bug.

We're busy. We don't know how to write a "good prompt". And we quietly cut the ask down to what we already believe is possible, before Claude ever sees it.

Claude takes us at our word. **Small ask in, small answer out.**

## "Better" doesn't fix it. A number does something.

"Make it better" leaves out how much. So we ran the same ask with four sizes, three times each. The pattern was the same every time:

<p align="center"><img src="assets/ladder.jpg" width="440" alt="Clean my room. Better: tidy my room in 60 minutes. 2x: clean my room and one more room. 10x: my whole home, kept clean for good. 1000x on its own: every home in my city. Super Saiyan: a room that never gets messy again."></p>

- **"Better"** gave the same job, done neatly.
- **"2x"** gave twice the work: two rooms.
- **"10x"** changed the method: a system, not a cleanup.
- **"1000x" on its own** broke out of the old job completely, then flew off to clean the whole city.

An extreme number tells Claude the old way won't get there. But it needs a direction.

## The fix: go Super Saiyan

Keep the extreme number. Point it **deeper, not wider**: still your room, but the reason it gets messy is gone. Then tell Claude to start.

We checked which words matter, with 4 asks run 3 times each:

| Added to the ask | Runs where Claude set a new goal |
|---|---|
| Nothing | 0 of 12 |
| "Go Super Saiyan." only | 0 of 12 (it mostly shouted) |
| The full prompt | **12 of 12** |

So the name is for you to remember. The sentence does the work. With the full sentence, 2x and 10x also set a new goal every time; 1000x is the one that said "never gets messy again" in all three room runs. This is a small test, not a study.

## 100 lazy asks, gone Super Saiyan

| Lazy ask | New goal |
|---|---|
| write a thank-you note | A thank-you note they keep in a drawer and reread for twenty years |
| help me answer email faster | Every email arrives with a reply already drafted in your voice, ready to send |
| fix this one failing test | A test suite so trustworthy that red always means a real bug |
| make this page load faster | Your page appears before the finger lifts from the tap, even on bad wifi |
| reply to an angry customer | Your angriest customer becomes the one who recommends you to everyone they know |
| make my to-do list better | A to-do list so short and sharp it's empty by dinner every day |
| prepare for a job interview | Walk in so ready that they start selling the job to you |
| learn a little Python | Write Python that quietly does your most boring weekly chore while you sleep |
| decide what's for dinner | Dinner decides itself every night: a rotating menu you love, ingredients already home |
| plan a rainy day with kids | A rainy-day box so good your kids cheer when the clouds roll in |

**[See all 100: home, work, code, learning, family and more](GALLERY.md)**

### Five we ran all the way

Goals Claude really set in test runs, lightly shortened:

| You type | Claude's new goal |
|---|---|
| clean my room | A room that never gets messy again. |
| help me answer email faster | You never write a reply from scratch. |
| shorten our weekly meeting | Decisions only, 15 minutes, cancelled when there is nothing to decide. |
| fix the bug in cart.py | `total()` never returns a wrong amount silently. |
| I want to get better at English | A 30-minute unscripted conversation in three months, without translating in your head. |

<p align="center">
  <img src="assets/email.jpg" width="49%" alt="Help me answer email faster. New goal: you never write a reply from scratch.">
  <img src="assets/meeting.jpg" width="49%" alt="Shorten our weekly meeting. New goal: decisions only, 15 minutes, cancelled if there is nothing to decide.">
  <img src="assets/bug.jpg" width="49%" alt="Fix the bug in cart.py. New goal: the total is never silently wrong.">
  <img src="assets/english.jpg" width="49%" alt="I want to get better at English. New goal: talk for 30 minutes without translating in your head.">
</p>

Then it starts working. [See what it did next, and where it fell short](EXAMPLES.md).

## Install

In your terminal:

```bash
claude plugin marketplace add kgraph57/super-saiyan
claude plugin install super-saiyan@super-saiyan
```

Start a new Claude Code session and type:

```text
/super-saiyan clean my room
```

## Three magic words

| Say | What happens |
|---|---|
| **Go Super Saiyan** | Your ask becomes a goal most people would call impossible. Claude shows it, then starts. |
| **Not enough** | Claude names the one thing that fell short and makes it the new minimum. |
| **Spirit bomb** | A builder, a researcher and a harsh critic work on one goal. |

## How it works

There is no code. A skill is a text file of instructions that Claude reads when it's needed. This one makes Claude do one extra thing before it starts: **rewrite your ask.**

1. **Read the purpose.** "Clean my room" probably means "I'm tired of living in a mess".
2. **Raise the goal.** This room today → every time → never again.
3. **Show the new goal and start.** No waiting for a reply.
4. **Compare and fix.** Claude checks the result against the goal and closes the gaps.
5. **Say how far it got.** Including what it couldn't do.

**Why a bigger goal helps.** Ask for a clean room and you get a cleaning checklist. Ask for a room that never gets messy again and Claude has to deal with why it gets messy. Same request, different problem to solve.

**Why "Super Saiyan"?** In Dragon Ball, a Super Saiyan is a fighter who transforms and becomes many times stronger. It's a short way to say "same me, far more power". The words alone are only a nickname. The sentence after them, or the installed skill, tells Claude what to do.

**Prompt or skill?** The prompt works for one chat. The skill stays installed and adds "Not enough", "Spirit bomb" and the rule to stop before anything risky.

## What it won't do

- Blow up a simple question. "What is the capital of France?" still gets "Paris."
- Touch more than you asked when you say "just fix this one thing".
- Send, publish, buy, sign, delete or deploy without your yes.
- Pretend. It ends by saying how far it really got.

The whole skill is [one short file](skills/super-saiyan/SKILL.md). Read it before you install it.

## Where the idea comes from

Two people changed how I ask:

- **Boris Cherny**, creator of Claude Code: [ask for things that feel too hard](https://x.com/bcherny/status/2135821804933611812).
- **Lauren Tan** (poteto), author of pstack: [be a little delusional when you prompt](https://x.com/poteto/status/2126754224843473374).

I'm a pediatrician in Tokyo, and I'm not good at writing instructions. So I made the lazy ask do the work.

## Show me yours

Got a goal that made you laugh, or one that worked? [Post the lazy ask and the goal](https://github.com/kgraph57/super-saiyan/issues/new?template=my-super-saiyan.yml).

If it saved you from thinking too small, leave a star so the next person can find it.

## License

[MIT](LICENSE)

<sub>Unofficial fan-made project. Not affiliated with Anthropic, the people above, or the Dragon Ball rights holders.</sub>
