<h1 align="center">Super Saiyan</h1>

<p align="center"><strong>Lazy ask in. Huge goal out.</strong><br>A Claude skill for problems that keep coming back.</p>

<p align="center">
  <img src="assets/demo.webp" width="380" alt="A rubber duck in a messy bedroom, shown twice. With 'Clean my room.' one sock moves. With 'Go Super Saiyan.' added, everything flies up and the room snaps into order.">
</p>

<p align="center">English · <a href="README.ja.md">日本語</a></p>

## Install

In your terminal:

```bash
claude plugin marketplace add kgraph57/super-saiyan
claude plugin install super-saiyan@super-saiyan
```

Start a new Claude Code session, complain about something, and add the words:

```text
Our mornings are chaos. Go Super Saiyan.
```

## Does it help? We tested it, and the first version lost

The first version shouted "1000x bigger" at everything. A blind judge preferred plain Claude 24 times out of 30. So we read every loss and rebuilt it, twice.

| Version 2 against, on 8 problems it had never seen | It was preferred |
|---|---|
| Just asking | **40 of 48** |
| "Take your time and do a really excellent job." | **35 of 48** |

- **Use it** when something keeps going wrong: endless laundry, new customers who start badly, food you keep throwing out.
- **Skip it** for a clear task. Just ask. On 4 small tasks it was a coin flip (13 of 24).
- **Weak spot:** speeding up slow code. The careful prompt won all 6 of those. We added a rule for it afterwards, and it still lost 4 of 6.
- **Don't paste "make it 1000x bigger" on its own.** Without the skill, that sentence was preferred 1 time out of 48.
- It takes about as long as the careful prompt: 27 seconds in the middle case, against 9 for just asking.

Small test: 3 runs each on Claude Sonnet, each pair judged twice by Claude Opus with the order swapped. The 48s were run just before the last small edits to the coding playbook and the memory file.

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
| "Go Super Saiyan. However lazy my ask, turn it into a goal 1000x bigger. Then go do it." | **12 of 12** |

So the name is for you to remember, and the instructions behind it do the work. But a bigger goal is not the same as a better result (see the test above). That's why the skill now also says: find the cause, fix one thing, keep it small.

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

### Five we ran all the way with the first version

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

## Three forms

| Say | What happens |
|---|---|
| **Go Super Saiyan** | Finds the cause, builds one fix, then attacks its own fix before you see it. |
| **Super Saiyan 2** | Three rival fixes for three different causes. One wins, and you see why the others lost. |
| **Super Saiyan 3** or **Spirit bomb** | A team: one scout, two builders who can't see each other's work, and a breaker who tries to make it fail. Takes minutes, not seconds. |

And after the fight:

| Say | What happens |
|---|---|
| **Not enough** | Names the one thing that fell short, makes it the new minimum, and goes to form 2. |
| **Track this** | Writes the problem, the cause and the fix in a small file on your computer. |
| **It came back** | The last cause was wrong. It crosses that out, digs under it and goes one form up. |

"Never again" can only be proven by time. That's what the last two are for.

## How it works

There is no code. A skill is text that Claude reads when it's needed. Five moves:

1. **Scout.** List every single thing that went wrong, each with its own cause. Then find the one cause under most of them.
2. **Raise the goal.** One step past what feels possible.
3. **Strike once.** One fix, filled in with real names, times and amounts. No blanks for you to fill.
4. **Attack it.** Walk through it on a real day. What if someone is ill? What does it break? Is it a holiday?
5. **Land it.** Cut, then say honestly how close it gets.

It also opens one of four playbooks: [life](skills/super-saiyan/references/life.md), [team](skills/super-saiyan/references/team.md), [busywork](skills/super-saiyan/references/busywork.md) or [code](skills/super-saiyan/references/code.md). Each holds the usual causes and the traps, mostly taken from the tests we lost.

**Why a bigger goal helps.** Ask for a clean room and you get a cleaning checklist. Ask for a room that never gets messy again and Claude has to deal with why it gets messy. Same request, different problem to solve.

**Why "Super Saiyan"?** In Dragon Ball, a Super Saiyan is a fighter who transforms and becomes many times stronger. It's a short way to say "same me, far more power". The words alone are only a nickname. The installed skill tells Claude what to do.

## What it won't do

- Start on its own. You have to say the words.
- Blow up a simple question. "What is the capital of France?" still gets "Paris."
- Touch more than you asked when you say "just fix this one thing".
- Send, publish, buy, sign, delete or deploy without your yes.
- Pretend. It ends by saying how far it really got.

The skill is [one main file](skills/super-saiyan/SKILL.md) and [six short ones](skills/super-saiyan/references) it opens only when needed. Read them before you install.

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
