---
name: social-account-identity-gate
description: Verify the exact social account with two identifiers before reading, posting, or editing, stop on mismatch instead of logging out or switching, and keep remediation edits inside the exact remove and keep boundary. Use whenever a user has more than one account on a service.
license: MIT
---

# Social Account Remediation Gate

## Verify the account before any action

- Treat every window, tab, and browser profile as unidentified until you read the account name or handle shown on the page itself.

- Check two identifiers before you read private data, post, comment, message, change settings, or run a scheduled check. Read the browser profile or window label and the on-page account name, and require both to match the account the task names.

- State both identifiers in your report when you describe login state. Never report a vague logged in state for a service where the user holds more than one account.

- Verify the account again immediately before a write action, because a tab, window, or delegated task may have changed since the first check.

## Stop on a mismatch, never switch your way out

- Stop and report the mismatch when either identifier names a different account or cannot be read. Name what you expected, what the page shows, and what you did not do.

- Never log an account out, switch accounts, or use a switch control to reach the intended account unless the user explicitly approves that exact logout or switch in this task. A mismatch is a stop condition, not a problem to fix by signing out.

- Ask the user to open the correct profile or window, or to sign in themselves, and resume only after the two identifiers match. Do not ask for a password in chat.

- Carry the exact account name, the two identifiers to check, and the stop on mismatch rule into every delegated browser task for that service. Tell the task that reaching the right site is not success when the account is wrong.

## Keep parallel account work apart

- Give each account its own profile or window when the service allows only one signed-in account per profile, and keep work for different accounts in their own windows.

- Check whether another chat or scheduled job is using the same window before you act, and wait or use a separate window when it is.

- Record which profile holds which account in the standing notes after a verified check, so the next session starts from the mapping and still verifies it on the page.

## Keep remediation edits inside the agreed line

- Write the edit boundary before you touch any post. Take it from the platform notice and the user's own correction, and name two lists in plain words: the exact kinds of phrase to remove, and the wording that stays even when it sounds related.

- Treat full authority to remediate as authority to remove only what the boundary names. A phrase that merely sounds commercial, promotional, or risky is not in scope until the notice or the user puts it there.

- Keep an ambiguous phrase unchanged and flag it with its exact text. Ask before rewriting it, and never soften a true statement about the user's work into a vaguer one to feel safer.

- Apply the same boundary to published posts, comments, queued drafts, platform scheduled items, and future drafts. A correction the user makes on published posts binds the queue in the same run, so recheck every surface against the corrected line before you finish, and name any platform scheduled item that still carries the old version until it can be edited.

- Respect the time and surface scope the user sets. When they say older content is fine and recent posts triggered the notice, do not widen the edit to older posts or comments without showing the specific item and getting a decision on it.

- Treat a delete instruction as removal with no substitute. When the user says delete a phrase, tag, label, or design element, remove that element and put nothing in its place, whether the surface is post text, a cover, or another visual asset, and do not soften the deletion into a replacement wording you judge safer or better.

- Record the exact before and after text of every edit, and report those pairs. Never report a batch as trigger phrases removed, cleaned up, or similar, because a summary hides an edit that crossed the line.

- Carry the remove list, the keep list, and the exact reporting rule into every delegated browser task that edits the account. Tell the task to stop on a phrase it cannot classify instead of rewriting it.
