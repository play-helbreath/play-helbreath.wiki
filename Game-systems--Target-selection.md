# Target selection

A combat target is the **tile you click**, and the live body on it. There is no sticky selected-target ring. Move the pointer off a figure and you are no longer aiming at it.

[Target and inspect](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#target-inspect) is the hover name. For the marks, see [target indicators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Target-indicators). [Combat mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode) is whether a swing can injure. [Safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack) is who that swing will refuse. This page is how the target is chosen, kept, and lost.

## How you pick a target

Point at the figure. The name on it is the inspect. Then:

| Client | How you name the target |
| --- | --- |
| Helbreath | Left-click or right-click the tile they occupy |

Helbreath keeps issuing while the button is down. Each tick reads the tile under the mouse again. That is not a locked object. Release and the target is gone.

A click on **empty** ground [walks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walking) or [paths](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Click-to-move). It is not an attack.

A waiting spell steals the next world click. That target is a cast, not a combat target ([spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting)). Cancel it first — [cast magic](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#cast-magic).

You cannot start a swing while dead.

## Actor or tile

The client looks up the **live occupant** of the clicked tile and sends that object with the target coordinates.

- If they are still on that tile, they are the target.
- If they stepped **one** tile away, Helbreath follows them onto the new square.
- If they moved farther, the swing stays on the old tile. Empty target: the pose can still play (a miss, or a [mine](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-skill) if a vein is there).
- A [corpse or Pretend-Corpse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy) is not a live occupant. That click walks or picks up; it does not hit the body.
- Your own tile is a [pickup](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up) when a pile is there, not a swing at yourself. The world will not injure you with your own object id.

## Who a Helbreath click will attack

Ordinary click (no Ctrl) and **Ctrl+click** are different.

| Under the mouse | Ordinary click | Hold Ctrl and click |
| --- | --- | --- |
| Hostile creature | Attack if in reach; otherwise the click walks you in | Attack |
| ShopKeeper-W, Howard, Tom | [Talk](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue) | **No** attack (the click does nothing) |
| Other civic NPC, Guard, Unicorn | [Talk](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue) in peace; otherwise nothing | Attack |
| Enemy-city player or criminal | Attack only if **Auto Attack** is on | Attack |
| Same-city or friendly player | No attack | Attack (then [safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack) / [PvP](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Player-versus-player)) |
| Invisible figure | Usually not drawn; you cannot point at an unseen enemy | Refused |
| Empty tile or corpse | Walk | Walk, or a right-click [turn](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Turning) |

**Ctrl+A** toggles Auto Attack. Helbreath prints **Auto Attack Mode has been enabled.** or **Auto Attack Mode has been disabled.** It starts **off**. That switch only lets an ordinary click treat an **enemy player** as a target. It does not let you ordinary-click a same-city ally. Hold Ctrl for that.

Right-click uses the same target rules. Civic names do not open talk from the right button.

The sword cursor means the figure under the pointer is hostile. A talk-style cursor means friendly or neutral. For those shapes, see [cursor states](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Cursors). For names and (Enemy) / (Friendly), see [target and inspect](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#target-inspect). When that target is an enemy is [hostility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hostility).

[Facing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Facing-requirements) is computed toward this target on a click. How far the target may be is [attack range](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-range). How long until the next swing is [attack cadence](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-cadence). Too far for that weapon is a walk, not a hit.

## When the target is lost

The target is gone when:

- you release the mouse or finish the one swing
- you click another tile or figure — the new target **replaces** the old; nothing is queued
- they die, leave the live slot, or leave your [visibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility) window
- they step more than one tile off the clicked square
- a spell-point click takes the mouse
- you die or are held

Point somewhere else and click again. That is retarget.

## Invalid target, after the click

The target can be legal and still do nothing useful:

| Outcome | Why |
| --- | --- |
| Pose, no injury | [Peace](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode), or [safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack) skipped an ally |
| Pose, empty target | Nobody live on that tile; or they already left |
| No command at all | Helbreath refused the click (friendly player without Ctrl, civic talk, invisible + Ctrl, ShopKeeper-W / Howard / Tom + Ctrl) |
| No damage on a live target | Already dead; hunter / town standing is [criminal actions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Criminal-actions) |

Play Helbreath target rules when the two clients disagree.
