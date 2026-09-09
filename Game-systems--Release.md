# Release an item

A **release** takes a worn piece off and puts the icon back in the bag. It is not [drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Drop). The piece is not deleted. There is no confirm box. How you put it on is [equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip). The doll sits on the [equipment panel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Equipment). This page is taking it off on purpose.

## How you take it off

Helbreath:

1. Open **F5** (or grab the worn icon).
2. Drop the piece **inside F6**.
3. Or click the worn sprite on the F5 doll.

Success prints **Item Dagger: equipment has been released.** The icon returns to its saved [pixel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-ordering). You still have the same [50 slots](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-capacity). F6 just shows that icon again.

You can put it back on. Release is not permanent.

## Who can be released

Only a piece that is **on** you. Eat, Gold, Map, and other bag-only rows have nothing to release. The world ignores a release on an icon that is already off.

A second helmet, two-hand, or Santa costume taking the old piece off is occupancy ([equipment positions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-positions)). Those swaps print the same release line.

A gate that wears the piece then strips it is [equipment restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-restrictions), not this drag.

## When it refuses

A skill already running: **You can't release equipment while using current skill.** The piece stays on.

Putting a worn piece on the ground is [drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Drop) after it is off. Handing a worn piece to someone [gives](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give) it: Helbreath releases it first, then transfers.

## What you lose while it is off

The figure and the F5 doll lose that layer. Special totals from an [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) pendant drop until you wear it again. Combat numbers from the piece stop. Those pages own the values.
