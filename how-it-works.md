# How it works

## One job, start to finish

One scheduled job checks a public web page every half hour during the day. It sends a message only
when something changes, so most runs say nothing.

1. **The gateway starts it.** OpenClaw holds the schedule and records how each run ended.
2. **The job measures.** It reads the page and compares it with what it saw last time.
3. **It leaves a note.** A small file says when it ran and what it measured, even when there is no news.
4. **A dashboard shows the note.** A missing or old one turns red.
5. **The daily health check reads the note.** This job may be silent for eight hours, because it does not
   run at night. After that, the check reports it.

The note matters because the scheduler cannot tell "checked and found nothing" from "crashed before
checking". Both can look like a successful run with no output.

Once a week an audit takes a few projects and looks for bugs and for notes that no longer match reality. It
only reports. Fixes go through a queue that I approve.

## What runs where

| Place | What it holds |
|---|---|
| Raspberry Pi | the gateway, the jobs, the dashboards, the secrets and the runtime state |
| Private Git repo | the operating manual, the memory, the project notes and the scripts |
| Second AI | a copy of the repo, and nothing else |

The second AI cannot see the Pi. Each of its pull requests therefore ends with the steps someone has to do
there after the merge. A script that is merged but never scheduled does nothing.

One small script runs outside the gateway and asks it every hour whether it is answering. If it ran inside, it
would stop together with the thing it watches.

## Why files as memory

The agent starts every session without remembering the last one. Whatever should survive has to be written
down, and files in Git do that with little machinery. The agent can read them, I can read them, and every
change shows up as a diff.

There are two layers. Daily notes are raw and get long. What proves lasting moves into short curated files:
facts and decisions in one, directives about how I want things done in another. When a directive changes,
the old one is marked as replaced, so two rules never contradict each other.

The files also work as a backup. A restore from a fresh clone has been tested. The secrets were missing, as
they should be.

## Why a Pi

It was not a deliberate decision. I already had one and thought this could be a fun project.

## What it cannot do

If the Pi loses power, nothing on it can tell me. That needs a check from outside, and I have not built
one.
