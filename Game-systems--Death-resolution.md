# Death resolution

Current [HP](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hp) **0** is death. The first-hour buttons are [survive death](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-death). This page is the instant the last land lands: the pose, the lock, and what the world still does.

For the ordered state table, see [Death rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Death-rules). Drops are [item drops on death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops). Restart target is [Restart after death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Restart). A caster’s offer is [resurrection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resurrection). For the visual guide, see [resurrection dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Resurrection-dialog).

## The last land

A hit that would take you below 0 becomes **0**, then death. Poison ticks stop at **1** and never do this. Rare **Lucky** gear can leave you at **1** instead.

The killing blow’s owner is the **killer**: a player name, an NPC name, or empty (field, thunder, self). That name is what [PK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-credit) / [EK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-credit) credit use. Party mates do not share it.

A second death event on an already-dead body does nothing.

## What you see

For how the fall looks, see [death poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Death-poses). Nearby figures play the dying pose. Your tile becomes a **dead owner**: you still occupy it as a corpse. You are no longer a live target.

Helbreath prints two lines:

**You have died! Click the restart button in system menu** **to start again, or click the Log Out button to exit.**

An open trade is cancelled on both sides.

## What you cannot do

| Action | While dead |
| --- | --- |
| Walk, run, turn, swing, cast, use a skill | Refused |
| Drink, eat, pick up | Refused |
| Toggle combat / safe-attack | Refused |
| Forced recall | Waits until you stand up |
| F12 **Restart** / **Log Out** | Allowed |

Commands already in the air stop.

## What still happens

| Context | Immediate extra |
| --- | --- |
| Ordinary field / dungeon | Death exp can fall. Citizens can [drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops) |
| Traveler | Bag stays. Exp can still fall (one third of that roll) |
| You had PK-Count | Count **−1** — [PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties) |
| Crusade | No exp / item death penalty. PK-Count can still fall |
| Fight zone / some no-penalty maps | Dying pose only. No exp, no drop, no EK/PK from this map type |
| Heldenian war map | City death tally. Event page |

Statuses time out or stay until Restart. They do not keep you “alive.”
