# Field magic

A target that **leaves fire, poison, or spikes on the ground**. For how those tiles look, see [magic effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-effects). For the catalogue, see [fields](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Fields). Wall and storm names share the field family ([spell families](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-families)). Those tiles keep ticking after the pose. Shared click and reach are [spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting). Fire-Wall is [wall magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wall-magic). Ice-Storm is [storm magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Storm-magic). Shared object rules are [dynamic magic effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dynamic-effects).

## Names

**Fire-Field**, **Poison-Cloud**, **Spike-Field**, and **Cloud-Kill**.

Click a tile. The field is a square around that target:

| Name | Square | Lasts |
| --- | --- | ---: |
| Fire-Field, Poison-Cloud | target **± 1** (**3 × 3**) | **30** s |
| Spike-Field, Cloud-Kill | target **± 2** (**5 × 5**) | **30** s |

The square does **not** turn with facing. Walls do not clip it. A tile that already holds a field object is skipped; the rest still land.

## Where it is refused

On **aresden**, **elvine**, **arefarm**, and **elvfarm**, the cast is refused. Silent. **No mana**. Helbreath lifts that refuse during Crusade.

An empty target on an allowed map still places the field and spends mana. Dropping a field on an innocent can be a [crime](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Criminal-actions).

## While it lives

The tiles stay [walkable](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability). Standing on them (or, for fire and poison, on a neighbor of a placed tile) takes a tick until the **30** seconds end.

| Field | Helbreath tick |
| --- | --- |
| Fire-Field | **1–6** |
| Poison-Cloud | **1–6**, and can [poison](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance) |
| Cloud-Kill | **1–8**, and can poison |
| Spike-Field | **1–6** on the spike tile only |

A tick can kill. Zero HP is [death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution).

When the timer ends, the sprites vanish. There is no extra event-list line.
