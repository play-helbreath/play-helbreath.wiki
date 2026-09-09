# Status effects

A **status** is a timed flag the world hangs on you. For shared life, see [status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects). For how a spell targets, see [status magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-magic). For the five shields, see [protection effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects). For per-name **Last**, see [spell durations](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-durations). For how **Last** runs, see [status delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Status-delays). For spell → flag, see [spell effects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-effects).

## Shared rules

| Rule | Value |
| --- | --- |
| Slot | One flag per **kind**. A second name of that kind is ignored. It does not refresh |
| Dead target | New statuses do not stick |
| **Cancellation** | Clears protect, hold, invis, illusion, ice, berserk, and Inhibition. **Not** poison |
| F5 | Does not list statuses. Poison also writes **Poisoned** on the HP bar |

Wait for the vanish, then recast. There is no stack of two holds.

## Every kind

| Kind | Names that write it | Lasts | How else it ends |
| --- | --- | --- | --- |
| Protect | The five [protect](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects) spells | **40–60** s | Cancellation or a strip |
| Hold | **Hold-Person**, **Paralyze**, special-ability paralyze | **30** / **50** / **10** s | Hold-Person: a **land**. Paralyze: Cancellation. A land does **not** break Paralyze |
| Invisibility | **Invisibility** spell, potion, **Invisibility** scroll | **60** s | A swing, a cast, Detect-Invisibility, Cancellation, Recall |
| Poison | **Poison**, **Mass-Poison**, Cloud-Kill / Poison-Cloud ticks | Until cured | [Poison-Resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance) tick, **Cure**, or a green SP potion. Stops HP at **1** |
| Berserk | **Berserk**, **Mass-Berkserk**, slate Berserk | **40** s or slate **10** min | Ordinary swings **×2**. Super is not doubled |
| Freeze | Ice names, **Blizzard**, special-ability freeze | Ice **Last** or special **30** s | Warm / thaw, ice resist, Cancellation |
| Inhibition | **Inhibition-Casting** | **40** s | Cancellation. No ON / OFF event line |
| Confuse | **Confuse-Language**, **Confusion**, **Illusion**, **Illusion-Movement**, Mass-* of those | **120** / **20** / **20** / **30** s | Timer. Cancellation clears Illusion and Illusion-Movement |

Mass names hang the same kind. They do not add a second slot.

Special-ability freeze **30** s and paralyze **10** s use these slots if they are free ([special abilities](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Special-abilities)).

## Slate slot

A completed **AcientTablet** uses a **different** slot ([slates](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Slate)). One flavor at a time: **You're already using another slate.**

| Flavor | Lasts | What it does |
| --- | --- | --- |
| Berserk | **10** min | The ordinary Berserk flag |
| Invincible | **10** min | Hits and many harmful spells do not land |
| Mana | **10** min | Casts cost **0** mana |
| Exp | **10** min | Kill experience **×3**. Party mates are not |

A server-change or logout clears the slate. Heldenian maps can eat the tablet and grant nothing.

## What is not a status

| Thing | Details |
| --- | --- |
| Hero clothes / four-piece bonus | [Hero status](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hero-status) |
| Pretend-Corpse | [Pretend-Corpse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pretend-corpse) |
| Hunger, Magical-Ability clock | [Hunger](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunger), [special abilities](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Special-abilities) |
| Fire-Field / Ice-Storm tiles | [Fields](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Fields) |
| Detect-Invisibility | Reveal only. No target flag |
