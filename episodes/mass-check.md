---
title: "The mass check: trust the events"
teaching: 15
exercises: 15
---

:::::::::::::::::::::::::::::::::::::: questions

- How do I know that a gridpack makes the mass I asked for?
- Why is a file name not evidence?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Make 100 test events with `GridpackTestEvents`.
- Compare the median S1 mass from the events with the expected 1 TeV.

::::::::::::::::::::::::::::::::::::::::::::::::

## Make test events

`GridpackTestEvents` runs a small number of events from the gridpack and
reports three things: the cross section, the median S1 mass and a mass check.
Ask the agent to pass the expected mass:

```
expect_mass = {"9000005": [1000.0, 0.02]}
```

This says: the particle with PDG id 9000005 should have a median mass of
1000 GeV, and the second number, 0.02, is the tolerance the tool applies. Use
the value as written. If the check fails, the tool prints `MASS CHECK FAILED`:
stop. Do not change the tolerance to make it pass.

The tool records every test, passed or failed, against the tarball's path,
size and time stamp. The later chain step refuses any gridpack without a
passing test. You cannot skip this check by going on.

## A real failure from this workflow

An earlier gridpack had a name that said `M1000`, but it was built at 650 GeV.
Its name was right and its contents were wrong. The mass check caught it. If the
agent had passed the name to the next step, the whole sample would have been at
the wrong mass.

Read the mass from the right place. The `param_card.dat` that counts is the one
inside the tarball, `process/madevent/Cards/param_card.dat`. A copy left in the
genproductions tree is the model's default and can show the wrong values, so an
agent that reads that copy can wrongly conclude that a correct build is wrong.

The lesson is simple: the mass comes from the events, and the card inside the
tarball. The file name, the prompt and the agent's summary do not count as
evidence.

:::::::::::::::::::::::::::::::::::: challenge

## Challenge: read the output

Suppose a test (these numbers are made up for practice) reports a cross section
of 0.21 pb, a median S1 mass of 1,012 GeV, and a mass check that passes. Is the
sample good enough to go on?

:::::::::::::::::::::::: solution

For the mass, probably yes: 1,012 GeV is 1.2% from 1,000 GeV, and the tool's
2% tolerance applies to the check it reports, so read its verdict rather than
your own arithmetic. The cross section is a separate number that you should
write down, because the final report asks for it. A passing test on 100 events
only says the gridpack makes the right mass; it says nothing about the
production sample, which you still have to check.

:::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- `GridpackTestEvents` gives the cross section, the median S1 mass and a mass check.
- The mass check is a stop condition. Do not loosen the tolerance.
- The events, not the file name, are the evidence of the mass.

::::::::::::::::::::::::::::::::::::::::::::::::
