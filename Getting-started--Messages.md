# Chat and event messages

The game talks back in more than one place. [Sending a line](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Chat) is already written. This page is how to tell **player talk** from **the game reporting a result**. For every feedback path, see [action feedback](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Action-feedback). For the faces, see [fonts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Fonts). For wrap and life, see [message text](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Message-text).

## Three places text appears

| Where | How long | What it holds |
| --- | --- | --- |
| Speech over a figure | About **4** seconds | What that person just said |
| **F9** chat history | Until it scrolls off | Player talk, kept so you can read it again |
| Event list on the playfield | About five seconds, six lines per stack | Talk you should notice now, plus system lines |

[The gameplay HUD](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Hud) marks the two event-list stacks: upper left, and lower left just above the shell. The visual guide sits on the [event and system log](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Event-log).

Nearby **say** (no prefix) is the quiet channel. It goes over the speaker's head (about **4** seconds) and into **F9**. It does **not** also print on the event list. Who hears it is [local chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#local-chat).

A shout, party, guild, city, or whisper line also goes to the **upper** event list as `Name: text` — unless **F9** is already open, in which case Helbreath skips that extra copy.

System results (**You got a Dagger.**, **Converted to attack mode.**, hunger, errors) always use the **lower** stack.

## Color is the channel

The same colors appear in **F9** and on the event list. For exact RGB, see [interface colors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Interface-colors).

| Color | Whose line |
| --- | --- |
| White / pale gray | Nearby say |
| Red | Shout (`!`) — [shout chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#shout-chat) |
| Green | Guild (`@` or `^`) — [guild chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#guild-chat) |
| Blue | City side (`~`) — [side chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#side-chat) |
| Yellow | Party (`$`) — [party chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#party-chat) |
| Gray | Whisper (`/to Name`) — [whisper chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#whisper-chat) |
| Pale green | The game, not a player |

If the words are pale green and they do not start with someone's name, the game is reporting an action, a refusal, or a world notice. Read those first when something fails.

## The type-in line

Helbreath: start typing. A dim strip just above the shell holds the draft (around the 414-pixel line). **Enter** sends.

Prefixes still work when you type them. How each prefix routes is on [send a chat message](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Chat).

## F9 chat history

Click the History icon or press **F9**. Eight lines show at a time. The visual guide sits on the [chat log](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-log). Scroll the right-hand rail or the mouse wheel. Newest lines sit at the bottom of that window.

This is the log of **talk**, not a dump of every system line.

Helbreath can mute incoming shout (`Unable to chat in public.` / **Enable to chat in public.**) and incoming whisper (**Unable to listen to whispers.** / **Enable to listen to whispers.**). Those rows and the refuse list are [chat filters](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-filters).
