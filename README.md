# 1000x

A Claude skill that turns a lazy ask into a goal 1000x bigger, then starts.

| You type | Claude's new goal |
|---|---|
| Clean my room. | A room that never gets messy again. |

## No install

Paste this after any prompt:

```
Go Super Saiyan. However lazy my ask, turn it into a goal 1000x bigger. Then go do it.
```

## Install in Claude Code

Run this in your terminal:

```
git clone https://github.com/kgraph57/1000x.git ~/1000x-skill
mkdir -p ~/.claude/skills && cp -R ~/1000x-skill/1000x ~/.claude/skills/
```

Then type this in Claude Code:

```
/1000x clean my room
```

## Magic words

- **Not enough**: Claude names what fell short and makes it the new minimum.
- **Spirit bomb**: a builder, a researcher and a harsh critic work on one goal.

It asks before it sends, publishes, buys, signs, deletes or deploys anything.

Unofficial fan-made project. Not affiliated with Anthropic or the Dragon Ball rights holders.
