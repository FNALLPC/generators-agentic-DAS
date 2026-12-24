---
title: "Production and submission"
teaching: 15
exercises: 15
---

:::::::::::::::::::::::::::::::::::::: questions

- What does a human approval gate look like in an agent workflow?
- What should happen when the agent is asked to submit twice?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Prepare a 40-job production of 250 events each, with distinct seeds.
- Confirm a second submission is refused.
- Read the combined cross section and its per-job spread.

::::::::::::::::::::::::::::::::::::::::::::::::

## Prepare, then wait

Once the 10-event test passes, the agent prepares the production: 40 jobs of
250 events each, with `first_seed = 3000`. It must not submit yet. Your prompt
should say this, and the agent should report the plan and wait for your answer.

Check the plan before you approve it:

- Total events: 40 × 250 = 10,000.
- Seeds: 3000 to 3039, all different.
- Same chain file and gridpack as the passing test.

Then reply yes. Only then does the agent submit.

## Submit once, then try again

After the first submission, the agent calls the submit tool again with exactly
the same arguments. The tool should refuse, with a message that says the
production already exists. Copy that message into your notes. A tool that
accepts a second identical submission would double the events and the grid
time.

## Follow the jobs

Use `CondorJobStatus` to follow the jobs. Use short waits, and call again
rather than waiting in one long call. Some jobs may fail or be held. Report
the counts, and do not resubmit failed jobs yourself.

When the jobs are done, the tool reports the combined cross section. Also note
the spread across jobs. If one job's cross section is far from the others, look
at its log before you use it.

::::::::::::::::::::::::::::::::::::: challenge

## Challenge: the second submission

The agent submits the production, then calls the submit tool again. This time
the tool returns a new cluster id and says "submitted". What went wrong, and
what should you do?

:::::::::::::::::::::::: solution

The duplicate submission was not refused, so there are now two sets of jobs
writing the same events, with the same seeds. Stop the agent. Tell your
instructor, and do not use either set's cross section until the duplicate jobs
are removed. The cause is probably a tool or a condition the tool does not
check. It is a problem to report, not one to fix by hand.

:::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- Get a yes from a person before any large submission.
- A second identical submission must be refused. Check the message.
- Combined cross section and per-job spread are both part of the result.

::::::::::::::::::::::::::::::::::::::::::::::::
