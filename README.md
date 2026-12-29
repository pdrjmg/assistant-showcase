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
    jobs("Small jobs run<br/>all week")
    audit("<b>Monday</b><br/>One job looks<br/>for problems")
    queue("<b>Tuesday</b><br/>Another job<br/>suggests fixes")
    me("<b>Me</b><br/>I say yes<br/>or no")
    fix("My assistant<br/>makes the fixes<br/>I said yes to")

    jobs --> audit --> queue --> me --> fix --> jobs

    classDef work fill:#FFE3B3,stroke:#E09F3E,stroke-width:2px,color:#4A3000
    classDef helper fill:#CDEAE5,stroke:#3A9188,stroke-width:2px,color:#0F3B36
    classDef human fill:#FFC9BC,stroke:#D9583B,stroke-width:3px,color:#5A1A0A
    class jobs,fix work
    class audit,queue helper
    class me human
    linkStyle default stroke:#B08968,stroke-width:2px
```

Example: One early audit finding was a bug in the audit itself. It read a monthly job as a daily one and
called it overdue. A false alarm like that is how a real one gets ignored later.

## The system

```mermaid
flowchart LR
    claude("<b>Claude</b><br/>suggests<br/>new code")
    me("<b>Me</b><br/>I chat, read<br/>and decide")
    agent("<b>My assistant</b><br/>OpenClaw on a<br/>Raspberry Pi")
    memory("<b>Its memory</b><br/>plain text files")
    jobs("<b>Small jobs</b><br/>more than 50, like<br/>checking when library<br/>books are due")
    dash("<b>Private pages</b><br/>show me<br/>the results")

    claude --> me --> agent
    agent --> memory
    agent --> jobs --> dash

    classDef work fill:#FFE3B3,stroke:#E09F3E,stroke-width:2px,color:#4A3000
    classDef helper fill:#CDEAE5,stroke:#3A9188,stroke-width:2px,color:#0F3B36
    classDef human fill:#FFC9BC,stroke:#D9583B,stroke-width:3px,color:#5A1A0A
    classDef second fill:#E3D7F5,stroke:#8563B8,stroke-width:2px,color:#33204F
    class agent,jobs work
    class memory,dash helper
    class me human
    class claude second
    linkStyle default stroke:#B08968,stroke-width:2px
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
