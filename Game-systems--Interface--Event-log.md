# Event and system log

This is the two **playfield stacks**, not the F9 window. For talk history, see [chat-log](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-log). For how to read talk versus a result, see [chat and event messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages). For what each message string means, see [notifications](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Notifications).

## What you are looking at

Two short columns on the live 640×427 playfield. They are not a window. You cannot drag, scroll, or click them. For the face, see [fonts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Fonts).

| Stack | Where | What it holds |
| --- | --- | --- |
| Upper | **10, 10**, six rows, **15** px apart | Player talk you should notice now |
| Lower | **10, 322**, same six rows | The game reporting a result |

Newest line sits at the **bottom** of its stack. A seventh line of that kind pushes the oldest off. A line stops painting after **5** seconds. The slot can still be reused sooner if more arrive.

A line is one row. It does not wrap like F9. About **95** letters fit. For the format table, see [message text](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Message-text).

**You are using a skill...** can appear mid-field while a skill is running. That is not a stack line.

## Upper stack — talk copies

Nearby say never prints here. It only goes over the head (~**4** s) and into F9.

Shout, guild, city, party, and whisper also copy here as `Name:text` — unless **F9** is already open. Then Helbreath skips that extra copy.

| Color | Channel |
| --- | --- |
| Red | Shout (`!`) |
| Green | Guild (`@` / `^`) |
| Blue | City side (`~`) |
| Yellow | Party (`$`) |
| Gray | Whisper (`/to`) |

A few messages land here in white (Observer on/off). Treat those as game text that used the talk stack.

## Lower stack — the game

Almost every action result uses this stack in **pale green**. No speaker name.

Examples:

- **You got a Dagger.**
- **Converted to attack mode.**
- Hunger and logout counts
- **Warning! HP is very low. Danger!!**
- Crusade / Heldenian / Apocalypse notices

Read pale green first when something fails. For the family list, see [notifications](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Notifications). For the RGB table, see [interface colors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Interface-colors). For world lines, see [event announcements](https://github.com/play-helbreath/play-helbreath/wiki/Events--Announcements).

## Importance

| You see | Read it as |
| --- | --- |
| Pale green, no name | The game. Do this or stop |
| Named line, channel color, upper stack | Someone talking on a loud channel |
| Speech over a figure only | Nearby say. Check F9 to reread |
| White leftover on the upper stack | Still the game. Rare |

Repeats usually print again. A few identical lines are dropped.
