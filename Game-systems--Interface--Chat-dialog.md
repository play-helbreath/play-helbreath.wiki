# Chat dialog

This is every **window control** for talk. For sending a line, see [chat input](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-input). For the first-hour send, see [send a chat message](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Chat). For the History box itself, see [chat log](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-log).

There is **no** channel filter panel. Mute is a slash ([player chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-commands)) or an F12 row.

## The only talk window

**F9** / History opens dialog **10** (**364×162** at **135, 273**). Eight lines. A rail. Color is the channel.

Clicking a line does **not** whisper.

**Ctrl+T** while the pointer is on a History name latches `/to` that name. Over a figure it latches that player. Over empty ground it opens `/to ` so you can type.

## Listen toggles

For those two, see [F12](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--System-menu), not on F9.

| Control | What it hides |
| --- | --- |
| **Whisper** Off (`/whoff`) | Incoming `/to` |
| **Shout** Off (`/shoff`) | Incoming shout **and** city side |

On prints **Enable to listen to whispers.** / **Enable to chat in public.**

Both start **On** each launch. They are not saved.

One-name mute (`/tooff Name`) is typed. It is not a dialog list. For the rows, see [chat filters](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-filters).

## Recipients

| How | Result |
| --- | --- |
| `/to Name` then a later line | Whisper target |
| `/to` alone | Clears the target |
| Prefix `!` `$` `@` `~` | Channel, not a target box |
| `#` while a target is set | Nearby say |

There is no recipient picker and no channel dropdown.

A GM shut-up blocks **send**. History still shows other people’s talk.
