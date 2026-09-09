# Password-change screen

This is the **Change the account password.** form on the roster. For how to use it as a first-hour step, see [change a password](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Change-password). For the roster itself, see [character selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-select).

For quit, see [quit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Quit).

## What you are looking at

The [roster](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-select) stays painted underneath. A full shadow covers it. A panel sits at **153, 112**. Four labeled boxes. Two buttons. Three help lines. A grey **Helbreath** mark sits in the lower left.

**Account** **Password** **New-Pass** **Pass-Confirm**

**Enter your new password. Password should** **be at least 8 letters. The new password** **must be different with the previous one.**

There is **no** quiz box and **no** e-mail box.

## The six focuses

Focus starts on **Password**. The account name is already filled from the login you just finished. You can edit it.

**Tab** / **Down** / **Up** wrap. **Left** / **Right** swap only **New-Pass** and **Pass-Confirm**. Hovering Connect or Cancel also moves focus. A click on a box focuses it.

| Focus | What you see | What happens |
| --- | --- | --- |
| Account | Dark-green if the name looks valid; red if it does not | Type up to **10** letters or digits |
| Password | Masked. Same colours | The current password. No spaces |
| New-Pass | Masked. Same colours | At least **8** letters or digits. Same punctuation ban as an account name. Must not match Password |
| Pass-Confirm | Masked. Same colours | Must match New-Pass on the first **10** characters |
| Connect | Highlight only when the rules above hold | Sends the change |
| Cancel | Highlight when focused | Returns to the [roster](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-select) |

**Enter** on a box moves to the next focus. **Enter** on Connect submits if the current password looks valid and the two new boxes match. **Enter** on Cancel returns to the roster.

**Escape** in the game form returns to the [main menu](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Main-menu), not the roster.

Connect can look dull and still send if you click it while the new boxes are non-empty and match. The host may then refuse. Wait for the highlight if you want the 8-letter and “different from old” checks to have run.

## Submit and what replaces the panel

A good send opens the [wait](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Waiting) over this overlay (**41**).

**Success**

**Password changed.** **Password changed succesfully.**

OK / **Enter** / **Escape** returns to the [main menu](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Main-menu). Log in again with the new password.

**Refuse**

**Can not change password!** **Cannot change password.**

OK returns to this form. Check the current password, the 8-letter rule, and that the two new boxes match and differ from the old one.

A [wait](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Waiting) that never clears is a [connection problem](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Connection-troubleshooting).

A change does not delete characters. It only changes how you open the roster.

## Forced change

A login answer can skip the roster and print:

**Your password expired** **Please! Change password**

OK opens this same form. That is still a live host.
