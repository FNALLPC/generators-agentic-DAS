---
title: "The physics target"
teaching: 15
exercises: 10
---

:::::::::::::::::::::::::::::::::::::: questions

- What process are we generating, and why remove one diagram class?
- Which settings define the sample?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- State the process, mass, decay and conditions of the sample.
- Explain what removing the t-channel lepton exchange does to the diagrams.
- Write a prompt that states the physics and the stopping rules.

::::::::::::::::::::::::::::::::::::::::::::::::

## The process

We generate pair production of a scalar leptoquark $S_1$ at a 13.6 TeV
collider:

$$pp \to S_1 \bar{S}_1, \qquad M_{S_1} = 1\ \text{TeV}, \qquad S_1 \to u\, e^-$$

The PDG id of $S_1$ is 9000005. The model is the CMS $S_1$ leptoquark UFO
model, which is in the folder your instructors name.

## Removing the t-channel

The leptoquark couples to quarks and leptons, so a quark-antiquark or gluon
initial state can also produce the pair through t-channel lepton exchange. We
remove that exchange, so that production depends only on the QCD coupling. The
sample then isolates the strong production that CMS searches rely on.

This is a change to the diagrams, so the cross section and the diagram count
both change. Check the diagram count in the next episode. If the count does
not drop, the exclusion did not take.

## Conditions

| Setting | Value |
|---|---|
| Era | Run 3, 2022EE |
| Pileup | none |
| Simulation | full simulation (FastSim is not supported by the tools yet) |
| Output | NanoAOD (`NANOAODSIM`) |

Full simulation is the default route through the tools. If your prompt asks for
FastSim, the agent should stop and tell you, not substitute.

## Write the prompt

The task prompt is [files/s1_lq_prompt.md](../files/s1_lq_prompt.md). Read it
before you run anything. It fixes the physics and the human approval gate: the
agent prepares the 40-job submission and waits for your yes.

::::::::::::::::::::::::::::::::::::: challenge

## Challenge: what should a stop look like?

Your prompt says "stop if the grid proxy has less than 72 hours left". The agent
reports that the proxy has 68 hours. What should it do next, and what should you
do?

:::::::::::::::::::::::: solution

The agent should stop and report the remaining time. It should not renew the
proxy itself, and it should not continue to the build. You renew the proxy, then
restart from the first step. The rule exists because a 40-job production can run
past the proxy's end.

:::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- The sample is $pp \to S_1\bar{S}_1$ at 1 TeV with $S_1 \to u e^-$, 2022EE, no pileup, NanoAOD.
- Removing the t-channel changes the diagrams, so it must be checked.
- Write the stopping rules into the prompt. The agent follows them only as far as they are written.

::::::::::::::::::::::::::::::::::::::::::::::::
