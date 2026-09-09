# Status-effect matrix

Status effects interact according to their effect type. Some replace one another, while others can remain active together.

A **kind** is one slot. Names that share a kind are the same pair.

## Slots

| Kind | Names that write it |
| --- | --- |
| Protect | The five protect spells |
| Hold | Hold-Person, Paralyze, special-ability paralyze |
| Invis | Invisibility spell, potion, scroll |
| Poison | Poison, Mass-Poison, cloud ticks |
| Berserk | Berserk, Mass-Berkserk, slate Berserk |
| Freeze | Ice names, Blizzard, special-ability freeze |
| Inhibition | Inhibition-Casting |
| Confuse | Confuse-Language, Confusion, Illusion, Illusion-Movement, Mass-* of those |
| Slate | Invincible / Mana / Exp (and the **10** min clock). Slate Berserk uses the **Berserk** slot |

Detect-Invisibility is not a slot. It only strips Invis.

## Same-kind pairs

Every name of the **same** kind:

| Ask | Result |
| --- | --- |
| Second target while that kind is on | **Ignore.** The clock is not reset |
| After vanish or a strip | A new **Last** starts |
| Mass-* of that kind | Same slot. Still ignore |

There is no stack of two holds, two shields, or two confuses. Wait for the vanish, then recast.

A second slate while any slate flavor is on: **You're already using another slate.**

## Different-kind pairs

Unless a row below names a strip or a block, two different kinds **coexist**. Each keeps its own clock.

| Pair | Interaction |
| --- | --- |
| Protect + any other kind | Coexist. PFM / AMP can still **block a new hostile spell** from writing the other kind |
| Hold + any other kind | Coexist. A **land** strips Hold-Person only. Paralyze stays |
| Invis + any other kind | Coexist. A swing, a cast, Detect, or Recall strips **Invis only** |
| Poison + any other kind | Coexist. **Cancellation** does **not** strip poison |
| Berserk + any other kind | Coexist. Ordinary swings **×2**. Super is not |
| Freeze + any other kind | Coexist. Movement **50%**. Cancellation / warm / ice resist strip freeze |
| Inhibition + any other kind | Coexist. A new pick never starts |
| Confuse + any other kind | Coexist. Cancellation strips Illusion / Illusion-Movement only. Language and Confusion wait the timer |
| Slate Invincible + a new harmful target | Many hits and harmful spells do **not** land. The other kind is not written |
| Slate Mana / Exp + any kind | Coexist. Casts cost **0** mana, or kill exp **×3** |
| Slate Berserk + Berserk spell | Same Berserk slot. **Ignore** |

A dead target takes **no** new kind. A corpse does not refresh a live slot.

## What strips which

| End | Protect | Hold | Invis | Poison | Berserk | Freeze | Inhibition | Confuse | Slate |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Timer / vanish pulse | Y | Y | Y | — | Y | Y | Y | Y | Y |
| **Cancellation** | Y | Y | Y | — | Y | Y | Y | Illusion only | — |
| **Cure** / green SP / poison-tick resist | — | — | — | Y | — | — | — | — | — |
| Swing / cast / Detect / Recall | — | — | Y | — | — | — | — | — | — |
| A **land** on you | — | Hold-Person | — | — | — | — | — | — | — |
| Same-game server map jump / restart | — | — | — | Y | — | — | — | — | — |
| Logout / disconnect | Y | Y | Y | Y | Y | Y | Y | Y | Y |
| Server-change | — | — | — | — | — | — | — | — | Y |

Other kinds keep remaining time across a same-game server jump.

## Immunity that blocks a write

These refuse **before** a pair is stored.

| Gate | What never starts |
| --- | --- |
| Same kind already on | That kind |
| Dead target | Any new kind |
| PFM / AMP | Hostile spells (circle **9+** can punch PFM) |
| Item **AddPR 500+** | Hold / Paralyze |
| Traveler caster | Hold / Paralyze on a player. Protects on a player |
| Safe / no-attack tile | Hold / Paralyze |
| Same city, not **middleland** / Crusade | Hold / Paralyze |
| Hunter / traveler target | Some poisons |
| GM target | Magic and ice resists succeed |
| Slate already on | A second slate |

## Related reading

[status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) · [status delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Status-delays) · [protection rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Protection-rules)
