# Every job must prove it ran

Some of my jobs only keep an eye on something. They message me when there is a problem and say nothing when
there isn't. So when one goes quiet, either all is well or the job has died, and from the outside I could
not tell which.

## Symptom

On 18 November my agent told me that one of these daily jobs had not been working for four days. The
evidence looked solid: four runs with exit code 0 and no output, and a manual run that ended in "could not
fetch".

## What we assumed

The Python library the script fetches its data with was missing. So the script had been failing every
morning and nobody had noticed.

## What it actually was

Nothing was broken. The agent had started the script with the system `python3`, which does not have that
library. The scheduled job uses a virtual environment that does. An earlier check used a `--calibrate` flag
that returns before the fetch, so the one step that could fail never ran.

The four silent runs were correct. There was nothing to report. But if the script had crashed quietly, the
scheduler could have shown me the same four lines.

## The rule that changed

Each quiet job now leaves a note every time it has checked something. The note is a small file (made-up
values):

```json
{"job": "example", "time": "2026-11-18T08:00:04", "measured": 12}
```

Once a day a health check reads the notes. If one is too old, or was never written, I get a message. To
test a job we now use `run_as_scheduled.py`, which runs the real command from the scheduler.

## Then it failed anyway

On 6 December a corrupt database stopped the gateway, the program that runs my jobs, from 03:20 to 09:27.
One job ran every 30 minutes and missed about eleven checks. When the gateway came back, the job ran once to catch up and left a
fresh note. By the health check at 10:30 the gap was invisible.

There were two mistakes to fix. That job was allowed 36 hours of silence, as if it ran once a day. We cut
it to 45 minutes. And a note only proves the last run, so we made the job read its previous note first and
say so if it had not looked for over an hour.

I have since retired that job. The rule stayed, in the agent's manual and in the health check.
