---
title: "Introduction: who does what"
teaching: 15
exercises: 5
---

:::::::::::::::::::::::::::::::::::::: questions

- What does an AI agent do in a Monte Carlo chain, and what do you still do?
- Which parts of the work run where?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Describe the split between the agent, the tools, the LPC cluster and you.
- Explain why every claim the agent makes needs a check against a file.

::::::::::::::::::::::::::::::::::::::::::::::::

## Three places, three roles

Your laptop runs the AI agent. The agent reads your instructions and decides
which tools to call. The tools run on an LPC machine (cmslpcgenmc), where they
use the CMSSW release, MadGraph5_aMC@NLO, cmsDriver and HTCondor. Your
instructions are in a text prompt. The files the tools write sit on LPC
storage, so you look at them with `ssh lpc ls` and `ssh lpc cat`.

```
you ──> agent (laptop) ──> tool server (LPC) ──> MG5 / cmsDriver / Condor
                 ^                                      |
                 └──────── result: a path, a number ────┘
```

The agent does the bookkeeping: it orders the steps, passes the arguments and
reads the logs. It is not an authority on the physics. Its summary can be wrong
in the same way a student's first draft can be wrong.

## The rule for this exercise

Do not accept a result because the agent says it passed. For each step, open
the file the tool named and check one number that could have gone wrong. The
episodes name that number. In the mass-check episode, the file name said
1 TeV and the events said 650 GeV.

:::::::::::::::::::::::::::::::::::: callout

## Why a tool, not a script?

The tools refuse things that would waste grid time: a second submission of the
same job, a gridpack for the wrong operating system, a grid proxy about to
expire. A refusal is information. Report it and ask. Do not reach around it
with a hand-written command.

::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- The agent plans and calls tools. The tools do the physics work on LPC.
- You check the output files, not the agent's summary.
- A refusal from a tool is a stop-and-ask point.

::::::::::::::::::::::::::::::::::::::::::::::::
