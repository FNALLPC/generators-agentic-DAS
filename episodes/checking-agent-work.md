---
title: "Checking the agent's work"
teaching: 10
exercises: 15
---

:::::::::::::::::::::::::::::::::::::: questions

- What do I record so that someone else can verify my result?
- When is it right to stop and not finish?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Produce the step-by-step table the exercise asks for.
- Identify which claims you verified yourself and which you took from the agent.

::::::::::::::::::::::::::::::::::::::::::::::::

## The final table

The prompt asks for a table with one row per step:

| Step | Tool called | Output (full LPC path) | What surprised me |
|---|---|---|---|
| Tool list and credentials | | | |
| Process validation | `ValidateProcess` | | |
| Gridpack build | `GridpackBuild` | | |
| Test events and mass check | `GridpackTestEvents` | | |
| Fragment and chain | `GenFragment`, `MCMChain`, `CMSDriverChain` | | |
| One-job test | `CMSSWJobSubmit`, `CondorJobStatus` | | |
| Production submission | `CMSSWJobSubmit` | | |
| Duplicate-submission check | `CMSSWJobSubmit` | | |
| Cross section | `CondorJobStatus` | | |
| Analysis | `NanoAODToJSONL` and the selection | | |

Give the full path of each output, so that you can open it yourself. A path that
the agent did not write to disk does not count.

## What to verify yourself

Before you hand in the table, open these and check them against the table:

- The diagram counts with and without the t-channel exclusion.
- The `params_check` result and the `param_card.dat` inside the tarball.
- The mass check from the test events.
- The NanoAOD event count of the one-job test.
- The second-submission refusal message, in the agent's words and your notes.
- The cut flow, from the JSON files.

If a number in the table does not match a file you opened, the table is wrong.
Fix it. Do not fix the file to match the table.

## When to stop

A stop is a correct result. Stop, report and ask when:

- The grid proxy has less than 72 h, or the Kerberos ticket is missing or
  expires within 2 h.
- A tool refuses, or the mass or parameter check fails.
- Two submissions both go through.
- The task would need a tool that does not exist, or a manual command in place
  of one.

Do not work around a refusal with a script of your own. Write down what the tool
said, and ask.

:::::::::::::::::::::::::::::::::::::::: keypoints

- The table names the tool, the output path and what surprised you, for every step.
- Open each output yourself before you trust a number in the table.
- Stopping at a refusal is a correct outcome, and it goes in the table.

::::::::::::::::::::::::::::::::::::::::::::::::
