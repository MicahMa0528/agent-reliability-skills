---
name: approval-prompt-planning
description: Plan paired-device control and batch sends around expiring approval prompts by checking real device and pending-approval state, retrying failed connections before reporting offline, offering longer authorization up front, and batching each round into as few approvals as possible.
license: MIT
---

# Plan Work Around Approval Prompts

## Check the real state before naming a block

- Check the device, app, browser window, and any pending approval before telling the user work is stuck. A timeout alone does not prove the device is offline, unauthorized, or waiting on the user.

- Treat an offline or stuck claim from a scheduled run, worker, or subagent as a claim to verify, not a fact to relay. Re-check the device yourself in the delivering turn through a route independent of the failed attempt before you report it to the user.

- Retry a failed connection or scan at least three times with a short pause between attempts before you call the device offline or the work stuck, unless the user or the system told you to stop. This retry count covers connection attempts that spend no approval, and the expired prompt stop rule below still governs attempts that do.

- Name the exact layer that failed, such as the device, the browser extension, the app window, the mirroring link, or the account login. Do not promote one layer failing into the whole device being offline, and do not invent a cause such as sleep or a closed lid.

- Separate the states in your report. Name whether the device is unreachable, control is paused, a prompt is waiting, a prompt expired, or a permission is missing, and say what you checked.

- Check an already authorized paired device or synced source before asking the user to connect the same service again. Ask for a new connection only after the existing route has actually failed for a permission reason.

- State a resume condition exactly as the tool or documentation gives it, including which device or app the user must act from. Do not let the user guess that a message from another surface will count.

## Budget the approvals before the first prompt

- Estimate the rounds before starting work that needs repeated approval, such as a conducted conversation on a paired device or a batch of sends that each need a card. Tell the user the expected cadence before the first prompt appears.

- Offer the longest authorization the surface supports at the start of a multi-round task, not after the user complains. For computer control, point to the longest authorization setting the host app offers when it fits, and let the user decide.

- Never try to approve your own prompt or change the approval setting yourself. Give the shortest exact steps when only the user can set it, then continue once they confirm.

- Prepare everything before triggering a prompt. Settle recipients, message text, question order, files, and the fallback first, so the approval window is spent executing rather than composing or chatting about status.

- Plan batch sends around both the approval cadence and any daily platform cap. Check the sent log and pending items first, chunk the batch by day when a cap applies, and tell the user how many prompts the chunk will need.

## Spend each approval on a full round

- Batch one round into as few calls as the tool allows. Combine opening, reading, acting, and verifying in one approved sequence instead of spending separate approvals on switching windows, screenshots, and status checks.

- Keep status messages between rounds to one short update. Do not narrate each small step while an approval window is running.

- Verify whether the action took effect before retrying after a timeout or interruption. Read the thread, sent log, or resulting state first, so a retry never duplicates a send.

- Change something before retrying an expired prompt. Enlarge the batch, wait until the user is at the device, or move to a longer authorization, rather than asking the user to catch the same prompt again.

- Stop after a second expired prompt on the same step and park the work with the exact resume condition. Do not loop through repeated identical retries.

- Keep a delegated conversation delegated. Do not hand the user copy and paste text or screenshot relay as the fallback unless they choose it, since that returns the work they asked you to carry.
