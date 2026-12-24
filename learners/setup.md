---
title: Setup
---

This exercise runs on the LPC cluster, with an AI agent on your own laptop. Your
instructors will tell you which agent and which tool server to use, and will
give you the reference cards and the UFO model folder. Do the steps below
before the session.

## Accounts and credentials

- An LPC account with access to the `cmslpcgenmc` machine.
- A Kerberos ticket on the laptop, and `ssh lpc` working without a password
  prompt. Check with `ssh lpc hostname`. It should print `cmslpcgenmc.fnal.gov`.
- A grid proxy on LPC. Check with `ssh lpc voms-proxy-info`. It should have at
  least 72 hours left, or the exercise will stop at its first check.

Do not renew credentials inside the agent. Renew them yourself on the terminal.

## The agent and the tools

- Install the AI coding agent your instructors name, and log in if it needs an
  account.
- Connect it to the heptapod tool server on LPC, as your instructors describe.
- Start the agent in your exercise folder, with the files from the
  [files](../files/) folder copied in. The folder has `AGENTS.md`, which the agent
  reads at startup, and `s1_lq_prompt.md`, the task.
- Ask the agent: "List the heptapod tools you have." You should see the tools
  named in [checks before running](../episodes/checks-before-running.md). If you
  see none, stop and ask your instructors. Do not continue without the tools.

## A working folder on LPC

Make your own folder under your LPC area, for example
`/uscms_data/d2/<your-username>/gen_exercise`. Keep large files out of your LPC
home directory, which has a small quota. Check it with `ssh lpc quota -s`.

:::::::::::::::::::::::::::::::::::::::: discussion

### Checkpoint before the session

- [ ] `ssh lpc hostname` prints `cmslpcgenmc.fnal.gov`, with no password prompt.
- [ ] `ssh lpc voms-proxy-info` shows at least 72 hours.
- [ ] The agent lists the heptapod tools.
- [ ] Your working folder exists on LPC.

::::::::::::::::::::::::::::::::::::::::::::::::::
