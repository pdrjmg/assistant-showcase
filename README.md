# Assistant showcase

**The purpose of this repo is to showcase the way my AI assistant helps me run my personal home lab, and the rules that keep it honest and transparent.**

Why?

I have always been a technology enthusiast. I started playing around with OpenClaw when it first came out taking advantage of an old Raspberry Pi I had at home, the rest is history (in the making). 

What?

A personal AI assistant on a Raspberry Pi: Local files, an OpenClaw gateway, more than 50 scheduled jobs, a few private
dashboards, and a memory made of plain files. It is not a demo and not a product. It's my personal admins and it has run for months. Stack: OpenClaw, Python, systemd, Markdown, Git and GitHub, plus a second AI (Claude) that builds through pull requests.

## The weekly loop

```mermaid
flowchart LR
    jobs["More than 50<br/>scheduled jobs"] --> notes["Each quiet job<br/>leaves a note:<br/>'I ran and I checked'"]
    notes --> health["Daily health report<br/>failed or silent jobs"]
    jobs --> audit["Weekly audit<br/>finds, never fixes"]
    audit --> queue["Fix queue<br/>proposes"]
    queue --> review{"I say<br/>yes or no"}
    review -->|yes| apply["Live agent applies<br/>the fix and tests it"]
    review -->|no| closed["Rejected,<br/>with a reason"]
    apply --> jobs
```

Example: One early audit finding was a bug in the audit itself. It read a monthly job as a daily one and
called it overdue. A false alarm like that is how a real one gets ignored later.

## The system

```mermaid
flowchart LR
    claude["Second AI<br/>(Claude)"] -->|pull requests| merge{"I review<br/>and merge"}
    merge --> agent
    subgraph pi["Raspberry Pi"]
        agent["OpenClaw gateway<br/>and live agent"] --> jobs["Scheduled<br/>jobs"]
        agent <--> memory["File memory<br/>daily notes in,<br/>directives out"]
        jobs --> dash["Private<br/>dashboards"]
        jobs --> checks["Health check<br/>and audit"]
        watch["Hourly check that<br/>the gateway is up<br/>(runs outside it)"] -.-> agent
    end
    checks -->|reports| me(["Me"])
    dash -->|private network| me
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
