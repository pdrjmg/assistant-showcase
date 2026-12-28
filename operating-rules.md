# Operating rules

The live agent starts every session by reading a manual. Claude has a shorter one for its pull requests.
These are 14 of the rules in them, in my own shorter words and without the private details. Most were added
after something went wrong, so each one says why it is there.

## Running jobs

1. **Test a job the way it really runs.** Use the same command, folder and Python as the scheduler. On 18
   November the agent reported a failure that did not exist, because it had tested with the wrong Python.
   ([Lesson 01](lessons/01-every-job-must-prove-it-ran.md))
2. **A quiet job leaves a note each time it has checked something.** Without the note, a healthy job and a
   dead one look the same.
3. **Every job names its AI model, and the name must be on the list of allowed models.** Jobs without one
   quietly ran on an expensive model. A job with a name that is not on the list does not run at all.
   ([Lesson 02](lessons/02-switched-on-but-never-running.md))
4. **Do not rebuild a job to get around an error you cannot explain.** The cause may be somewhere else, and
   then it is still there.
5. **After stopping a program, check that it has stopped.** The gateway is set to restart by itself, so it
   can be back within seconds in the middle of an update.
6. **If a source cannot be read, say so.** An empty result must never look like "all is well".

## Keeping records

7. **Write one line in the daily log for every change that matters.** A conversation in one channel cannot
   see what happened in another. The log is how the next one finds out.
8. **No dates or counts in a status line.** They are wrong by the next day.
   ([Lesson 04](lessons/04-status-notes-go-stale-in-a-day.md))
9. **Search before starting a new project, and tell me first.** On 18 November the agent opened a project
   for something that already had one. Merging the two took another session.
10. **Say "pushed", not only "committed".** A change that exists only on the Pi is not backed up. Once, 16 of
    them had piled up before anyone noticed.

## Who may do what

11. **Helpers report, they do not write.** The agent can hand work to a second model. That model returns a
    report, and the agent checks it before changing anything. The editing tools are blocked for helpers, but
    they can still write a file through the command line. The manual says so openly.
12. **I approve work in our direct chat, not in a group channel.** On 24 November I approved some fixes in a
    channel. The agent made them and then crashed before it could answer. For over an hour I could not
    tell that they were done.
13. **Read the change, not its description.** Before a merge, also look for secrets and for anything that is
    running and needs a restart. ([Lesson 05](lessons/05-two-ais-one-human-who-merges.md))
14. **Never write a password or key into a file in the repo.** If it happens, deleting the line is not
    enough, because the history keeps it. Replace the key.

## Which rules check themselves

Only a few. The daily health check looks for missing notes (rule 2) and for jobs without a model or with an
expensive one (rule 3). A weekly script flags status lines that are too long or carry a date that has passed
(rule 8). The rest work only if the agent reads the manual and follows it, and the lessons show that it does
not always do that.
