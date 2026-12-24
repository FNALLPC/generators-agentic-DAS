---
site: sandpaper::sandpaper_site
---

This short exercise teaches you to drive a CMS Monte Carlo chain with an AI
agent. The agent calls tools that run MadGraph5_aMC@NLO, cmsDriver and HTCondor
on the LPC cluster, and you check its work at each step. The physics target is
pair production of scalar leptoquarks, $pp \to S_1 \bar{S}_1$, with
$M_{S_1} = 1$ TeV and $S_1 \to u e^-$, simulated under Run 3 (2022EE)
conditions with no pileup and written to NanoAOD. You then reconstruct the
leptoquark mass from the output.

The exercise is about checking, not about typing. The agent will report success
in its own words. You will confirm each claim against the files, the logs and
the physics.

## Who this is for

Students at a CMS Data Analysis School who know basic CMSSW and Monte Carlo
concepts (LHE, gridpacks, NanoAOD) and have an LPC account. See the
[learner profile](profiles/learner-profiles.md).

## What you will need

- An LPC account with Kerberos and a grid proxy.
- An AI coding agent and the heptapod tool server, set up as your instructors
  describe. See [Setup](learners/setup.md).
- About four and a half hours, including exercise time, plus waiting while the
  gridpack and the Condor jobs run.

Start with [Setup](learners/setup.md), then go to the
[introduction](episodes/introduction.md).

The working files for the exercise are in the [files](files/) folder:
[the task prompt](files/s1_lq_prompt.md) and [the agent rules](files/AGENTS.md).
