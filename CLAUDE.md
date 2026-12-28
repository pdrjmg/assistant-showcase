# CLAUDE.md

How Claude works in this repo. P owns it, reviews every change and merges. Read `BRIEF.md` first: it
sets the scope, the privacy rule and the order of work. If this file and the brief disagree, the brief
wins.

## Workflow

- Work on a branch and open a pull request. Never push to `main`, never merge.
- One change per PR: one page or one lesson. Follow the brief's order of work.
- Start each piece with a short plan. Show a new page's structure before filling it in.
- The PR body says what changed, what was checked and what P should decide.
- If a fact is missing, ask. Do not fill the gap with something plausible.

## Privacy

This repo is public, and so is its history. Deleting a line later does not remove it.

- The brief lists what never appears. It applies to files, branch names, commit messages and PR text.
- Summarise private notes in new words. Never paste from them, and never name or link where they live.
- Describe roles, not names: "a messaging channel", "a private dashboard", "the live agent".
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
- Every claim has a concrete example on the same screen, and the private notes can back it.
- Numbers only when generic: "about 50 jobs", "a weekly audit".
- Lessons are 300–400 words in four beats: symptom, what we assumed, what it was, the rule that changed.
- Diagrams are mermaid, and each one is rendered before the PR opens.
- Link to a page only once it exists.
