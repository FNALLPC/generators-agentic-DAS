---
title: "Checks before running"
teaching: 10
exercises: 10
---

:::::::::::::::::::::::::::::::::::::: questions

- What must be true before any job starts?
- When does the agent have to stop?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Confirm the tool list and the grid proxy on LPC.
- Apply the two different time rules: grid proxy and Kerberos ticket.

::::::::::::::::::::::::::::::::::::::::::::::::

## The tool list

Ask the agent to list the heptapod tools it has. You should see at least
`ValidateProcess`, `GridpackBuild`, `GridpackTestEvents`, `GenFragment`,
`MCMChain`, `CMSDriverChain`, `CMSSWJobSubmit`, `CondorJobStatus` and
`NanoAODToJSONL`. If a tool is missing, stop. Do not write the step by hand
instead.

## Credentials on LPC

Check these yourself, on the LPC machine:

```bash
ssh lpc klist
ssh lpc voms-proxy-info
```

`klist` shows your Kerberos ticket. `voms-proxy-info` shows your grid proxy
and its time left. The two have different rules:

| Credential | Stop if |
|---|---|
| Grid proxy | less than 72 h remain |
| Kerberos ticket | missing, or expires within 2 h |

FNAL Kerberos tickets last at most 26 hours, so a ticket that is a day old is
normal. Do not renew either yourself. Tell your instructor or renew it yourself
on the terminal, then restart the agent.

:::::::::::::::::::::::::::::::::::: callout

## Why a short proxy matters

A gridpack build and a 40-job production can take hours. A proxy that expires in
the middle has the jobs fail with authentication errors, and you find out late.
The 72-hour rule is for the grid proxy only.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge

## Challenge: the ticket

`klist` shows a Kerberos ticket that expires in 90 minutes. The grid proxy has
200 hours left. Can the agent start the gridpack build?

:::::::::::::::::::::::: solution

No. The Kerberos ticket expires within 2 hours, so the agent must stop. The grid
proxy rule does not change this. Renew the Kerberos ticket and restart the
check. The agent should not renew it itself.

:::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: keypoints

- Check the tool list and both credentials before any build.
- The grid proxy must have at least 72 h. The Kerberos ticket must not expire within 2 h.
- The agent stops and reports. It does not renew credentials.

::::::::::::::::::::::::::::::::::::::::::::::::
