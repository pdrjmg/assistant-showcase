# Assistant showcase

**The purpose of this small repo is to showcase the way my AI assistant helps me run my home lab, and the rules that keep it honest and transparent.**

Why?
I have always been a technology enthusiast. I started playing around with OpenClaw using an old Raspberry Pi I had at home, and then this happened. 

What?
A personal AI assistant on a Raspberry Pi: An OpenClaw gateway, more than 50 scheduled jobs, a few private
dashboards, and a memory made of plain files.
It is not a demo and not a product. It handles my personal admin, and it has run for months.
Stack: OpenClaw, Python, systemd, Markdown, Git and GitHub, plus a second AI (Claude) that builds through
pull requests.

## The weekly loop

```mermaid
flowchart LR
    jobs["More than 50<br/>small jobs run my<br/>everyday admin"] --> notes["The quiet ones<br/>leave a note:<br/>'I ran, I checked'"]
    notes --> health["Every day I hear<br/>if one failed<br/>or went silent"]
    jobs --> audit["Monday: one job<br/>looks for things<br/>that are wrong"]
    audit --> queue["Tuesday: a second<br/>job suggests how<br/>to fix them"]
    queue --> review{"I say<br/>yes or no"}
    review -->|yes| apply["My assistant<br/>fixes it<br/>and tests it"]
    review -->|no| closed["We leave it and<br/>write down why"]
    apply --> jobs
```

Example: One early audit finding was a bug in the audit itself. It read a monthly job as a daily one and
called it overdue. A false alarm like that is how a real one gets ignored later.

## The system

```mermaid
flowchart LR
    claude["Claude<br/>writes new code"] -->|asks first| me(["Me"])
    me <-->|we chat| agent
    subgraph pi["My old Raspberry Pi"]
        agent["My assistant<br/>(OpenClaw)"] --> jobs["Small jobs<br/>like watching<br/>my library books"]
        agent <--> memory["Its notebook:<br/>what happened,<br/>what to keep"]
        jobs --> dash["Private pages<br/>where I see how<br/>things are going"]
        watch["Once an hour:<br/>'still there?'"] -.-> agent
    end
```

[How it works](how-it-works.md) follows one job through the system and says what runs where.

## What I designed

- **Job health check.** Jobs that stay quiet when all is well must leave a note saying when
  they last ran. If the hourly gateway check has left no note for two and a half hours, the
  daily health report says so.
- **Audit, fix queue, pull request.** Three separate steps, so nothing approves its own work. A finding
  with no test attached cannot enter the queue.
- **Memory in layers.** Daily notes are raw. Only what survives a chat becomes a directive the agent must follow.
- **Private dashboards.** Small Python pages, reachable only over a private network. If a source cannot be
  read, the page says so instead of looking fine.
- **Two AIs, written limits.** One runs the live system (OpenClaw). The other proposes changes on branches and cannot
  restart anything (Claude). I review and merge.

## Five things it taught me

1. **[Every job must prove it ran](lessons/01-every-job-must-prove-it-ran.md).** When a job is quiet, does this mean all is well or
   has it died?
2. **[Switched on, but never running](lessons/02-switched-on-but-never-running.md).** A job was rejected on every run and still showed as enabled.
3. **[The checker can't fix what it checks](lessons/03-the-checker-cannot-fix-what-it-checks.md).** One job finds
   problems, another proposes fixes and I approve them.
4. **[Status notes go stale in a day](lessons/04-status-notes-go-stale-in-a-day.md).** A number written by hand today is wrong tomorrow.
5. **[Two AIs, one human who merges](lessons/05-two-ais-one-human-who-merges.md).** Read the diff, not the description.

The [operating rules](operating-rules.md) are the short version: 14 rules the agents follow, and why each one exists.

## What is not here

The private data stays private. This repo carries the method and the rules: no source code, no real
values, no screenshots of the dashboards.
