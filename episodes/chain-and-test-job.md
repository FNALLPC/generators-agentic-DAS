---
title: "The chain and a one-job test"
teaching: 20
exercises: 20
---

:::::::::::::::::::::::::::::::::::::: questions

- How does a gridpack become a full simulation and NanoAOD?
- Why run one 10-event job before anything large?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Follow the steps from gridpack to fragment, chain and cmsDriver configurations.
- Run a one-job test on 10 events and check that the output is flat NanoAOD.

::::::::::::::::::::::::::::::::::::::::::::::::

## From gridpack to configurations

Each step below uses the output of the one before it.

1. `GenFragment` writes the CMSSW fragment that points at the gridpack. It
   refuses a tarball that has no passing test record, which is why the mass
   check must come first.
2. `MCMChain` with the 2022EE run period and LHE input writes a chain file under
   `chains/`. The chain file records each step of the CMS production.
3. `CMSDriverChain` reads the chain file and writes the cmsDriver configurations,
   with `pileup="none"` and the final tier `NANOAODSIM`. It runs in the
   background, so call again to follow it rather than waiting in one call.

If `CMSDriverChain` refuses the gridpack because of its operating system, stop
and report it. Do not change the operating system yourself.

## The one-job test

Run the whole chain on 10 events, one job, with `CMSSWJobSubmit`. Then follow it
with `CondorJobStatus`, using short waits. If a submit call times out or does
not return a cluster id, do not submit again. Follow the job by its job
directory instead. A second submission would make a duplicate job.

When the job finishes, check the output:

- It is NanoAOD, with `Events` and the usual collections.
- It has 10 events.
- If the generator particles are stored, the leptoquark mass is near 1 TeV.

:::::::::::::::::::::::::::::::::::: callout

## Why one job first

Each production job can cost hours of grid time. A 10-event test shows the whole
chain works in a few minutes. Most failures (wrong operating system, missing
card, bad fragment) appear here, cheaply.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Challenge: the job log

The one-job test returns status "finished", with no error. The output file is
present, but it has zero events. What do you check, and what does this tell you?

:::::::::::::::::::::::: solution

"Finished" means the job ran, not that it produced events. Check the event count
in the output, and look in the job log for the gridpack's architecture. A
gridpack built for the wrong operating system makes no events and can still
finish cleanly. Report it as a failed test. Do not go on to the 40-job
production.

:::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- `GenFragment`, then `MCMChain`, then `CMSDriverChain`: each builds on the last.
- Run one 10-event job before a large production.
- "Finished" does not mean "has events". Check the file.

::::::::::::::::::::::::::::::::::::::::::::::::
