# Status effects

A **status** is a timed flag the world hangs on you: hold, poison, invis, berserk, a [protect](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects), and the rest. For the catalogue, see [status effects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Status-effects). This page is the shared life of those flags. How a status **spell** targets and resists is [status magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-magic). Named spells stay in the [spell index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spells). For per-name timers, see [spell durations](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-durations). For how **Last** runs, see [status delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Status-delays).

## Shared rules

| Rule | Helbreath |
| --- | --- |
| One slot per **kind** | Hold-Person and Paralyze share hold. All five protects share protect. Language / Confusion / Illusion / Illusion-Movement share confuse |
| Already on | A second spell of the **same** kind is ignored. It does not refresh |
| Duration | Catalogue **Last** seconds, then a **1** s pulse prints the vanish line ([status delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Status-delays)) |
| Hostile apply | Usually after [resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance) fails (protects skip that dice) |
| Dead target | New statuses do not stick |
| **Cancellation** | Clears protect, hold, invis, illusion, ice, berserk, and Inhibition. **Not** poison |

Wait for the vanish, then recast. There is no “stack two holds.”

## What you see

The event list names the flag. Nearby players see the glow, the invis hide, or the frozen step. For how those glows look, see [aura effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Aura-effects). F5 does not list statuses. Poison also writes **Poisoned** on the [HP](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hp) bar. For shell icons, see [status indicators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-indicators).

| Status | Lasts | On | Off | How else it ends |
| --- | ---: | --- | --- | --- |
| [Protect](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects) set | 40–60 s | The matching protect line | The matching vanish | Cancellation or a strip |
| Hold-Person | **30** s | **You were bounded by a Hold Person spell! Unable to move!** | **Hold person magic effect has vanished.** | A **land** on you. Abaddon thunder also prints the vanish ([Thunder floor](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-thunder)) |
| Paralyze | **50** s | **You were bounded by a Paralysis spell! Unable to move!** | **Paralysis magic effect has vanished.** | Cancellation. A land does **not** break it. Abaddon thunder still prints the vanish |
| Invisibility | **60** s | **You are now invisible, no one can see you!** | **Invisibility magic effect has vanished.** | A swing, a cast, Detect-Invisibility, Cancellation. Rows: [potions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Potions), [scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Scrolls) |
| Poison | Until cured | **You were poisoned!** | **Poisoning cured!** | [Poison-Resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance) tick, **Cure**, or a green [Staminar Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sp) potion. Stops [HP](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hp) at **1** |
| Berserk | **40** s | **Berserk Magic Casted!** | **Berserk mode released.** | Ordinary swings deal **×2**; Super does not — [damage](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-resolution) |
| Freeze | The ice name’s freeze seconds | **You have been frozen! Your movement decreases to 50%.** | **Freeze effect released.** | Warm / thaw, ice [resist](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance), Cancellation |
| Inhibition-Casting | **40** s | No event-list line | No event-list line | [Magic in combat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Magic-in-combat) will not start. Cancellation clears it |
| Confuse-Language | **120** s | **No one understands you because of language confusion magic!** | **Language confuse magic effect has vanished.** | Timer |
| Confusion | **20** s | **Confusion magic casted, impossible to determine player allegience.** | **Confusion magic has vanished.** | Timer |
| Illusion | **20** s | **Illusion magic casted, impossible to tell who is who!** | **Illusion magic has vanished.** | Cancellation |
| Illusion-Movement | **30** s | **You are thrown into confusion, and you are flustered yourself.** | **At last, you gather your senses.** | Facing flip is on [facing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Facing-requirements). Cancellation |

**You cannot attack while held** is the Hold / Paralyze refuse on a swing.

A slate **Berserk** is the same flag for **10** minutes ([slates](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Slate)). It still occupies the Berserk slot.

## Immunity and refuse

| Who / what | Result |
| --- | --- |
| Same kind already on | Silent ignore |
| Traveler casting Hold / Paralyze | No effect on players |
| Safe / no-attack tile | Hold / Paralyze refuse |
| Same city, not **middleland** / Crusade | Hold / Paralyze refuse |
| Item **AddPR 500** or higher | Hold / Paralyze never stick |
| Hunter / traveler target | Some poisons refuse |
| GM | Magic and ice resists always succeed |
| Protection-From-Magic / Absolute-Magic-Protect. | Hostile spells never apply — [protection effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects) |
