# Protection rules

Protection spells share a single protection effect: applying another replaces the current one.

One slot. A second protect is **ignored**. Mana can still be spent. There is no stack.

## Flags

Stored as `value4` on the protect type:

| `value4` | Spell | Lasts | While on |
| ---: | --- | ---: | --- |
| **1** | Protection-From-Arrow | **60** s | A bow shot returns **0** (arrow still spent). Melee is unchanged |
| **2** | Protection-From-Magic | **60** s | Hostile spells resist if their magic-hit is **< 1000**. A land that punched through (hit **≥ 10000**, then −10000) deals **half** remaining spell damage |
| **3** | Defense-Shield | **60** s | Live defense **+40** on melee / unarmed only |
| **4** | Great-Defense-Shield | **40** s | Live defense **+100** on melee / unarmed only |
| **5** | Absolute-Magic-Protect. | **60** s | Hostile spells always resist. No punch-through |

Energy-Sphere magic skips the PFM half. A Crusade meteor pulse and Abaddon thunder are not spell clicks: **2** or **5** still **halve** that raw subtract.

## Apply

A live target, empty hands, attack mode, and the mana cost still apply. Then:

| Gate | Result |
| --- | --- |
| Slot already non-zero | No write |
| Caster is a traveler (side **0**) targeting a player | No write |
| Hunter targeting a combatant | No write |
| Civic / static NPC (`actionLimit ≠ 0`) | No write |
| Empty target | No write |

Self-cast is legal. Timer starts at catalogue last-time seconds.

## Remove

| End | What happens |
| --- | --- |
| Timer | Matching vanish line. Slot **0** |
| **Cancellation** | Same vanish. Slot **0** |
| Special ability type **2** (strip magic defense) on a land | Vanish. Slot **0**. Next swing or spell is raw |

Great-Defense-Shield does not sit on top of Defense-Shield.

## Related reading

[protection effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects) · [resistance rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Resistance-rules)
