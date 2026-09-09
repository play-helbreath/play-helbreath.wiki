# Protection effects

A **protect** spell writes one flag on you. While it lasts, some hits never roll, or [defense ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Defense-ratio) jumps. [Resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance) is the dice when that flag is **off**. For exact target-hit math, see [resistance rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Resistance-rules). For exact flag numbers, see [protection rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Protection-rules). Shared status rules (one slot, no refresh) are [status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects).

This page is the five catalogue names, what each covers, and when the flag ends. For how the rings look, see [aura effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Aura-effects). Those five are the protection family ([spell families](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-families)).

## The five names

One protect slot. If any protect is already on, a new one is **ignored** (mana can still be spent in the game). Wait for the vanish line, then recast.

| Spell | Lasts | On | Off | What it does |
| --- | ---: | --- | --- | --- |
| **Protection-From-Arrow** | **60** s | **You are completely protected from arrows!** | **Protection from arrows has vanished.** | A bow shot never injures. Melee still lands |
| **Protection-From-Magic** | **60** s | **You are protected from magic!** | **Protection from magic has vanished.** | Ordinary spells [resist](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance) without a roll (hit pool under **1000**) |
| **Defense-Shield** | **60** s | **Defense ratio increased by a magic shield!** | **Defense shield effect has vanished.** | **+40** defense against melee. Not against a bow |
| **Great-Defense-Shield** | **40** s | Same shield line | Same vanish | **+100** defense against melee. Not against a bow |
| **Absolute-Magic-Protect.** | **60** s | **You are completely protected from magic!** | **Absolute Magic Protection has been vanished.** | Spells resist even when the hit pool is huge |

Circle **9+** names can punch past Protection-From-Magic. If that happens, Helbreath then **halves** the remaining spell damage ([damage magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-magic)). Absolute still holds.

A Crusade meteor pulse is not a spell click. **Protection-From-Magic** still halves it ([Crusade meteor warning and strike](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-meteor)). Abaddon thunder is the same kind of raw subtract: **Protection-From-Magic** or **Absolute-Magic-Protect.** halve it ([Thunder floor](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-thunder)).

Travelers (side **0**) cannot put these on a player. Civic / static NPCs do not take them.

## How you get one

Cast it from [F7](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#cast-magic) onto yourself ([self-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Self-target-magic)) or another live target ([actor-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Actor-target-magic)). A wand or empty hands, no shield, attack mode, and the mana cost still apply.

A civilian (hunter) targeting a **combatant** with a shield does not land. An empty target spends mana and writes nothing.

## When it ends

| End | What you see |
| --- | --- |
| Timer | The matching **vanished** line |
| **Cancellation** | The same vanish; the slot is empty |
| A special that strips magic defense | Vanish; next swing or spell is raw |
| Recast while still on | Nothing new. Wait |

There is no stack of two shields. Great-Defense-Shield does not sit on top of Defense-Shield.

Clothes soak and Vitality absorb still run after a land that was **not** refused. A Defense-Shield only makes the land rarer.
