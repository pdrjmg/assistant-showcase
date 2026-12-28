# Brief

This repo is the public showcase of my personal AI-assistant setup. It is read by hiring managers
for Data / Analytics Engineering roles: 30 seconds on the README, then one lesson if it catches.

The system in one line: a personal AI assistant running on a Raspberry Pi — an OpenClaw gateway,
about 50 scheduled jobs, a few self-hosted dashboards reachable only over a private network, a
file-based memory (daily notes go in, curated directives come out), an operating manual the agent
must follow, and a second AI (Claude) with repository access whose pull requests I review and
merge. It has run for months; the lessons below are real failures and the rules they produced.

## Hard privacy rule — the whole point of this repo is that it is public and safe

- Never include: family, money, balances, loans, holdings, addresses, locations, chat or topic IDs,
  hostnames, network addresses, emails, private repository names or links, screenshots with real
  values, tokens or keys.
- Say instead: "a Raspberry Pi", "a few private dashboards", "about 50 scheduled jobs", "personal
  admin". Summarise rules; never copy excerpts that carry personal nouns.
- Grep the final repo and its commit messages for all of the above before you report done.

## Repo layout

| File | What it holds |
|---|---|
| `README.md` | 3 lines what it is, 1 diagram, what I designed, the 5 lesson links |
| `how-it-works.md` | the loop: gateway → jobs → dashboards → memory → health/audit; what runs where; why a Pi; why files as memory |
| `lessons/01-every-job-must-prove-it-ran.md` | lesson 01 |
| `lessons/02-switched-on-but-never-running.md` | lesson 02 |
| `lessons/03-the-checker-cannot-fix-what-it-checks.md` | lesson 03 |
| `lessons/04-status-notes-go-stale-in-a-day.md` | lesson 04 |
| `lessons/05-two-ais-one-human-who-merges.md` | lesson 05 |
| `operating-rules.md` | a redacted excerpt of the agent's operating manual: 10–15 rules, personal nouns removed ("a messaging channel" instead of a name) |
| `CLAUDE.md` | how Claude works in this repo: I own it, you open PRs, one change per PR |

Diagrams: mermaid only (GitHub renders it; text, versioned, diffable). No images unless a screenshot
is worth it and cannot be restored.

## Lessons — same four beats each, 300–400 words

Symptom what the report said → what we assumed → what it actually was → the rule that changed (and
where it now lives).

- **01 Every job must prove it ran:** a healthy job and a dead job looked the same until each quiet job
  left a note with a timestamp; "no note ever" means never scheduled or dying before it measures.
  And: verify the thing you changed, not the thing you know.
- **02 Switched on, but never running:** a job pinned to a model missing from the allow-list did not fall
  back or degrade — it was rejected on every run while the job still showed as enabled.
  Field-identical jobs succeeding elsewhere was the clue that the model string was the variable.
- **03 The checker can't fix what it checks:** the weekly audit finds, a fix queue proposes, a PR is
  reviewed, the human merges. An audit that edits what it audits is grading its own homework. A
  drift detector flagged its own author's page the same day.
- **04 Status notes go stale in a day:** a status file carrying volatile numbers goes stale in a day; a date the
  script keeps true is worse than a stale date. Cut the state line to identity and mode; move the
  story to a "Now" section.
- **05 Two AIs, one human who merges:** one AI owns the live system and main; the second works on branches and
  proposes PRs; the human merges. Read the diff, not the description; a secret merged is in history
  forever. The limits are real (the second AI cannot restart services).

Sixth candidate if you need one: "don't rebuild a job to dodge an error you haven't explained".

## README (about 1.5 screens)

- Title + one line: "An AI assistant that runs my home lab — and the rules that keep it honest."
- Three lines: what it is; what it is not (not a demo, not a product, nobody else's data).
- Diagram 1 (mermaid): the weekly loop — jobs → notes that prove they ran → health report → weekly audit →
  fix-queue proposal → PR → review → merge.
- "What I designed": the job health check; the audit/fix-queue/PR pipeline; memory layering; the
  private-network dashboards; the two-AI protocol with written limits.
- "Five things it taught me": the lesson links with a one-line hook each.
- "What is not here": the private data stays private — this repo carries method and rules only.

## Style

Plain, concrete, evidence-first; numbers only when generic ("about 50 jobs", "a weekly audit"); no
hype, no "revolutionary", no emoji headers. Engineering notes, not marketing. First person where it is
my call ("I chose files over a database because…"). Nothing claims more than the private notes can
back.

## Order of work

1. CLAUDE.md + README skeleton with the two mermaid diagrams — I review, then you commit.
2. how-it-works.md (~1 screen).
3. Lessons 01–05, one PR each in that order.
4. operating-rules.md last (most likely to leak detail).
5. Privacy pass over every file and the commit history, then a short report.

## Not doing

No source code from private repos, no screenshots of real dashboards, no "us vs. them" comparisons, no
benchmarks, no CV material.

Accept when a stranger can say after 30 seconds what it is, what stack, what is mine, what it does
today — with a concrete example on the same screen for every claim.
