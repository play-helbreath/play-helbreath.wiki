# Magic in combat

How to open **F7** and click a name is [cast magic](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#cast-magic). This page is a spell **inside a fight**: eligibility, the target, the pose, the two rolls, and what a hit on you does to a cast.

Resist is [resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance). Protection spells are [protection effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects).

## Before the target

| Need | Refusal |
| --- | --- |
| A learned name | Empty book. Nothing to click |
| [Attack mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode) | Helbreath: **You can't cast magic in peace mode.** Starting a spell **Tabs you in** |
| Casting equipment | Remove the Dagger and any shield. A wand may remain equipped |
| Enough [mana](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mana-costs) | Helbreath blocks the click |
| Not using a skill | **Can't cast while using a skill.** |
| Alive, not Inhibition-Casting | The cast never starts. The flag is [status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) |

[Safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack) still lets the spell through. It **raises the mana cost** about **40%** except in a fight zone.

## The target

A waiting spell **steals the next world click**. That tile is the spell target, not a swing ([target selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection)).

Some names are self or empty ground (Heal, Create-Food). Hostile names want a live body or a tile those bodies stand on. Shared range and safe-tile rules are [spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting). There is no “out of range” line; if you can still [see](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility) it, you can try.

**Esc** or a Helbreath right-click prints **Canceled** and drops a waiting target ([casting interruption](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Casting-interruption)). The mana is not spent yet.

## The pose

The figure takes the cast pose ([casting delay](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Casting-delay); [magic delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Magic-delays); [combat poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Combat-poses)). Nearby clients float **SpellName!** (the catalogue name plus **!**).

Helbreath then rolls **cast success** (circle, **Magic** skill, [Intelligence](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Intelligence) **(INT − 50) ÷ 2** after 50, level-versus-circle, weather). Fail: a damage event with **0**. Mana is not the fail here — the click already required it.

Hunger **10** or below, or **0** Staminar Point, has about a **1 in 10** chance to waste a would-be success the same way.

When the bar actually falls is [mana costs](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mana-costs). A missed Helbreath success roll spends **nothing**. Invis drops when the cast is accepted.

## Landing (not target hit)

A hostile spell does **not** use [hit ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hit-ratio). It builds a **magic-hit** pool from the **Magic** skill, then **MAG − 50** when [Magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Magic-attribute) is above 50, plus circle-versus-level and item AR. Circle **9+** names punch through ordinary magic defense.

Whether the target **resists** that pool is [resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance). Damage scale (**MAG ÷ 3.3%**) is already on the Magic attribute page. After a land, [Hit Point](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hp) falls the same way as a swing: **-NPts**, sometimes **Critical!**

## Interruption and retaliation

A land on **you** clears a running **skill**. A spell target already **sent** still resolves; walking after the pose starts does not cancel it.

You can be swung at while the pose plays. The target can swing back. Peace after the Tab does not rewind a spell already accepted.

**Hold** / dead: no new cast.
