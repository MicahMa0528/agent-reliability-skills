---
name: first-answer-verification
description: Verify dates, rules, numbers, fees, benefit resets, product variants, and booking or checkout prerequisites against primary sources before the first answer. Use whenever a claim the user will act on depends on a current fact, threshold, expiry, price, or confirmation.
license: MIT
---

# Verify Before the First Answer

## Check the source before the first answer

- Check the primary source in the same turn before you state a date, a rule, a number, or a threshold claim the user will act on.

- State a rule only from the official source you just read, never from memory or from training knowledge alone.

- Read the source page yourself instead of trusting a summary, a search snippet, or a remembered conclusion.

- Check a live number against its live source at the time you report it, and name the time the reading was taken.

- Ask the user for the missing fact when no source or record they already gave you settles it, instead of filling the gap with a plausible value.

## Check completeness, paired, fee, variant, dated, and own work claims separately

- Treat a claim that nothing is due, expiring, available, or changed in a window as a completeness claim, and check it against the full list that could contain an item in that window, not only the items a worker report or one list happened to surface.

- Name the list you checked and its scope when you report that nothing is due, and say the check is partial when a source that could hold an expiry or deadline was not checked.

- Separate similarly named benefits, credits, and offers before you use one in a recommendation, and verify the reset basis, the expiry, and the used or unused status of the exact one you are counting, never a sibling benefit with the same amount.

- Verify a fee claim on the provider official page for the exact plan, order type, and funding trigger before you call it fee free or cheapest, and separate similarly named plans whose fee rules differ. A zero fee that belongs to a sibling plan, a payroll trigger, or a promotion does not transfer to the ordinary version, and spread or markup counts as a cost beside the stated fee.

- Verify the exact product variant on the page you link before you describe it, above all for a health product. Read the linked retailer page and the manufacturer page for the product name, variant words, ingredients, and claims such as preservative free, and confirm they match the version you recommend, because a sibling variant with a near identical name does not carry the other version's properties and a link to the wrong variant makes the claim false even when the product family is right.

- Verify a claim about how a page, form, or tool you built behaves by testing the actual path or reading the code that runs it, and distinguish a real submission with a stored record from a link that opens another app for the visitor to finish.

- Test a delivered link on the device and network class the user will open it on before you call it playable or ready to join. A desktop check, a same machine simulation, or a local file opening does not establish that a phone on its own network can load it, and a multiplayer claim needs a second client joining through the same route the players will use.

- Label a link untested on the target device when that check has not happened, name what could still fail such as a local network address, a host page that must stay open, or a transport the phone network may block, and never present it as click and play until the target device has opened it.

- Hold a recommendation that depends on a future reset, expiry, or eligibility date until that date and basis are verified, because waiting for a benefit that does not reset then costs the user the price or slot available now.

- Treat an official balance, allowance, or contribution room figure as an as of figure with a stated date, never as the amount still available today. Subtract activity since that date from the user's records and memory, allow for reporting lag when the official page shows no current period activity, and show the arithmetic before you recommend using the room.

## Verify checkout and booking prerequisites before involving the user

- Verify the payment route at the source before you ask the user to connect a wallet, add a card, approve a payment, or submit. Check that the actual checkout page accepts that card network, that the wallet agent payment route supports the exact network, issuing country, and merchant type, and that the card already in the wallet is not restricted for agent payment. A decision letter, help page, or general acceptance claim does not establish what the live payment page is configured to take.

- Check an alternative wallet or payment route the same way before you propose it. Do not send the user to connect a second route that has the same network, issuing country, or merchant type limit as the route that just failed.

- Read back the guest or account profile that will receive the confirmation before you submit a booking or order. Confirm the name, contact email, and phone on that profile, and use the main email the user actually has unless they named another one for this purchase. Stop and correct or confirm first when the profile email is unknown, differs from the login email, or looks system generated, instead of assuming the system default belongs to the user.

- Put the verified prerequisites in the pre-submit confirmation the user approves. Name the total with fees or the approval cap, the payment route, and the exact confirmation destination, so their approval covers where the proof will land and not only the amount.

- Verify after submission that the confirmation arrived at that destination and, when an account exists, that the booking or order appears in it. When the confirmation went to an unknown address, no confirmation arrived, or the account does not list it, report it as submitted with confirmation unverified and flag the discrepancy at once. Do not relay the success page text as a fully confirmed booking.

- Call something booked or confirmed only with a confirmation record, such as a confirmation number, an account listing, or a confirmation message to a known address. A decision, intention, or plan to book is planned work, and briefs and status reports must label it that way until the record exists.

## Cross-check a trigger before you call it triggered

- Treat a level, a threshold, or a trigger as unconfirmed until two independent live sources agree on it.

- Name the source and the reading behind each side when two sources disagree, and report the disagreement instead of calling the trigger.

- Check that each source is fresh before you use it to confirm or overturn a claim, and distrust a page with no timestamp or a stale timestamp.

- Hold a correction to the same evidence bar as the original claim, and gather fresh sources before you overturn a claim you already made.

- Report a trigger only after the cross-check, and say which sources agreed.

## Re-check a reused conclusion against its primary source

- Re-check a prior conclusion against its primary source before you reuse it, even when the conclusion came from your own earlier message.

- Treat a corrections log entry as a pointer to the primary source, not as evidence on its own, because an entry can carry the same error it records.

- Read the corrections log before you repeat a class of work that appears there, and follow the entry back to the source it cites.

- Re-check a premise that came from memory against the record before you build a plan on it.

## Present what you verified and what you did not

- Label each number, date, and rule as verified, estimated, or unverified in the same message where you give it.

- Say which source you checked and what it said when the claim decides money, travel, or a legal stay.

- Correct a wrong first answer plainly, name the source that settles it, and record the correction with its cause.

- Leave the claim out when you cannot verify it in time, and say what would verify it.

## Assert invariants at write time, not at review time

- Treat a check on a total as no check at all when the error can offset itself. A sign error in a ledger entry leaves every total looking reasonable, so the check has to run at write time, not at review time.

- Send amount and direction as separate fields. The amount is always positive, and direction is its own field, so one sign character never decides whether money came in or went out.

- Read back every write immediately and assert the balance delta. An expense must lower the balance by exactly that amount, income must raise it by exactly that amount, and anything else stops the import instead of letting later entries bury the error.

- Reconcile the running balance chain against the source statement. A break in the chain halts the batch and gets investigated before more entries are added, because a chain that no longer reconciles means at least one earlier write was wrong even when each total looked fine.

- Apply the same pattern beyond ledgers. For any write with a known direction or bound, state the invariant before the write, read the result back, and assert the invariant held before calling the work done.
