# Resistance

**Resistance** is a check that can stop a hostile **effect** after the caster already succeeded. It is not [defense ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Defense-ratio) (swings miss). Protection spells that skip this roll are [protection effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects).

This page is the resist classes, what feeds them, and what you see.

## Magic-Resistance

Hostile spells compare the caster’s [magic-hit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Magic-in-combat) pool to your **Magic-Resistance** pool, then build target hit the same way a swing does:

**(their magic-hit ÷ your Magic-Resistance) × 50**, clamped **15–99**. Helbreath rolls **1–100**. At or under target hit, the spell **lands**. Above it, you **resist**.

Your pool starts at the **Magic-Resistance** F8 row, then Helbreath adds **MAG − 50** when [Magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Magic-attribute) is above 50, plus item magic-resist (**AddMR** / add-effect MR). Floor **1**. Creatures use a catalogue resist number instead of that formula ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)). For exact target-hit math, see [resistance rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Resistance-rules).

A resist trains Magic-Resistance. There is no “you resisted” line. The target just does not take the **-NPts** or the status.

**Protection-From-Magic** and **Absolute-Magic-Protect.** skip this dice and always resist (unless a Circle **9+** name punched the hit pool past **1000** / **10000**). Those spells are [protection effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects).

## Poison-Resistance

Poison is two checks in the game:

1. Magic-Resistance (same as any hostile spell).
2. If that **fails**, **Poison-Resistance** + item **AddPR** versus **1–100**. Stay clean only when the roll is **below** the pool (a pool of **1** never succeeds). The row trains on a resist.

A land prints **You were poisoned!** and **Poisoned** on the HP bar. Ticks cannot kill; they stop at **1**. Each tick can also **cure**: Helbreath rolls **Poison-Resistance − 10 + AddPR** (at least **10**). Success clears the word **Poisoned**.

Creatures have **0** poison resist on the apply roll.

## Ice and freeze

A freeze check is **not** Magic-Resistance. Helbreath uses **2 × water-absorb** on you versus **1–100**. A recent thaw / warm effect (about **30** seconds) always resists freeze. Water-attribute creatures ignore ice.

## What resistance is not

| System | Details |
| --- | --- |
| Swing miss | [Defense ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Defense-ratio) |
| Armor soak after a land | [Armor protection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Armor-protection) |
| Fire / earth / air / water **absorb** | Cuts damage **after** a land. Not a resist roll |
| Defense-Shield / arrow protect / AMP duration | [Protection effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects) |
| How long poison or ice **lasts** | [Status delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Status-delays) |

**AddPR 500** or higher also blocks some hold / paralyze names before the status sticks. That is immunity, not this target-hit math.

Exact tables stay in the [Game Rules Reference](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#combat-tables).
