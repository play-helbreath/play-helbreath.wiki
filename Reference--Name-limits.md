# Name limits

Character and guild names have separate length and character restrictions.

A name is permanent for that account, character, or guild. There is no rename.

## Player-typed names

| Field | Length | Accepted | Refused |
| --- | --- | --- | --- |
| Account | **1–10** | Letters and digits | Empty, space, punctuation |
| Character | **1–10** | Letters and digits | Empty, space, punctuation |
| Guild | **1–20** | Letters, digits, spaces, and other marks the box will take | Empty. The exact word **NONE** |

The create and login boxes stop at those lengths. A longer type-in is cut, not wrapped.

Account and character use the same filter. The client will not keep a banned mark as you type. Green or light grey text means the field looks legal. Red, or **Please enter a character name.**, means it does not.

Guild create does **not** use that letter-and-digit filter. Spaces are sent as `_`. Screens that print the name turn `_` back into a space.

An account name and a character name may use the same spelling. They are still two fields.

## Reserved and unique

| Field | Reserved | Unique where |
| --- | --- | --- |
| Account | Empty only | That login host |
| Character | Empty only | That world. Two roster slots may not share it |
| Guild | **NONE** (no guild) | Helbreath Log file name. After [disband](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#disband-guild) the spelling may be founded again |

Compare is **exact**. `Hero` and `hero` are different names.

A clash prints:

| Field | Line |
| --- | --- |
| Account | **Already existing account name.** / `cannot create account: name already exists` |
| Character | **Already existing character name.** / `cannot create character: name already exists` |
| Guild | **Failed on making a new guild.** / **Guild name already exists.** |

The guild pair is also used for other create refuses.

`/ban`, whisper, and party asks use the **character** name, cut to **10**.

## Other name fields

| Field | Length | Who sets it |
| --- | --- | --- |
| World | **30** on the wire | You pick a listed world. This Helbreath client uses Abaddon. |
| Map / NPC / item | Content length | The world. Not a name you invent |

Password, quiz, answer, and e-mail are not names. For those, see [create an account](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Create-account) and [log in](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Login).

## Related reading

[choose a character name](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#character-name) · [guild names](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#guild-names) · [displayed names](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Displayed-names)
