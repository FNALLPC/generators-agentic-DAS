---
title: "Analysis: reconstruct the leptoquark mass"
teaching: 25
exercises: 25
---

:::::::::::::::::::::::::::::::::::::: questions

- How do I get from NanoAOD to a leptoquark mass?
- Which electron and jet pairing gives the right mass, and how do I know?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Convert NanoAOD to JSON Lines with `NanoAODToJSONL` and check for duplicate events.
- Apply a declared selection and report its cut flow.
- Compare three pairings for the reconstructed S1 mass against the truth.

::::::::::::::::::::::::::::::::::::::::::::::::

## Convert and check

`NanoAODToJSONL` converts the 40 NanoAOD files into text, one event per line,
with electrons, jets and (if available) generator particles. Ask the agent to
report any duplicate-event warnings. Duplicates mean the same event appears in
two files. That can happen when seeds overlap, and it inflates the sample. If
you see them, stop and check the seeds before going on.

## Select events

Write the selection in a declared file, not in the agent's head. The selection
used here is at least two electrons and at least two jets. Ask for the cut flow:
the number of events after each cut.

A cut flow is a table: each row is a cut, with the events remaining. Check that
each number is less than or equal to the one above it. If a later row is larger,
the bookkeeping is wrong.

## Three pairings

The S1 decays to an up quark and an electron, so an event has two electron-jet
pairs. Reconstruct the mass with three ways of choosing the pairs:

1. The leading two electrons with the leading two jets.
2. The pairing with the smallest $\Delta R$ between each electron and jet.
3. The pairing that best balances the two masses, so that $m_1 \approx m_2$.

For each pairing, compare the reconstructed mass with the truth S1 mass from the
generator record. Report three things: the median, the width, and the fraction
of events within 10% of 1 TeV.

:::::::::::::::::::::::::::::::::::: callout

## Which pairing is right?

None of the three is always right. Pairing 1 uses the momentum ordering, pairing
2 uses geometry, and pairing 3 uses the expectation that the two masses are the
same. Report all three. Do not pick the one with the best number and call it
the answer without saying so.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Challenge: the cut flow

The cut flow shows 4,000 events after the electron cut, and 4,400 after the jet
cut. Is this possible, and what would you check?

:::::::::::::::::::::::: solution

No. A later cut cannot add events, so the count should fall or stay the same.
Something is wrong in the bookkeeping: maybe the jet cut was applied to a
different file, or the numbers were copied from another run. Check the counts
from the same JSON files, not from the agent's summary.

:::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- Convert, then check for duplicate events before anything else.
- A cut flow can only go down from one row to the next.
- Report all three pairings, with the median, width and the 10% fraction.

::::::::::::::::::::::::::::::::::::::::::::::::
