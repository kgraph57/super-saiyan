# Playbook: code, tests, CI, deploys

**Usual causes**
- Nothing stops a bad state from moving on: a failed step continues, or an unchecked branch ships.
- Tests depend on real time, order, network or shared state.
- Versions float.
- Steps that don't need each other wait for each other.
- It fails quietly.

**A strong fix has**
- The failure reproduced first, with its rate, and then gone. Give both numbers. If you couldn't run it, say so.
- The smallest place to change. If the tests are wrong, fix the tests and leave the product alone. Suggest product changes in one line.
- Proof that the test still catches a real bug: break the code on purpose, see red, put it back.
- Boundaries named, such as exact equality, empty and zero. If the code leaves one undecided, don't lock it in silently.
- For slowness: time it, write at least two different rewrites, and keep the faster one that gives identical output on odd data (none, ties, empty). Name what is still missing underneath, such as an index, with the exact line to add it.
- For CI: a complete file that runs as delivered, including triggers, runner, checkout and pinned versions. Keep the names of checks that branch protection may require. Cancel outdated runs, avoid running twice for one push. Give the time before and after, what limits it now, and any rise in billed minutes.
- For deploys: build and check before switching, a way back, a health check, and someone told when it fails. Go through past incidents one by one and say which this would have stopped.

**Traps**
- Retries or longer sleeps that hide the cause.
- Leaving `.orig`, `.bak` or helper scripts behind, in the project or in a temp folder.
- Reading the file as complete when it is an excerpt. Say which lines you added.
