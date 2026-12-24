---
title: "Validate the process and build the gridpack"
teaching: 20
exercises: 15
---

:::::::::::::::::::::::::::::::::::::: questions

- How do I know the t-channel exclusion took effect?
- What does a gridpack contain, and what does its parameter check tell me?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Compare diagram counts with and without the t-channel exclusion.
- Read a gridpack build's parameter check and decide whether to continue.

::::::::::::::::::::::::::::::::::::::::::::::::

## Validate the process

Ask the agent to run `ValidateProcess` on the process card, first with the
t-channel exclusion and then without it. Record both diagram counts.

```
with exclusion:    N_with
without exclusion: N_without
```

The count with the exclusion must be smaller. If it is the same, the exclusion
did not apply, and the physics is wrong. Stop there.

## Build the gridpack

A gridpack is a pre-compiled MadGraph5_aMC@NLO package. It makes LHE events
quickly, so every job can reuse it. `GridpackBuild` runs in the background:
call it once to start, and call it again with the same arguments to follow the
build. Pass the expected parameters:

- `LQPARAM 1` = 1000 (mass in GeV)
- `YUKS1RR 1 1` = 0.5
- `YUKS1LL 1 1` = 0.0

These are the couplings in the reference cards that your instructors provide.
Do not change them to get a result you expected.

When the build finishes, the tool returns a `params_check`. Read it. A mismatch
means the gridpack has different parameters from the ones you asked for. Stop
and tell your instructor.

:::::::::::::::::::::::::::::::::::: callout

## A known quirk

With MadGraph 2.9.18, the derived MASS line in the card can stay at its default
after you set `LQPARAM 1`, so the tool may report it as inconsistent. In the
reference build the events were at 1000 GeV. Report the line, and let the mass
check in the next episode decide.

A build refusal, such as "an earlier build is in the way", is also a stop. Do
not pass `rebuild=True` or delete files in the genproductions tree without
asking your instructor. Changed cards mean a new build, and that is a decision
for you to make.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Challenge: the operating system

The build reports `scram_arch = el9_amd64_gcc11`. The 2022EE jobs run on EL8.
What happens to the gridpack, and what should the agent do?

:::::::::::::::::::::::: solution

A gridpack built for EL9 makes no events on an EL8 job. The job can finish
without an error and still produce nothing, so you must check the event count to
see it. The agent should use a gridpack
built with the EL8 architecture (here `el8_amd64_gcc10`), and it should report
the mismatch. It should not build an EL9 tarball and hope it works.

:::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- The diagram count must drop when the t-channel is excluded.
- `GridpackBuild` runs in the background: call it again to follow it.
- Check `params_check`. A mismatch is a stop.
- The gridpack's operating system must match the job's.

::::::::::::::::::::::::::::::::::::::::::::::::
