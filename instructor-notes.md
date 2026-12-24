---
title: 'Instructor Notes'
---

## Timing

The episode estimates add to about 4 hours 35 minutes, counting both teaching
and exercise time. Much of the wait is the gridpack build and the 40-job
production, so plan a break while those run.

## Before the session

- Check that every learner can run `ssh lpc hostname` with no password prompt.
- Check the grid proxy on LPC. Learners with less than 72 hours will stop at the
  first check. Renew the proxy for them, or ask them to renew it, before the
  session starts.
- Confirm the reference cards (`LQPARAM 1 = 1000`, `YUKS1RR 1 1 = 0.5`,
  `YUKS1LL 1 1 = 0`) and the UFO model folder are on LPC and readable by the
  learners. Give the paths in place of the placeholders in
  [files/s1_lq_prompt.md](../files/s1_lq_prompt.md).
- Make sure the tool server exposes the tools listed in the setup page.
- Decide whether learners submit to Condor, or follow an instructor's
  production. The 40-job submission is the step with the largest grid cost.
  Consider running it once for the group, and having each learner check its
  own outputs.

## The main teaching point

The exercise is about verification. The useful failures are the ones where the
agent's summary sounds right and a file is wrong. The mass check, the diagram
count, the operating-system match and the cut flow are the places this shows up.
Ask learners to open the file for each claim, and to say what they would have
accepted without opening it.

## Known pitfalls to expect

- A gridpack name that says one mass but holds another. Learners should read the
  `param_card.dat` inside the tarball.
- A gridpack built for EL9 used on an EL8 job, which makes no events.
- The MG5 2.9.18 MASS line that stays at its default. The events are the test.
- A duplicate submission that is accepted. This is a tool problem to report, not
  a learner error.
- FastSim is not supported by the tools yet. The prompt asks for full
  simulation, and the agent should say so if it is asked for FastSim.

## Assessment

Use the final table in the checking episode. Give credit for the output paths
and the surprises, not for the numbers alone. A learner who correctly stops at a
failed check has done the exercise.
