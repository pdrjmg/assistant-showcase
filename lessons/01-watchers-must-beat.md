# Watchers must beat

## Symptom

One of my scheduled jobs is a watcher. Once a day it fetches a number, compares it with a limit and sends a
message only if the limit is crossed. One day the live agent reported that this watcher had been blind for
four days. Every run had ended without an error and without any output, and a manual test had failed.

## What we assumed

The story made sense. The manual test failed because a Python library was missing. The runs were silent. So
the watcher must have been failing quietly, and nobody had noticed.

## What it actually was

The watcher was healthy. The number was below the limit, so silence was the correct result.

The tests were wrong, twice. The first used a shortcut mode that stops before the fetch, so it never touched
the one step most likely to fail. The second ran the script with the system Python. The scheduled job uses
its own environment, where the library is installed. We had tested a setup that never runs.

The worrying part was that nothing on disk could prove the report wrong. The scheduler recorded a success
with no output, and it would record the same if the script had died quietly before measuring. A healthy
watcher and a dead one looked identical.

## The rule that changed

**A watcher that stays silent when all is well must leave a beat.** On every run, after it has measured
something, it writes a small file with the time and the value. The daily health check has a list of the
watchers it expects and how long each may stay silent:

| Beat | Alert | Meaning |
|---|---|---|
| fresh | none | it checked, and there is nothing to report |
| old | none | the watcher is dead, so raise the alarm |
| never | none | it was never scheduled, or it dies before it measures |

The list matters as much as the file. Without it, a watcher that never started would simply be missing, and
nobody would ask.

**Verify the thing you changed, not the thing you know.** A small tool now reads the real command from the
scheduler and runs exactly that. A test that skips the fetch does not count as a test.

Both rules are in the agent's operating manual. The first is also in code: the health check raises the
alarm, so nobody has to remember to look.
