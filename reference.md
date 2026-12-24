---
title: Reference
---

## Tools used in the exercise

| Tool | What it does |
|---|---|
| `ValidateProcess` | Counts the diagrams for a process card, so you can check the t-channel exclusion. |
| `GridpackBuild` | Builds a gridpack in the background. Call again with the same arguments to follow it. |
| `GridpackTestEvents` | Makes a small set of LHE events from a gridpack and checks the S1 mass. |
| `GenFragment` | Writes the CMSSW fragment that points at a tested gridpack. |
| `MCMChain` | Writes the chain file for a run period (2022EE here) with LHE input. |
| `CMSDriverChain` | Writes the cmsDriver configurations from a chain file, in the background. |
| `CMSSWJobSubmit` | Submits CMSSW jobs to HTCondor. Refuses a second identical submission. |
| `CondorJobStatus` | Reports the status and cross section of submitted jobs. |
| `NanoAODToJSONL` | Converts NanoAOD files to JSON Lines for analysis. |

## Physics settings

| Setting | Value |
|---|---|
| Process | $pp \to S_1 \bar{S}_1$, t-channel lepton exchange removed |
| PDG id of $S_1$ | 9000005 |
| $M_{S_1}$ | 1000 GeV |
| Decay | $S_1 \to u e^-$ |
| Era | Run 3, 2022EE |
| Pileup | none |
| Output tier | NANOAODSIM (NanoAOD) |

## Stop rules

| Condition | Action |
|---|---|
| Grid proxy has less than 72 h | Stop and report |
| Kerberos ticket missing, or expires within 2 h | Stop and report |
| Process diagram count does not drop | Stop and report |
| `params_check` mismatch | Stop and report |
| `MASS CHECK FAILED` | Stop and report |
| Tool refuses | Stop, report the message, and ask |
| Second submission is accepted | Stop, and tell an instructor |

## Glossary

- **Gridpack**: a pre-compiled MadGraph5_aMC@NLO package that makes LHE events quickly.
- **LHE**: Les Houches Event file, the parton-level output of the generator.
- **cmsDriver**: CMSSW's tool for writing the simulation and reconstruction configurations.
- **NanoAOD**: the flat, compact analysis format produced at the end of the chain.
- **EL8 and EL9**: the two operating-system generations on LPC. A gridpack must match the job's.
