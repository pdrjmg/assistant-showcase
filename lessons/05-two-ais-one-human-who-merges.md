# Two AIs, one human who merges

Two AIs work on this system. One is the live agent, which runs on the Pi. The other is Claude, which writes
code in a copy of the project and never sees the Pi.

## Before

Until 8 December the live agent did everything: it wrote a change, tested it and put it into use. When it
misunderstood something, I was the only one who could notice.

That day I gave Claude access to the code, and we wrote down who may do what. Claude works on its own branch
and proposes changes as pull requests. It may not change the main version or restart anything. The live
agent looks after the running system. Nothing Claude writes is merged until I say so.

## Symptom

On the first day Claude built a new view for one of the dashboards: the last seven runs of every job. All 23
of its tests passed. On the Pi the job that collects the data ended with "ok", and the history was empty.

## What we assumed

Tests passed and the job said ok, so the code should work.

## What it actually was

The Pi has two versions of Node, the program that OpenClaw runs on. By hand, the command found the right
one. Started by the scheduler, it found the old one and stopped after a second.

Claude could not have seen that. It had written so in the pull request: not checked against the real
system, no access to the Pi. The live agent found the cause because it could run the job there.

It works the other way round too. A few days later the live agent read another of Claude's changes and saw
that a page loaded a whole file of passwords it did not need. That was fixed before the merge.

## The rule that changed

- **Say what you did not check.** Every pull request lists it, and ends with the steps to do on the Pi after
  the merge.
- **Read the change itself, not its description.** On 12 December the live agent told me that a page had
  been left without a link on purpose. The link was there. It had skimmed a change of eleven lines.
- **Look for secrets before every merge.** Once a password is in the history, deleting the line does not
  remove it.

## After

Claude has opened almost 90 pull requests in three weeks. The live agent still changes the main version
directly for its own work, so there I read afterwards instead of before. Two AIs do not make the system
safe, but a mistake now has a better chance of being seen by someone who did not make it.
