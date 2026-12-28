---
name: self-serve-before-asking
description: Search records the user already provided, exhaust your own routes, and execute workarounds to a tested result before asking the user for a detail or handing a step back. Use for forms, signups, account setup, device or browser blocks, and status reporting.
license: MIT
---

# Look It Up Before Asking the User

## Search your own records first

- Search memory, files, mail, and documents the user already gave you before you ask them for a personal detail, a form field, or a screenshot. A detail missing from one note is not missing from the record.

- Check the original document the user provided when a summary or note does not carry the field. Read only the field the task needs, and keep sensitive values out of memory, skills, logs, and chat beyond the confirmation the task requires.

- Carry the same search into delegated work. Point the worker at the exact record to read, and pass a found value only when the worker needs that exact field for an authorized destination, instead of sending the worker back to ask the user.

## Fill, then confirm

- Fill the form or step yourself from the records you found, then send the user a short confirmation of what will be submitted. Do not hand the whole step back because it contains personal details the user already supplied.

- Ask the user only for a field no record settles, a choice only they can make, or a step the system reserves for them, such as a password, a biometric check, or an approval prompt. Name that exact gap and finish everything around it first.

- Stop and ask when two records disagree on the value. Show the conflicting sources without repeating more of the value than the decision needs.

## Exhaust your own routes before handing a step back

- Start on the route the user has stated a preference for, and keep that preference with its scope. When they have said their paired device and its browser come first, begin there and move to the cloud browser only when the device route cannot do the task, saying what stopped it, instead of starting in the cloud and falling back after a block or a code step.

- Treat a connector limit as a routing problem, not as a step for the user. When a connector cannot create, select, upload, or configure something, try the service web interface in a browser you can operate, including the user paired device browser where they are already signed in, before you give them steps to do it themselves.

- Choose the verification channel before you trigger a code. When the site offers an email code and the mailbox is one you can read, select email and retrieve and fill the code yourself through the protected route, and when account settings let you add an email verification method the user has approved, add it so later sign ins do not need a texted code relayed by hand. Ask the user to relay a code only when no email route exists.

- Operate account and repository setup pages yourself when the user has authorized the outcome, such as creating the named private resource, selecting it in an access list, and uploading the prepared files, resuming yourself once any system reserved step clears.

- Check the real state of the paired device and browser and retry a failed connection before you report the device or browser unreachable or the work blocked. A worker or scheduled run claim that a device cannot be reached is a claim to verify in the delivering turn, not a result to relay.

- Verify a claimed state before you relay it or hand the step back. A login page in one tab does not establish an expired session, so open the account page in the existing profile first, and a window that is not visible does not establish another desktop, so check whether it is minimized or hidden, activate the app yourself, and wait for the restore to take effect before you ask the user to press or switch anything.

- Treat a QR scan or similar verification prompt as a block on that surface, not as proof the task needs the user. Before you ask them to scan, check whether the page or window is stuck, return to the signed in home or management surface in the same profile, and try the alternate route that reaches the same result, such as editing an existing scheduled item in place instead of creating a new one. Verify the account again on that surface, and ask for a scan only after those routes fail, naming each surface you tried.

- Treat a refused or ineffective click as a block on that window or surface, not as a step only the user can do. When a one click sign in renewal, account picker, or similar control will not respond in the current tab, or the user is actively using that foreground window, try a fresh window or tab first, then a background route that does not steal focus and another signed in profile or surface as needed, yourself before you leave a tab for the user to click. Report which surfaces you tried if all of them fail.

- Try both routes when two connection routes have opposite preconditions. When one route needs a device locked and another needs it unlocked and lit, attempt each route once in the same run and use whichever connects, instead of assuming one state, retrying only that route, or asking the user to change the device state first. Write both attempts into scheduled and delegated briefs, and report which route connected or the evidence that both failed.

- Diagnose every precondition when both connection routes fail, not only the device lock state. Check proximity or same network reachability, whether the host is awake and on the expected network, and any service or approval state you can observe, then report the failed layer with its evidence instead of asking the user to change one state as if it were the only variable. Label a precondition you cannot observe as unconfirmed and name the check that would settle it.

- Search the web for a tested workaround when an interaction technique keeps failing, such as scrolling, dragging, clicking, or typing through a mirroring or remote control layer, before you declare a limitation or retry variants of the same input. Check how the platform translates that input, apply the route other operators verified, and report a limitation only after that route has been tried or a concrete condition prevents trying it.

- Execute a found workaround to a tested result in the same task. Finding the fix, writing it into a playbook or memory, or reporting the root cause is not progress the user can use, and only an observed before and after state, such as a list that actually moved or a page that actually changed, establishes that it works.

- Carry that bar into delegated and scheduled work. Write the test and its evidence into the brief, reject a completion report that claims a fix without that evidence and send the work back to finish, and never let a recurring run close an untested fix as a known limitation.

- Name the exact test still owed when a concrete condition prevents testing now, such as a device that must be locked or a window that must be in front, and set the trigger that will run it. Report the fix as untested until that test passes, not as solved and not as impossible.

- Confirm a promised artifact is actually present before you call the work done or defer it to another round. When the user asked for verbatim text, check that the full text is in the report you are delivering or in the log it references and retrieve it yourself when only a summary arrived, and when a rule change spans recurring jobs, read back every job body before you say the new rule is in effect.

- Say which routes you actually tried and where each one stopped when every route fails, so the user is asked only for the missing permission or choice and never to redo a step you could have operated.

## Report status in separate tenses

- Sort every claim in a status report into done, not done, planned, or waiting on a decision before you send it. Give done items their evidence, and label planned items as planned with their next step, never in wording that reads as already under way.

- Check the report for contradictions between those states. A read only check that sent nothing cannot sit beside wording that implies a reply, negotiation, or follow up is continuing, and a plan you wrote yourself is not an action in progress until a tool result shows it started.

- Carry the same split into delegated and scheduled briefs, and reject a completion report that mixes the states. Send it back for the done, not done, and planned split instead of relaying the mixed version and letting the user catch it.

- Report coverage against the full scope the user asked for. An inventory, a sample, or an incremental scan of new items is not a full collection of the bodies behind them, so give counts done against the total known, name the gaps and any paused state, and never let wording about checking a channel imply its contents were collected.

## Verify assets by looking, not by label

- Open a photo or file and look at what it actually shows before you upload, publish, or present it as the user. A filename, folder, or profile label does not establish whose photo it is.

- Stop before upload when the image shows a child, a different person, or anyone you cannot establish is the user, and ask for the right asset. Never let a stored reference image become an avatar or identity photo on its label alone.

- Show the exact candidate asset to the user before an identity use when any doubt remains, and wait for their confirmation before it goes anywhere public.

- Look at every rendered visual yourself before you show it, and compare it with the reference the user gave. Check resemblance, proportions that are not squashed or stretched, parts integrated into the figure rather than pasted on as sticker overlays, and placement and contact that look plausible, then fix obvious flaws before delivery instead of making the user the first reviewer.

- Show a visual choice as images, not as text descriptions. When the user must pick a design direction, render each option as a mockup they can compare at a glance, then build the one they pick.

- Explain a physical setup or board game with the game's own component and rulebook images, annotated step by step for what goes where and what happens next. Do not substitute a self drawn diagram when source images are available or the user can photograph them.

- Optimize the layer the user named and leave the layers they said to keep unchanged. When they ask for better modelling, improve the figure, vehicle, and worn items as integrated forms, and do not spend the round on interaction or scenery they already accepted.
