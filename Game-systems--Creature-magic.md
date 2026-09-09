# Creature magic

Some creatures **cast**. The swing when they are next to you is [creature attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-attack). This page is the spell they fire instead of a step, and what that costs.

Who may notice you is [creature aggro](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-aggro). For catalogue mana, magic-hit, and magic level, see [creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics) and the [catalogue](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-statistics). Named spells sit in the [spell index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spells).

## Who casts

A catalogue **magic level** that is not **0**. Farm Slime, Orc, and Skeleton are **0**. They never spend this page.

Mana is a hidden blue bar. It refills every **20** seconds by **1d(max mana ÷ 5)** while magic level is not **0**. A cast spends the spell’s catalogue cost. There is no safe-attack surcharge and no mana-save gear on the creature.

| Name | Magic level | Max mana | Magic-hit |
| --- | ---: | ---: | ---: |
| Orc-Mage | **3** | **150** | **10** |
| Hellbound | **5** | **250** | **20** |
| Liche | **6** | **1000** | **80** |
| Demon | **7** | **2000** | **250** |
| Unicorn | **8** | **2000** | **250** |
| Frost / Nizie | **10** | **700** / **2000** | **80** |
| Ice-Golem | **11** | **0** | **200** |
| Wyvern | **12** | **16000** | **250** |
| Abaddon | **13** | **20000** | **300** |
| Guard-Aresden | **−10** | **1000** | **130** |

Negative magic level still casts. It uses a short Lightning / Lightning-Arrow / Magic-Missile list.

## When it casts

The target must already be acquired. Then, on a hunt tick where you are **not** adjacent:

- you sit inside a **9×7** window (ΔX ≤ **9**, ΔY ≤ **7**);
- a **1-in-2** roll succeeds;
- the chosen name’s mana cost fits the remaining bar;
- the map allows attack.

The figure plays the attack pose, then the spell effect from the caster tile to your tile. Invisibility on the caster drops. The next action waits an extra **2** seconds.

[Protection-From-Magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects) on you can make some casters skip the spell and close or walk instead.

A no-attack map prevents the spell. Hold on the caster blocks the whole hunt tick, same as a swing.

If those checks fail, the tick is a [chase](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-chase) step or a claw.

Ice-Golem never uses the 9×7 table. On an adjacent target it calls a spell index that has **no row** in the Helbreath magic list. You see a pose, not a named book spell.

Towers and a Catapult fire **Mass-Fire-Strike** from the marker. These are creature attacks.

## What it picks

Each magic level has a **fallback list**. The actor takes the first name it can afford. Some top names also need a dice (Demon **1-in-5** for Bloody-Shock-Wave; Unicorn **1-in-3** for Paralyze; Wyvern **1-in-3** for Blizzard).

| Level | First picks (then cheaper) | Example names |
| --- | --- | --- |
| **1** | Magic-Missile | Low-level casters |
| **2** | Energy-Bolt, Magic-Missile | Low-level casters |
| **3** | Fire-Ball, Energy-Bolt | Orc-Mage |
| **4** | Fire-Strike, Lightning-Arrow, Fire-Ball, Energy-Bolt | Mid casters |
| **5** | Lightning, then the level-**4** list | Hellbound, Cyclops, Cannibal-Plant |
| **6** | Lightning-Bolt, then the level-**5** list | Liche |
| **7** | Bloody-Shock-Wave, Mass-Fire-Strike, Energy-Strike, Lightning-Bolt, Lightning | Demon, Fire-Wyvern, Gagoyle |
| **8** | Paralyze, Energy-Strike, Lightning-Bolt, Lightning | Unicorn |
| **9** | Lightning-Strike only | Tiger-Worm |
| **10** | Ice-Strike only | Frost, Nizie |
| **12** | Blizzard, Mass-Chill-Wind | Wyvern |
| **13** | Earth-Shock-Wave, Meteor-Strike | Abaddon |
| **< 0** | Lightning, Lightning-Arrow, Magic-Missile | Guard-Aresden |

A spent bar falls down that list. An empty bar is a chase or a claw until the **20**-second mana tick.

## What a land does

The target is the same spell a player would have clicked. Damage names use [damage magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-magic). Status names use [status magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-magic). Storms and fields use those pages.

Target-hit uses the creature’s **magic-hit** against your [Magic-Resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance):

**(magic-hit ÷ Magic-Resistance) × 50**, clamped **15–99**.

You do not get a “resisted” line. A land still prints **-NPts** or the status line that spell already owns.

Mana is subtracted even if no target is affected. The pose still went out.
