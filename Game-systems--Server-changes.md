# Server changes

Travel between some regions briefly reconnects your character to the destination area. You keep the same inventory, attributes, and appearance through the transition.

## When it happens

You step on a teleport, recall, dungeon stair, or event gate whose destination is **not** on this game server. [Same-game server travel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Same-shard-travel) only reloads the map. The travel sequence is [cross-game server travel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cross-shard-travel). This page is the character surviving the jump.

The transition happens automatically after you enter the destination route.

## What you see

1. The current map closes.
2. **Connecting to server. Please wait...** appears.
3. Your character enters the destination map.

Slate buffs clear on this handoff.

## If it fails

| What you see | What to do |
| --- | --- |
| Connecting never finishes | Same as [connection failures](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Connection-troubleshooting). Try Play again from the roster |
| **Character in Use** / force-login | The old game server has not released you. Wait, or [force-login](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Force-login) if that window is yours |
| **Account logging out** | The save-logout of the old game server is still closing. Wait, then Play |
| You land on the wrong farm / town | The target map refused you (level or war lock). Check [travel restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions) |

Do not start a second client on the same character while the first is still connecting. That is a duplicate session, not a faster handoff.

Which tiles teleport is [map transitions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions). The travel steps are [cross-game server travel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cross-shard-travel).
