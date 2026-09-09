# Teleport services

An **NPC teleport** is talking to a civic body and picking a yellow target. Stairs are [map transitions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions). [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall) is the unpaid home jump. How a list is filtered is [teleport lists](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists). Paying a William row is [charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport).

For the catalogue, see [teleporters](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Teleporters). This page is who opens the list and how the click works. The visual guide sits on the [teleport dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Teleport-dialog).

## Who can send you

Only two bodies open a target list. Both use the same search lines and the same **Map Name:… Cost: N** rows.

| Body | Query | Button | Menu line | Jump |
| --- | --- | --- | --- | --- |
| **William** | **Cityhall Officer** | **Offer** | **Teleporting to dungeon level 2.** | Gold, then the target ([charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport)) |
| **Gail** | **Heldenian staff officer** | **Trade** | **Teleport to Battle Field** | Cost **0**. Not a Gold charge |

For mode targets also, see [event entry](https://github.com/play-helbreath/play-helbreath/wiki/Events--Entry). Target-first travel is [find a teleport route](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-teleport). Finding the doors is [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services). How the query opens is [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue). William’s other Offer lines are [city hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall). Gail’s other Trade lines are [command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall).

**Talk** never opens a target list. A Crusade rear-invasion **Accept** is a one-shot jump from [quest services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-services), then the mission is gone. That is not this menu.

No shop, smith, warehouse, tower, or guild body sells a target.

## How the click works

1. Walk into that hall.
2. Left-click the officer. Hold Ctrl and the click is a swing.
3. Open the service button (**Offer** or **Trade**).
4. Click the teleport line while it is live.
5. The hall prints **Now it's searching for possible area to teleport.** / **Please wait for a moment.**
6. Surviving rows print **Map Name:… Cost: N**. The hall also reminds **Civilians cannot go some area.**
7. Click a yellow row. That click **is** the confirm. There is no second Yes. The hall closes.

Empty: **There is no area that you can teleport.** You cannot click a searching or empty list.

A skill window already open refuses the query: **Item transaction not finished.**

## When the line is live

William’s line lights only if you are a **citizen**, PK-Count is **0**, and [Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#crusade) is off. Otherwise it stays grey. The world still filters the rows after a list request.

Gail’s line stays on the menu. The server responds only while [Heldenian](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#heldenian) or City War is on, you are side **1** or **2**, and you are not a civilian (hunter). Anyone else gets the empty line.

Locked-map time can refuse William’s list request and tell you the lock instead.

## What the rows are

William’s destination list is dungeon level 2 (**5000**), Middleland (**0**), and Battle Field (**0**). Lands and flags: [map teleports](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-teleports). Who sees which row is [teleport lists](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists).

Gail’s targets are the Heldenian (or City War) tiles on [Heldenian Gail](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-gail). Cost is always **0**.

A yellow William row with a cost takes Gold **before** the jump. A refused click never takes Gold. An accepted fee is not refunded if the target then fails.

Gail’s yellow row is a free jump. It does not use the charged-teleport Gold path.

Landing is a [map transition](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions): [same-game server](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Same-shard-travel) or [server-change](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Server-changes) if that map lives elsewhere.

William jump refuses (level, hunter, traveler, criminal, wrong city, short Gold) are [charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport). Gail’s empty list is the usual wartime refuse.
