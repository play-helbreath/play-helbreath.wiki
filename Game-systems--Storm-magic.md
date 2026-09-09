# Storm magic

A target that plants **one** Ice-Storm object. For how that sprite looks, see [magic effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-effects). The storm then ticks a box around that tile. For the catalogue, see [fields](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Fields). Shared click and reach are [spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting). Square fields are [field magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic). Fire-Wall is [wall magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wall-magic).

## How it sits

The catalogue name is **Ice-Storm**. Study is the **IceStormManual** (tower cost **−1**). Click a target. One object lands on that tile. It does **not** grow a square of objects.

On **aresden**, **elvine**, **arefarm**, and **elvfarm** the cast is refused. Silent. **No mana**. Helbreath lifts that during Crusade.

An empty target on an allowed map still plants the storm and spends mana.

## While it lives

The target tile stays [walkable](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability). Every tick hits live occupants in target **± 2** (a **5 × 5** around the object).

| Tick | Helbreath |
| --- | --- |
| Hit Point | **3–3 + 5** (**8–14**) |
| Freeze | Ice resist can fail; freeze **20** s |

Hold-Person can fall off on a tick. Paralyze does **not**. Admins are skipped. A tick can kill ([death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution)).

Ice resist is [resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance). The freeze flag is [status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects).

The object lasts **30** seconds, then vanishes. Shared object rules are [dynamic magic effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dynamic-effects).
