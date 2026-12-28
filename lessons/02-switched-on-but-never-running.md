# Switched on, but never running

Each of my jobs that uses an AI model should say which model to use. On 27 November we fixed that setting
for all of them in one morning. Two of them then stopped working, and the job list still showed them as
switched on.

## Symptom

At 10:30 the daily health report said that two jobs had failed. Nobody had touched their schedule or their
instructions. In the list of jobs they looked like all the others: enabled, with a next run planned.

## What we assumed

That the morning's cleanup was finished. Three days earlier we had picked an expensive model for one kind of
task, and it had quietly become the default for every job that did not name a model. 42 of the 45 jobs named
none. So at 08:34 the agent wrote the cheap model into the jobs, checked that none was left without one, and
called it done.

## What it actually was

The gateway keeps a list of models that jobs may use. If a job names one that is not on it, the gateway does
not pick another. It refuses the run, every time:

```
automation model override '...' rejected by agents.defaults.modelPolicy.allow
```

Most jobs were fine, because their model was on the list. These two reach the same model through a separate
account, so its name is slightly different, and that name had never been added. Compared with a job that
worked, only the model name differed. That was the clue.

## The rule that changed

Before a job gets a model, check that the exact name is on the list. When a new account is added, its models
go on the list in the same change.

The daily health check now also reports any job that names no model, or an expensive one I have not
approved. Checking the name against the list is still only a written rule in the agent's manual.

## Then the fix broke something else

Adding the name meant reloading the settings while the gateway was running. After that, jobs that send
through any messaging account except the default one could no longer find it. Their settings were identical
to before.

The agent rebuilt the jobs as new copies, and they worked. But the jobs had never been the problem. The
running gateway was. So the manual got one more line: do not rebuild a job to get around an error you cannot
explain.
