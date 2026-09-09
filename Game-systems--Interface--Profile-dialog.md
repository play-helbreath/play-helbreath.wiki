# Profile dialog

There is **no** profile window. The text is a slash command. The result prints on the event list, not on F5.

For how slashes are typed, see [chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat-commands). For f5 numbers, see [character dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-dialog).

## One stored line

A new character starts with ten `_` (`character-profile`). That shows as blank after the colon.

Anyone on this world can read it while you are connected. There is no privacy flag and no approve box.

## Set yours

`/setpf text`

Spaces become `_`. No confirm line. Empty `/setpf` (no text) does nothing useful.

About **255** letters fit. Extra is cut.

There is no Save or Cancel. The next `/setpf` replaces the whole line.

## Read a name

`/pf Name`

The name is at most **10** letters.

| What happens | What you see |
| --- | --- |
| They are on this world | **Name Profile: text** (underscores shown as spaces) |
| They are offline, or on another world | **Player Name is not connected to the game server** |

You can `/pf` yourself while you are in.

The line is not stored in **F9**. It is an event-list notice.

## What is not a field

| Surface | Details |
| --- | --- |
| Name, standing, Level, the six | [Character dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-dialog) |
| Paper-doll look | [Equipment](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Equipment) |
| `/rep+` / `/rep-` | [Rating](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rating) |
| Guild rank on F5 | [Guild ranks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-ranks) |
