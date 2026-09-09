# Text-field limits

Text boxes have different length limits for chat, profiles, and other typed information.

A slash still uses the **63**-letter draft. The argument is what is left after the command word.

## Passwords and recovery

These boxes are not names. For the account-creation form, see [create an account](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Create-account). For change, see [change a password](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Change-password).

| Field | Length | Accepted | Refused |
| --- | --- | --- | --- |
| Login password | **1–10** | Any printable mark except space | Empty, a space |
| Create password | **1–10** | Letters and digits | Same ban as an account name |
| New-Pass | **8–10** | Letters and digits | Shorter than **8**. Same as the current password |
| eMail | **7–30** | Must contain both `@` and `.` | Shorter than **7**, or missing `@` or `.` |
| Quiz | **1–43** | Required. Spaces stored as `_` | Empty |
| Answer | **1–18** | Required | Empty |

Confirm must match the password box on the first **10** letters.

This Helbreath create screen has **no** age, country, or social box.

## Quantity

Drop, give, sell, and bank stacks open **Decide the quantity.** `__________ (0 ~ N)` ([item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks)).

| Boundary | Value |
| --- | --- |
| Typed digits | **10** |
| Empty | Nothing is sent |
| **0** | **The quantity you enter is not correct.** |
| Larger than **N** | Cut to **N** |

There is no player-facing maximum on the pile itself. The box only asks how many leave.

## Profile and slash args

| You type | Argument lid | Stored |
| --- | --- | --- |
| `/setpf text` | Leftover of the **63**-letter draft | **255**. Spaces become `_`. Extra is cut. Default ten `_` |
| `/pf Name` | **10** | Read only |
| `/to Name` `/fi Name` `/ban Name` `/rep+ Name` `/rep- Name` `/tooff Name` `/joinparty Name` `/dissmiss Name` `/hold` `/tgt Name` | **10** | The character name |
| `/tooff` too long | — | **The character's name you want to refuse is too long.** |

`/setpf` with no text does nothing useful. The next `/setpf` replaces the whole line.

Empty `/` after the command word is silence on most lines.

## Related reading

[name limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Name-limits) · [chat limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Chat-limits)
