---
name: cloud-browser-login-blocks
description: Recognize when a site blocks a cloud browser login or shows a verification challenge, and move the task to a browser on the user paired device and operate it yourself instead of retrying the password or handing the check back.
license: MIT
---

# Route Around a Cloud Browser Block

## Recognize the block

- Treat a login that returns to the login form with no error message as a silent loop, not as proof the password is wrong.

- Stop after two submit attempts in the same session when each attempt returns to the login form with no error.

- Treat a verification challenge, a bot wall, or an explicit automated access refusal in the cloud browser the same way. It blocks that browser, not the task, and it is not a reason to keep retrying there.

- Do not ask the user to update a saved password after a silent loop, and do not keep submitting the same credential to test it.

- Tell the user what you observed in plain words, namely how many times you submitted and that the page gave no error and returned to the login form each time.

## Route to the user device and operate it yourself

- Move the task to a browser on the user paired device, where they are usually already signed in, and operate it yourself instead of retrying the cloud browser or asking the user to check the site for you.

- Check the real device and browser state and retry a failed connection before you report the device browser unreachable. One failed connect or a worker claim does not establish that the user device route is closed.

- Hand back only the exact step the system reserves for the user, such as a password entry, a scan, or an approval prompt, and continue the task yourself once it clears. Give copy ready steps only when no device route you can operate exists.

- Record the site and the block signature in memory so the next attempt starts from the block, not from a password guess.
