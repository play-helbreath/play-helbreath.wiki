# Change a password

Change password is a roster action. You must already be logged in. The new password is what you use the next time you [log in](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Login). The visual guide sits on the [password-change screen](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Change-password).

## Open the panel

On the four-slot [roster](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-select), the fourth action lane is **Change the account password.** in the game that lane opens a dimmed overlay on top of the roster.

The login host can also force a change. Helbreath then shows **Your password expired** / **Please! Change password** and opens the same form.

## What the form asks

The account name is filled from the login you just completed. You can edit it, but you are changing that account's password.

| Field | Rule |
| --- | --- |
| Account | The logged-in account. Same 10-character name rule as login |
| Password | The current password. No spaces |
| New-Pass | At least 8 letters or digits. Same punctuation ban as an account name. Must not be the current password |
| Pass-Confirm | Must match New-Pass exactly |

The on-screen help is: enter your new password; it should be at least 8 letters; it must be different from the previous one.

Connect stays dull until those rules hold. Cancel returns to the roster. Escape returns to the main menu.

## Submit and what you see next

Connect talks to the login host. Wait for the usual connecting box, then a result message.

| What you see | What it means | Next action |
| --- | --- | --- |
| **Password changed.** / `Password changed succesfully.` | The login host accepted the new password | Log in again with the new password. The old one will fail |
| **Can not change password!** / `Cannot change password.` | The host refused | Check that the current password is right, that the two new boxes match, and that the new value is at least 8 characters and not the old one |
| A connecting wait that never becomes a result | The login host did not finish | Same diagnosis as other connection waits |

Helbreath dismisses a successful change back to the **main menu**. Use Connect and the new password from there.

A password change does not delete characters or move them. It only changes how you open the roster.

For exact accepted and refused marks, see [text-field limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Text-field-limits).
