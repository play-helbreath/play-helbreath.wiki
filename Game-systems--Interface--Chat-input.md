# Chat input

This is the draft line. For **F9** History, see [chat log](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-log). For window toggles, see [chat dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-dialog). For slash names, see [player chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-commands).

For the first-hour send, see [send a chat message](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Chat). For the compact key list, see [controls quick reference](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Controls).

## How to open it

| Gesture | Helbreath |
| --- | --- |
| A letter (no Ctrl, no Alt) | Opens the strip at **10, 414** |
| **Enter** (nothing open) | Opens the strip. Last `!` `@` `#` `$` `^` comes back |
| **End** | Last ordinary line (not `!` `~` `^` `@`) |
| **Ctrl+T** | Latch `/to` |

About **63** letters. The buffer is **64**. For the face, see [fonts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Fonts).

## How to send

**Enter** while the strip is open sends. Empty after the curse list closes it and does not send.

A second **Enter** inside about **0.7** seconds is dropped. The draft is still remembered.

Helbreath **Esc** does not close this strip.

## Channels

Type the mark first. There is no dropdown.

| Mark | Channel |
| --- | --- |
| (none) | Nearby [say](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#local-chat) |
| `!` | [Shout](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#shout-chat) |
| `$` | [Party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#party-chat) |
| `@` or `^` | [Guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#guild-chat) |
| `~` | [City side](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#side-chat) |
| `/to Name` | [Whisper](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#whisper-chat) target. `/to` alone clears it |
| `#` while a target is set | Nearby say |
| `/` | [Player chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-commands) |

Up / Down cycle recent `/to` names.

## What blocks a send

[Chat restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-restrictions) own the list. The usual ones:

- GM shut-up
- Observer (not a GM)
- The **0.7** s gap
- Empty after the curse list

You can still type while dead. Nearby say still leaves.
