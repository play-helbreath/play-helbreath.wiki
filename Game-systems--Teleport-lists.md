# Teleport destination lists

A **teleport list** is a menu of target maps an NPC is allowed to offer **you**, right now. It is not a stair. Stairs are [map transitions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions). Clicking a row and paying is [charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport). This page is how the list is built and read. The visual guide sits on the [teleport dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Teleport-dialog).

The Helbreath catalogue for ordinary play is **William** in the city hall (`cityhall_1` in Aresden, `cityhall_2` in Elvine). The hall click is [teleport services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-services). See [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services).

## How to open it

Talk to William ([city hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall)). On the civic menu, click **Teleporting to dungeon level 2.**

That line is live only if you are a **citizen**, not flagged criminal, and Crusade is off. Otherwise it stays grey. The world still filters the rows after you click.

The hall then prints **Now it's searching for possible area to teleport. Please wait for a moment.**

## What the list contains

Each row that survives the filter is printed as **Map Name:… Cost: N**.

In this catalogue William can offer:

| Target map | Typical cost | Who sees it |
| --- | --- | --- |
| Dungeon level 2 (`dglv2`) | **5000** gold | Your city’s hall, level **40** or higher (and below the listed max). Floors: [dungeons](https://github.com/play-helbreath/play-helbreath/wiki/World--Dungeons) |
| Middleland | **0** | Your city’s hall. Same hunter / traveler / criminal refuse as dungeon 2 |
| Battle Field (`BtField`) | **0** | Your city’s hall. Same hunter / traveler / criminal refuse as dungeon 2 |

Exact lands and flags: [map teleports](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-teleports).

Aresden William never lists Elvine targets. Elvine William never lists Aresden targets. Travelers (no city) are omitted from every row that disallows neutrals — all three William rows in this file.

A row is **omitted**, not greying, when:

- You are not on that NPC’s source map.
- Your level is below the min, or at/above the max (Helbreath uses **min ≤ level < max**).
- You are a traveler and the row disallows neutrals.
- You are criminal and the row disallows criminals.
- You are the wrong city.
- Helbreath only: you are in **civilian** (hunter) play mode and the row disallows hunters. Every William row in this catalogue disallows them, so a civilian citizen gets an empty list.

If nothing remains: **There is no area that you can teleport.**

Heldenian and Crusade commander teleports use other lists. Those belong with the events.

## How to pick a row

Click a yellow **Map Name:… Cost: N** line. Helbreath then asks the world to take you there (and to charge you if the cost is not 0). The hall also reminds **Civilians cannot go some area.**

An empty or searching list cannot be clicked.

Locked-map time (Crusade and similar) can refuse the list request and tell you the lock instead.
