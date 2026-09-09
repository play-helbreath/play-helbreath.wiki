# Fields

A field is an **area that keeps ticking** after the pose. Six catalogue names plant one. For shared object rules, see [dynamic magic effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dynamic-effects). For type IDs, see [dynamic objects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects). For how you target, see [field magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Field-magic), [wall magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wall-magic), and [storm magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Storm-magic).

## Shared rules

| Rule | Value |
| --- | --- |
| Town refuse | `aresden`, `elvine`, `arefarm`, `elvfarm`. Silent. **No mana**. Helbreath lifts this during Crusade |
| One object per tile | A busy square is skipped. The rest still land |
| Walk | The tiles stay [walkable](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability) |
| Last | **30** s, plus **1–4** s |
| Tick | About every **3** s in the game |
| Details | The caster. Leaving the map does not pick the field up |
| Empty target | Still plants and spends mana |
| Crime | Dropping a field on an innocent can be a [crime](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Criminal-actions) |

## Every field

| Name | Shape | Objects | Tick box | Helbreath tick | Extra |
| --- | --- | --- | --- | --- | --- |
| **Fire-Field** | Target **± 1** (**3 × 3**) | `fire` on each free tile | Placed tile and a neighbor | **1–6** | — |
| **Poison-Cloud** | Target **± 1** (**3 × 3**) | Poison-cloud stages | Placed tile and a neighbor | **1–6** | Can [poison](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance) |
| **Spike-Field** | Target **± 2** (**5 × 5**) | `spike` | The spike tile only | **1–6** | — |
| **Cloud-Kill** | Target **± 2** (**5 × 5**) | Poison-cloud stages | Placed tile and a neighbor | **1–8** | Can poison |
| **Fire-Wall** | Five tiles across the target | `fire` | Fire tile and a neighbor | **1–6** | Line is perpendicular to you→target |
| **Ice-Storm** | One target tile | `ice-storm` | Target **± 2** (**5 × 5**) | **3d3+5** (**8–14**) | Freeze **20** s |

The square does **not** turn with facing. Walls do not clip it.

**Fire-Wall** does. Facing north or south lays **east–west**. Facing east or west lays **north–south**. A diagonal target lays a diagonal wall.

A tick can kill ([death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution)). Hold-Person can fall off. Paralyze usually does not (Ice-Storm).

When the timer ends, the sprites vanish. There is no extra event-list line.

## What is not a field

| Name | Why |
| --- | --- |
| Energy-Bolt / Fire-Ball splash | One resolve. No leftover object |
| Chill-Wind / Ice-Strike | One ice box. No leftover object |
| Blizzard | Line, then a one-shot box |
| `fire2` / `fire3` | Leftover fire, not a target square |
| Detect-Invisibility | Reveal box. No tick |
