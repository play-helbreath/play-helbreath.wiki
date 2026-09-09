# Same-game server travel

**Same-game server travel** is a map change that never leaves this gameplay server. The socket stays open. You do not see the connecting box.

[Map transitions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions), [charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport), [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall), and [forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall) all use this path when the target map is hosted here. If it is not, that is [cross-game server travel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cross-shard-travel).

You do not pick the host. The world looks up the target map name. If this game server has that map loaded, you stay.

## How to tell

| Behavior | Same-game server | Cross-game server |
| --- | --- | --- |
| Connecting box | No | **Connecting to server. Please wait...** |
| Character file | Not required for the jump | Saved, then the next game server loads it |
| Session | Same connection | Drop and log in again |
| What you see | Playfield reloads in place | Connecting art, then the new map |

Helbreath Recall on the same game server is this page.

## What stays

You are the same character. Bag, worn gear, gold, Hit Point, Mana Point, Staminar Point, hunger, party, and city stay. The [visibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility) window is rebuilt around the new tile. People on the old map see you leave; people on the target see you appear.

Helbreath clears **poison** on this jump. Slate buffs stay (they clear on a server change).

If the target tile is taken, Helbreath nudges you to a free neighbor before the map data is sent. You are not left inside someone else.

Facing comes from the door target when the door listed one.

A Helbreath trade in progress is cancelled when the jump starts. You cannot take it while dead.

## What can go wrong here

| Situation | Result |
| --- | --- |
| Target map is not on this game server | Not this page — [cross-game server travel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cross-shard-travel) |
| The previous map remains visible after travel | Log out and re-enter to reload the destination |
| Target tile occupied | You appear on a free start or neighbor, not on the body |
| Crusade locked-map time | You can be dumped onto the locked map instead |

There is no **Game saved.** line. Same-game server is not a logout.
