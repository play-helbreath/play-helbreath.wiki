# Creature specials

Ordinary hunt is patrol, aggro, chase, flee, a swing, or a cast. This page is the **exceptions**: a spawn gift, a berserk glow, a pack leader, a death blast, and a few scripted bodies.

Named bosses are [bosses](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Bosses). Player [summons](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning) and [taming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Taming) are not this list. Event units belong with those events.

## Spawn gifts

A create flag can stamp one gift on a new body, then raise its experience pool ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)). Ordinary `default` Slime boxes do not use these. Higher random-level and event packs sometimes do.

| Gift | What you notice |
| --- | --- |
| Pierce invisibility | It still hunts you while you are invisible |
| Pierce protect | A land **strips** Protection-From-Magic, PFA, or a shield |
| Extra physical absorb | Your swing prints a smaller number |
| Extra magic absorb | Your spell prints a smaller number |
| Poison **15** or **40** | A land can poison you if poison resist fails |
| Death blast | The corpse casts **Fire-Strike** or **Mass-Fire-Strike** on its tile |
| Master mark | Other same-name bodies may follow it |

The gift is rolled at create. It is not a worn [special ability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Special-abilities) item.

## Firm-berserk

Some high-level generators spawn a body already **Berserk**. The name can show that suffix ([status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects)). ExpDice is **doubled** before the spawn pool is rolled. It hits harder the same way a berserk player does.

## Step-back doctrine

A few bodies roll a combat doctrine at create. They step away after **one** or **two** lands, then hunt again ([creature flee](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-flee)). That is not low HP.

## Pack followers

A map-wide random spawn can create a **master** and nearby same-name walkers that follow it ([creature patrol](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-patrol)). The master sometimes skips an idle step. If the master dies, the followers wander.

A player summon is not this pack ([summoning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning)).

## Scripted bodies

These do not use the ordinary claw-or-cast loop the same way. Names sit in the [creature and NPC index](https://github.com/play-helbreath/play-helbreath/wiki/World--Actors).

| Kind | What is different |
| --- | --- |
| **Ice-Golem** | Magic level **11**. No book row for its adjacent pose ([creature magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-magic)) |
| **Energy-Sphere** | Action limit **4**. A melee land **pushes** it; it does not counter |
| **Dummy** | Action limit **3**. Stands. Takes hits. No hunt |
| Tom / shop keepers | Action limit **2**. Stand. Will not die |
| Crusade towers, collectors, generators | Action limit **5**. Shoot or tick from the marker. [Event creatures](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-event) |
| **Wyvern** / **Fire-Wyvern** / **Abaddon** | **3**-tile body. Long reach. [Creature bosses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-bosses) |
| Infernia wipe | Clearing the last live body can open that map’s gate (Apocalypse) |

The dying pose and blast timing are [creature death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-death). The Wyvern fight as a whole is [creature bosses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-bosses).
