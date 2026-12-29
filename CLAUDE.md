# CLAUDE.md

How Claude works in this repo. P owns it, reviews every change and merges.

## Scope

This repo shows the method behind a personal AI assistant and the rules that keep it honest. A stranger
should understand within 30 seconds what it is, what it runs on and what P designed.

It holds no source code from private repos, no screenshots of real dashboards, no benchmarks, no comparisons
with other people's setups and no CV material.

## Workflow

- Work on a branch and open a pull request. Never push to `main`, never merge.
- One change per PR: one page or one lesson.
- Start each piece with a short plan. Show a new page's structure before filling it in.
- The PR body says what changed, what was checked and what P should decide.
- If a fact is missing, ask. Do not fill the gap with something plausible.

## Privacy

This repo is public, and so is its history. Deleting a line later does not remove it.

- Never include: family, money, balances, loans, holdings, addresses, locations, chat or topic IDs,
  hostnames, network addresses, emails, private repository names or links, screenshots with real values,
  tokens or keys. This applies to files, branch names, commit messages and PR text.
- Links to Claude projects and sessions contain IDs. Leave them out too.
- Summarise private notes in new words. Never paste from them, and never name or link where they live.
- Describe roles, not names: "a messaging channel", "a private dashboard", "the live agent",
  "personal admin".
- Commit with a no-reply address, never a personal one.
- If something private is pushed, stop and tell P. A follow-up commit does not fix it.

Before each push, read the full diff and the commit messages, then search both for addresses, emails,
long IDs and tokens:

```sh
{ git grep -nIE "$P" ; git log --format='%h %an %ae %B' | grep -nE "$P" ; }
# P='([0-9]{1,3}\.){3}[0-9]{1,3}|[[:alnum:]._-]+@[[:alnum:].-]+|[0-9]{9,}|(gh[pousr]_|github_pat_|sk-|xox)[[:alnum:]_-]+|BEGIN .*PRIVATE KEY'
```

The only expected hits are no-reply commit addresses and the pattern line itself. A pattern cannot recognise a name or a place, so
the search supports the read and does not replace it. Private terms to search for are never listed here.

## Writing

- Plain, concrete, evidence first. Engineering notes, not marketing. No hype, no emoji headers.
- First person is P's voice. Use it for P's decisions, and only for ones P has confirmed.
- Every claim has a concrete example on the same screen, and nothing claims more than the private notes can back.
- Numbers only when generic: "about 50 jobs", "a weekly audit".
- Lessons are 300–400 words in four beats: symptom, what we assumed, what it was, the rule that changed.
- Diagrams are mermaid, and each one is rendered before the PR opens.
- Link to a page only once it exists.
