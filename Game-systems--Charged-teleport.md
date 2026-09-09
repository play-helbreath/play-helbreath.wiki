# Charged teleport

A **charged teleport** is paying (or confirming a **0**-gold row) for a target from a [teleport list](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists). The list is who and where. This page is the transaction and the jump. The visual guide sits on the [teleport dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Teleport-dialog).

Ordinary stairs do not take gold. [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall) is the unpaid home jump.

## How you pay

In the game, click a yellow **Map Name:… Cost: N** line in William’s hall ([teleport services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-services)). The city-hall window closes. That click **is** the confirm. There is no second Yes.

**Gold** in the bag is the fee. Cost **0** still uses this path; the bar does not move. Cost **5000** is dungeon level 2 in this catalogue.

The world subtracts the fee **before** it sends you. A refused request never takes gold. An accepted request does not refund if the target map then handoff-fails; you already paid.

Helbreath also adds that gold to the city’s hidden funds. You do not see that line.

## What success looks like

1. Gold count drops (or the Gold pile is removed if it hits **0**).
2. You leave the hall map the same way as a [map transition](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions): vanish here, appear on the target tile ([same-game server](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Same-shard-travel) or [server-change](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Server-changes) if that map is elsewhere).
3. Facing is not taken from the list; Helbreath uses the target map’s placement / empty tile rules after the jump.

You must have entered the world and must not be dead. A request from the wrong map, or a bad row index, is ignored: no line, no gold.

## What failure looks like

Helbreath prints one event-list line.

| Error | Line |
| --- | --- |
| Level too low (or at/over the max) | **Your level is too low to go to the area.** |
| Civilian / hunter on a row that forbids them | **Civilians cannot go to the area.** |
| Traveler on a row that forbids neutrals | **Travellers cannot go to the area.** |
| Criminal on a row that forbids them | **Criminals cannot go to the area.** |
| Wrong city | **You may not teleport to the same town.** |
| Not enough Gold | **You need more gold to teleport.** |
| Heldenian-only row you cannot use | Helbreath prints **..........................** |

Gold never leaves the bag on any of these refuses. Check the cost on the list, or sell until the dungeon row’s **5000** is covered.
