# Map transitions

A **map transition** is a door, stair, painted warp, or farm gate that sends you to another map. For how those fixtures look, see [map structures](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Map-structures). You [walk](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking) onto that tile. The tile is walkable — see [walkability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability). The destination is stored on that square, not chosen from a list.

NPC teleport menus are [teleport lists](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists). Gold warps are [charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport). Home jumps are [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall). [Server changes](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Server-changes) is only the handoff when the target map is not on this game server.

## How a door works

1. You step onto a teleport tile (often a stair, doorway, or a strip of farm/dungeon gate tiles).
2. Helbreath then asks the world to take you. If you are still sliding or another command is in flight, it waits until the command count is clear.
3. The world looks up **this** tile’s destination: target map, target coordinates, and facing. Several adjacent tiles often share one target (a wide gate).
4. You vanish from the old map. Nearby players see you leave.
5. If that target map lives here, you get a fresh map load and appear on the target tile, facing the listed way — [same-game server travel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Same-shard-travel).
6. If it does not, you save and reconnect — [cross-game server travel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cross-shard-travel).

Some targets are **−1, −1**. Those are not a hole. Helbreath then picks a free start tile on the target map (the map’s initial points).

You cannot take a door while dead, or before the world has finished entering you.

A Helbreath trade in progress is cancelled when the door fires.

## What you see

Same-game server: the playfield reloads. The [visibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility) window is rebuilt around the new tile ([Visibility](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Visibility)). Your bag, vitals, and facing (from the door) stay.

Cross-game server: the connecting box, then the same character on the new map.

## When a door refuses or redirects

| Situation | Result |
| --- | --- |
| You are not on a teleport tile | Helbreath ignore the request. You stay |
| Dead | No transition |
| Crusade (and similar) **locked map** | The door can dump you back onto the locked map. Helbreath can notify the lock and remaining time |
| Target map file missing or name case wrong | The client can keep showing the **old** ground while the world thinks you moved. Relog if the art and the people disagree |
| Target map will not host you (level or war lock) | You may land on a farm or town instead. Later travel pages own those locks |

The [map connection graph](https://github.com/play-helbreath/play-helbreath/wiki/World--Connections) names every target. Tiles are [map entries and exits](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-exits). This page is only the step-through workflow.
