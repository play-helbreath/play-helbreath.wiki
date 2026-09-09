# Chat limits

Chat has limits on message length, sending rate, and who can hear each channel. For how you open the strip, see [chat input](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-input). For what stops a line, see [chat restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-restrictions). For how a line is laid out, see [message text](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Message-text).

A listen Off does not stop you sending ([chat filters](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-filters)).

## Draft and rate

| Boundary | Value |
| --- | --- |
| Message length | **63** characters |
| Empty after the curse list | Not sent |
| Second **Enter** | Dropped if less than **700** ms since the last send. The draft stays |
| Encoding | Ordinary letters and marks. `!` and `~` also fail a Helbreath IME check and never leave |

The draft does not wrap. A longer type-in is refused, not cut on screen.

## Channel gates

A chat mute or Observer mode can prevent sending. A refused message does not spend SP.

| Channel | Who hears it | Extra gate | Spend |
| --- | --- | --- | --- |
| Nearby say | Same map, at most **9** tiles east or west and **6** north or south | None of those | None |
| `!` shout | This game server, every map | Level **11**, **5** SP, alive | **5** SP |
| `~` side | Same side on this game server | Level **2**, **3** SP, alive | **3** SP |
| `$` party | Your party on this game server | **3** SP | **3** SP (even with no party) |
| `@` guild | Same guild on this game server | Level **2**, **3** SP, named guild | **3** SP |
| `^` guild | Same guild on this game server and, in the game, other game servers | Level **11**, **5** SP asked, alive | **3** SP |
| `/to` whisper | You and that target | Target latch. Name cut to **10** | None |

Firm Staminar stops the spend. Dead still can say and `$`. Dead cannot `!` `~` `^`.

Crusade hides opposite sided local, shout, and `@` / `^` from each other. Neutrals still hear. `$` and `~` do not add that mute.

## What people read

| Surface | Cut |
| --- | --- |
| Speech over a figure | **20** letters, then a new row, max **3**. About **4** s |
| Upper / lower event stack | One row. About **95** letters. **5** s. **6** rows |
| **F9** History | Fits the box. **8** shown, **80** kept |

A curse-list word is rewritten, or the whole line is blanked and not sent. Confuse-Language can scramble letter pairs about two times in three.

## Listen mutes

These hide incoming talk on **your** client. The world still delivered the line.

| Mute | Hides |
| --- | --- |
| Whisper Off / `/whoff` | Incoming `/to` |
| Shout Off / `/shoff` | Incoming `!` and `~` |
| `/tooff Name` | Incoming talk from that one name |

You can hide another player’s messages with `/tooff Name`. A server-imposed chat mute also prevents you from sending.
