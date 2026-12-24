# Agentic Monte Carlo Generation: Leptoquark Pairs to NanoAOD

A Software Carpentry-format short exercise for CMS Data Analysis School students.
An AI agent drives the LPC Monte Carlo tools (MadGraph5_aMC@NLO, cmsDriver,
HTCondor) to make scalar leptoquark pair production events at 1 TeV, from a
gridpack to NanoAOD, and then reconstructs the leptoquark mass. The lesson is
mainly about checking the agent's work against the files it produces.

The lesson is built with [The Carpentries Workbench](https://carpentries.github.io/sandpaper-docs).
The rendered site is served from the `gh-pages` branch.

## Contents

- `index.md`: overview and prerequisites
- `learners/setup.md`: accounts, credentials and the agent setup
- `episodes/`: nine episodes, from the physics target to the analysis
- `files/`: `s1_lq_prompt.md` (the task prompt) and `AGENTS.md` (rules for the agent)
- `instructors/instructor-notes.md`: timing, prerequisites and known pitfalls

## Building the site locally

Follow the instructions in the [Workbench documentation](https://carpentries.github.io/sandpaper-docs/),
then run `sandpaper::build_lesson()` in R, or open the repository in the
devcontainer.

## Licence

Content is licensed under [CC-BY 4.0](LICENSE.md). See [CONTRIBUTING.md](CONTRIBUTING.md)
and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
