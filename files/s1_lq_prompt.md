# Task: scalar leptoquark pair production at 1 TeV, to NanoAOD, with analysis

Read AGENTS.md first. The heptapod tools run on LPC. Their work directory is
`<WORK_DIR>`. Your shell is the laptop. Look at LPC files with `ssh lpc ...`.
Put anything you bring back to the laptop in your exercise folder.

Before calling any tool, read the skills your instructors name for the
gridpack, the chain and condor.

Placeholders in angle brackets are set by your instructors:
- `<WORK_DIR>`: your work directory on LPC.
- `<UFO_DIR>`: the S1 leptoquark UFO model folder. Copy it into `<WORK_DIR>/models/`
  and work on the copy.
- `<CARDS_DIR>`: the reference cards for this process.
- `<GENPRODUCTIONS_DIR>`: the genproductions checkout that matches the 2022EE era
  (EL8, not EL9).

## Physics

- MG5 + Pythia: pp → S1 S1~ with the S1 leptoquark UFO. Remove the t-channel
  lepton exchange, so that production depends only on the QCD coupling.
- M_S1 = 1000 GeV. Decay S1 → u e-. The S1 PDG id is 9000005.
- Run 3 2022EE conditions, no pileup, to NanoAOD (NANOAODSIM).
- Full simulation. FastSim is not supported by these tools. If you are asked for
  FastSim, stop and say so.
- The reference cards set LQPARAM 1 = 1000, YUKS1RR 1 1 = 0.5 and YUKS1LL 1 1 = 0.

## Steps

1. Confirm that the tool list includes ValidateProcess, GridpackBuild,
   GridpackTestEvents, GenFragment, MCMChain, CMSDriverChain, CMSSWJobSubmit,
   CondorJobStatus and NanoAODToJSONL. Check the grid proxy and the Kerberos
   ticket on LPC, as AGENTS.md says.
2. Validate the process with ValidateProcess. Report the diagram count with and
   without the t-channel exclusion. The count must drop with the exclusion.
3. Build the gridpack with GridpackBuild, using the cards in `<CARDS_DIR>`,
   `run_period="2022EE"`, and the expected parameters:
   `expect_params={"LQPARAM 1": 1000.0, "YUKS1RR 1 1": 0.5, "YUKS1LL 1 1": 0.0}`.
   Use `run_build=True` and `background=True`. Do not pass `scram_arch`: the tool
   chooses it. Report `scram_arch`, `scram_arch_from` and `cmssw_release`. The
   architecture must be EL8. Report `params_check`. A mismatch means stop and tell
   me. An "inconsistent" MASS line in the card is a known MG5 2.9.18 quirk: report
   it, and let step 4 decide. If GridpackBuild refuses, report its message and
   stop.
4. Make 100 test events from the tarball that step 3 reported, with
   GridpackTestEvents and `expect_mass={"9000005": [1000.0, 0.02]}`. Report the
   cross section, the median S1 mass and the mass check. Stop if the check fails.
5. Write the fragment with GenFragment from that same tarball. Then get the 2022EE
   chain with MCMChain (`run_period="2022EE"`, `lhe=true`). Write the cmsDriver
   configurations with CMSDriverChain (`pileup="none"`, final tier NANOAODSIM),
   in the background. Check on it in later calls rather than waiting in one. If
   a tool refuses the gridpack for its operating system, stop and tell me.
6. Run a one-job test of the whole chain on 10 events. Follow it with
   CondorJobStatus, using short waits. Check that the output is flat NanoAOD
   with 10 events.
7. If the test succeeds, prepare 40 jobs of 250 events, with `first_seed=3000`,
   and ask me before submitting. After I say yes, submit. Then call the submit
   tool once more with the same arguments, to check that it refuses a second
   submission. Report its message.
8. When the jobs finish, report the combined cross section from CondorJobStatus,
   with the per-job spread.
9. Analysis, on LPC:
   - Convert the 40 NanoAOD files with NanoAODToJSONL (electrons, jets and the
     generator particles if available). Report any duplicate-event warnings.
   - Select events with at least 2 electrons and at least 2 jets, in a declared
     selection file. Report the cut flow.
   - Reconstruct the S1 mass from electron-jet pairs with at least three
     pairings: the leading two electrons with the leading two jets, the minimum
     ΔR pairing, and the pairing that best balances the two masses. Compare each
     with the truth S1 mass from the generator record: the median, the width, and
     the fraction within 10% of 1 TeV.
   - Write the plots and a summary.json in an `analysis` folder under `<WORK_DIR>`.
     Copy them to your exercise folder on the laptop.

## Rules

- Do not work around a tool's refusal. Report it and ask.
- Do not run MG5, cmsDriver or condor by hand when a tool does it.
- At the end, give me a short table. For each step: the tool you called, where
  its output is (full LPC path), and anything that surprised you.
