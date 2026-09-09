# Chat log

This is the **F9 History** window. For how to send a line, see [chat input](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-input). For the first-hour send, see [send a chat message](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Chat). For how color tells talk from notices, see [chat and event messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages). For the RGB table, see [interface colors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Interface-colors).

For the playfield stacks, see [event-log](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Event-log).

## What you are looking at

Press **F9** or click the History button on the shell. A box opens at **135, 273** (you can drag it). Eight lines show. A rail on the right scrolls.

Newest talk sits at the **bottom**. Older lines rise. The box keeps **80** lines. The 81st oldest drops off. The face is Comic Sans ([fonts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Fonts)).

This is **player talk**. Hunger, loot, and mode changes are not stored here.

A dim type-in strip just above the shell is **not** this window. You can still type while History is open. Clicking a line does not whisper or select.

Speech over a figure is not this window.

**F9** again, or **Esc** when this box is on top, closes it. **F11** can make the box see-through.

## Color is the channel

The same colors as the event list:

| Color | Channel |
| --- | --- |
| White / pale gray | Nearby say |
| Red | Shout (`!`) |
| Green | Guild (`@` / `^`) |
| Blue | City side (`~`) |
| Yellow | Party (`$`) |
| Gray | Whisper (`/to`) |
| Pale green | Reserved notice type. Everyday F9 is player talk |

A line is `Name: text`. For who hears each prefix, see [chat](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Chat).

## Scroll

| Control | Result |
| --- | --- |
| Mouse wheel | Moves the eight-line view |
| Drag the rail | Same |
| Click the rail top | Oldest kept lines |
| Click the rail bottom | Newest |

The thumb sits on that rail. Wheel and rail only work when this box is on top. Click it to bring it forward.

A long line wraps to fit the box. The rest of the sentence starts with a space on the next row. For the format table, see [message text](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Message-text).

The thumb does not change what you send.

## Filters

Incoming shout and city side mute together (`/shoff` or F12 Shout Off). Whisper mutes with `/whoff`. `/tooff Name` drops every channel from that one name. For those rows, see [chat filters](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-filters). A muted line does not appear here.

A GM shut-up blocks **send**. The log still shows other people’s talk.
