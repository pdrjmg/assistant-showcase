# Status notes go stale in a day

Each of my projects has a page that says what it is, how it stands and what comes next. The agent reads
these pages to know what is going on, and a dashboard shows them to me. So a wrong line there misleads both
of us.

## Before

Until 17 November the status was a small paragraph. Nobody rewrites a paragraph to record one event, so new
facts were added and old ones stayed. One page still announced a meeting that had already been called off,
in a file that had been edited that same morning.

We cut the status to one line of at most 120 characters and moved the story to a section called "Now".
That was not enough.

## Symptom

On 25 November the dashboard told me that library books were due the next day. It looked like fresh
information.

## What we assumed

A job checks the library account every morning at 08:00. It had run every day without an error. So the date
on the dashboard had to come from that morning.

## What it actually was

It came from a sentence someone had typed five days earlier: "As of 20.11", then the number of books and the
next date. The morning job sends me a report, but it is not allowed to edit pages. It did its work every
day, and the page never changed. The dashboard found a date in the old sentence and showed it as current.

## The rule that changed

- **The status line says what a project is,** for example "live, runs every morning". No dates and no
  counts.
- **Only two lines may be about today:** the next step and whatever is blocking it.
- **Numbers come from the job that measures them.** If no job writes a number, the page does not show it.

We also thought about letting a script update the "last touched" date. We decided against it. Some jobs
write to their own files every day, so the date would always be fresh even if nobody had looked at the
project for a month. An old date at least tells you to be careful.

## After

A weekly check now flags status lines that are too long or contain a date that has passed. It still misses
things. On 1 December we found another count typed by hand, and it was already wrong. On 14 December a page
asked for work that had been finished the day before. A script can measure a line, but it cannot know
whether the line is true.
