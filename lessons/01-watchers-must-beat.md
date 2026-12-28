# Watchers must beat

## Symptom

On 18 November my agent told me that one of my daily watchers had been blind for four days. The evidence
looked solid: four runs with exit code 0 and no output, and a manual run that ended in "could not fetch".

## What we assumed

The Python library the script fetches its data with was missing. So the script had been failing every
morning and nobody had noticed.

## What it actually was

Nothing was broken. The agent had started the script with the system `python3`, which does not have that
library. The scheduled job uses a virtual environment that does. An earlier check was no better: it used a
`--calibrate` flag that returns before the fetch, so the one step that could fail never ran.

The four silent runs were correct. The value was under its limit and the script only speaks above it. But
if it had crashed quietly, the scheduler could have shown me the same four lines.

## The rule that changed

Each silent watcher now writes a small JSON file after it has measured something (made-up values):

```json
{"watcher": "example", "iso": "2026-11-18T08:00:04", "measured": 12}
```

A daily check compares the age of each file with a limit per watcher. If a file is too old, or was never
written, I get a message. To test a job we now use `run_as_scheduled.py`, which takes the real command from
the scheduler instead of trusting anyone's memory of it.

## Then it failed anyway

On 6 December a corrupt database kept the gateway down from 03:20 to 09:27. One watcher ran every 30
minutes and missed about eleven checks. When the gateway came back, the scheduler ran it once to catch up.
That run wrote a fresh beat, so by the daily check at 10:30 the gap was invisible.

There were two mistakes to fix. The limit for that watcher was 36 hours, as if it ran once a day. We cut it
to 45 minutes. And a beat only proves the last run, so we made the watcher read its previous beat before
replacing it, and say so if it had not looked for over an hour.

I have since retired that watcher, but the gateway got its own the same day. It runs hourly from a systemd
timer, because anything the gateway schedules goes down with it.

The rule is in the agent's manual under "Silent watchers must beat". The limits are in the health check.
