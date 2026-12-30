# How it works

## One job, start to finish, with a real example

Here is one of my real jobs, to show how the parts work together. I wanted to know how fast the places in
some popular swimming courses are taken, to decide whether an alert would be worth building. So a job counts the
free places on a public booking page every half hour, from early morning until late evening.

This is what happens each time:

1. **The gateway starts the script.** The gateway is the OpenClaw program that is always running on the Pi.
   It knows the timetable.
2. **The script reads the page,** saves the number of free places and compares it with half an hour ago.
3. **It leaves a note** in a small file: I ran at this time and I could read the page. If it could not, the
   note says that instead.
4. **It stays quiet.** I don't want to get spammed with over 30 messages a day, so I get one summary at 20:00 every day and an earlier message only if the website blocks the script.

But what if the script dies? Then it is quiet too. That is why the note exists, and two things look at it:

- **A dashboard** warns me when the note is missing, too old or says that the run failed.
- **A daily health check** messages me if the note is more than eight hours old. The job does not run at
  night, so a shorter limit would raise a false alarm every morning.

[Every job must prove it ran](lessons/01-every-job-must-prove-it-ran.md) tells how I learned that.

## The weekly audit

Once a week an audit takes a few projects and looks for bugs and for notes that no longer match reality. It
only reports. Fixes go through a queue that I approve through pull requests.

## What runs where

| Place | What it holds |
|---|---|
| Raspberry Pi | the files, the gateway, the jobs, the dashboards, the secrets and the runtime state |
| Private Git repo | the operating manual, the memory, the project notes and the scripts |
| Second AI | a copy of the repo, and nothing else |

The second AI cannot see the Pi (and therefore its content). Each of its pull requests therefore ends with the steps someone has to do
there after the merge (mostly my main AI). A script that is merged but never scheduled does nothing.

One small script runs outside the gateway and asks it every hour whether it is answering. If it ran inside, it
would stop together with the thing it watches.

## Why files as memory

The agent starts every session without remembering the last one. Whatever should survive has to be written
down, and files in Git do that with little machinery. The agent can read them, I can read them, and every
change shows up as a diff.

There are two layers. Daily notes are raw and get long. What proves lasting moves into short curated files:
facts and decisions in one, directives about how I want things done in another. When a directive changes,
the old one is marked as replaced, so two rules never contradict each other.

The files also work as a backup. A restore from a fresh clone has been tested. The secrets were missing, as
they should be.

## Why a Pi

It was not a deliberate decision. I already had one and thought this could be a fun side project.

## What it cannot do

If the Pi loses power, nothing on it can tell me. That needs a check from outside, and I have not built
one yet.
