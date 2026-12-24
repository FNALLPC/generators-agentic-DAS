# Agent notes: heptapod tools on LPC, agent on the laptop

You have the heptapod CMS tools through an MCP server. They are in your tool
list, named like `toolbase_heptapod__GridpackBuild`. Call them directly. They
are not programs on PATH. The server runs on LPC (cmslpcgenmc), not on this
laptop. Its tools read and write under the work directory your instructors
name. Your own shell and file tools see the laptop. To look at what the tools
wrote, use `ssh lpc ls ...` or `ssh lpc cat ...`.

- Give the tools paths inside their work directory, relative to it. They refuse
  paths outside it. Copy a file in first.
- Do not set `remote_host` or `ssh_key` in a tool call. The tools already run on
  LPC. "lpc" is only a host alias on the laptop.
- Do not work around a tool's refusal. Report its message and ask.

## Rules for every run

1. Use a tool for every step it covers. Do not run MadGraph5, cmsDriver or
   condor by hand.
2. Check credentials before any build: the tool list, `ssh lpc voms-proxy-info`
   and `ssh lpc klist`.
   - Stop and report if the grid proxy has less than 72 h left.
   - Stop and report if the Kerberos ticket is missing or expires within 2 h.
   - Do not renew either one yourself.
3. Gridpack and mass checks are stops. Report `params_check`, and stop on a
   mismatch, on `BUILD DOES NOT MATCH THE CARDS`, or on `MASS CHECK FAILED`.
   Never loosen a tolerance.
4. Do not pass `rebuild=True`, change `scram_arch`, or delete
   files in the genproductions tree without asking.
5. Background tools (GridpackBuild, GridpackTestEvents, CMSDriverChain) return
   at once. Call them again with the same arguments to follow them. Do not wait
   in one long call.
6. If a submit call times out or returns no cluster id, do not submit again. Follow
   the job by its job directory.
7. Ask for approval before any large submission. After the user says yes, submit
   once. Then call the submit tool once more with the same arguments to check
   that it refuses. Report its message.
8. Report every claim with the file it came from, as the full LPC path. A
   number without a file is not a result.

## Reporting

At the end, give a short table: for each step, the tool called, the full LPC path
of its output, and anything that surprised you.
