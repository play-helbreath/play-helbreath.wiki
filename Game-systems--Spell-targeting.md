# Spell targeting

Rules that every F7 target shares. For per-name target and footprint, see [spell targets](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-targets). How a **swing** picks a body is [target selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection). Self, actor, tile, and area **shapes** are related articles. Cancel is [casting interruption](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Casting-interruption). For the click sequence, see [targeted magic input](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Targeted-magic).

## How you name a target

A waiting spell **steals the next world click**. That tile is the target. There is no confirm box and no sticky ring.

Left-click a figure or an empty square. Right-click or **Esc** prints **Canceled** and drops the wait. A left-click is never a cancel. For the blue / red spell pointer, see [cursor states](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Cursors).

The target is a **tile on this map**. A body that stands on it is looked up when the spell takes effect. See the actor-target and area-target guides for eligible targets.

## How far

There is no melee-style king-move range and no **“out of range”** line. If the tile is still in your [visibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility) window (about **ten** east or west and **eight** north or south), you may click it.

A target off this map, or outside the map’s edges, is ignored. The pose may have played. Mana does not move.

The **range** numbers in the catalogue are the **footprint** of splash, line, and field names. They are not how far the click may travel. Those shapes are related articles.

## Where the target is legal

| Place | What happens |
| --- | --- |
| A map that does not allow attack at all | Every name is refused. Silent. No mana |
| You stand on a no-attack or protected tile (the `default` pad, shop floors, and similar) | **Offensive** catalogue names refuse. Silent. No mana. Heal and other utility / protection names may still run. Pads: [map safe zones](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-safe-zones) |
| Some Heldenian safe windows | Hostile type names refuse. Silent |
| A target you can see on an open field, farm, or dungeon | The target is accepted. Damage and protection rules determine who is affected |

A target on a safe tile is **not** a shared refuse for every attack name. Some later names (Hold, fields) add their own tile checks.

[Safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack) does not block the target. It raises the [mana](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mana-costs) in the game.

## What you see

A legal target starts the resolve. Nearby clients already floated **SpellName!** with the pose.

A refused target is usually **silent**. You do not get a range line, a “safe zone” line, or a second book prompt.

Empty targets that the world still accepts spend mana and then do nothing. That is a land, not a cancel ([mana costs](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mana-costs)).
