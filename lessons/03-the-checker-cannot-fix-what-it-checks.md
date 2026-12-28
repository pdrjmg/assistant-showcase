# The checker can't fix what it checks

Every Monday an audit reads a few of my projects and looks for bugs and for pages that no longer match
reality. It may write down what it finds. It may not fix anything.

## Before

I started it on 9 November because we kept finding problems by accident. An update had moved a program and
broken a page that relied on the old location. Three jobs had silently stopped. One project page was three
weeks out of date. A person noticed every one of them, never the system.

I decided that the audit would only report. A week later came a second job: every Tuesday it checks that
each finding is real and proposes a fix. I say yes or no, one finding at a time.

## Symptom

On 4 December the page describing the audit was itself wrong. It said the Tuesday step had not been built.
In fact it had been running since 17 November, and three days earlier it had led to five fixes.

## What we assumed

The agent that built the audit also wrote the page, so it seemed the right one to correct it. The new
version said two known faults were still open. I approved fixing both.

## What it actually was

Both had already been fixed. The agent found out when it opened the live jobs, just before it would have
edited two that worked.

That afternoon an automatic check flagged the page again. The status line may have 120 characters, and the
correction had made it 126. That was the third problem on one page in one day, and each time the author had
thought it was right.

## The rule that changed

Reporting only had been my decision from the start. After that day it was also a written reason: a checker
that repairs its own subject is grading its own homework. Two things were added:

- **Findings are remembered.** Before, each week started from zero. Now a finding that disappears without
  being marked as fixed stays on the list as "vanished", because deleting a problem and fixing it look the
  same from outside.
- **An empty list says why it is empty.** On 1 December it had come back empty although five findings were
  open, because the audit had forgotten to write down how it tested them.

## After

The next three Tuesday lists had 15 findings, and all 15 were fixed. The most serious was a page that
said an alert was switched on. No script for that alert had ever been written.
