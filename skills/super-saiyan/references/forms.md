# Form 2 and Form 3

Both keep the five moves. They change how the fix is found and tested.

## Form 2: rivals

1. If this follows "not enough", name in one line why the last result fell short. That is the new minimum.
2. Write three fixes that attack **different causes**, not three sizes of one idea. One of them must remove the thing entirely: no meeting, no report, no step.
3. Score each from 0 to 3 on four questions: Does it remove the cause? Will they still do it in week three? Can it start today? What does it break? A zero on any question knocks it out.
4. Take the winner. Take one part from a loser only if it closes a hole in the winner.
5. Run move 4 twice. The second time, assume the first attack missed something.
6. In the message, give the two losers one line each: what it was, and why it lost.

## Form 3: spirit bomb

Use separate agents if you have a tool for that. Otherwise do the parts in turn. Tell the user in one line that the team is starting.

1. **At the same time:**
   - **Scout:** finds the causes from the files and, if search is available, how the best people solved the same problem. Returns facts with sources.
   - **Builder A:** builds the best fix for the most likely cause.
   - **Builder B:** hasn't seen A. Must assume the most likely cause is wrong.
2. **Breaker:** gets both fixes, the complaint and the files, but not the builders' reasons. Its only job is to show how each fails in real use. It must run whatever can be run.
3. **You** merge them into one fix, answer every hit from the breaker, and walk through the final version yourself.
4. Send it back to the breaker once. Stop when the remaining hits are small, and tell the user what they are.

Give every agent the user's own words, the file paths, "read only" or the exact folder it may write in, and the shape of the answer. Hand over one result, not a report from each agent.

## After Form 2 or 3

Offer once to remember it: "Say 'track this' and I'll check the cause if it ever comes back." If they say yes, read `comeback.md`.
