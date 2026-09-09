# Derived-stat formulas

Derived statistics combine attributes, skills, and equipment into the values used by combat and other activities.

For what each row *means*, see [derived statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Derived-statistics). For which attribute feeds it, see [attribute effects](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attribute-effects).

`÷` is integer divide (floor). Angel STR / DEX / INT / MAG is added to that attribute **before** the line that names it, unless a row says otherwise.

## Offensive

| Name | Inputs (order) | Result | Clamp / unit |
| --- | --- | --- | --- |
| Hit-ratio pool | **50** + weapon-skill mastery (or Hand-Attack if unarmed) + **DEX − 50** if DEX **> 50** + item AR + Super **+100** + Dash **+20** | Accuracy pool | Integer points. Bow weather then cuts **5 / 10 / 25%** of the current pool. Full order on [hit formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hit-formula) |
| Target hit (swing) | **(attacker hit ÷ target defense) × 50** | Land chance | **15–99**. Then Helbreath rolls **1–100** ≤ target |
| Unarmed power | **1–(STR ÷ 12)** | Bare-hand roll | Minimum **1** |
| Armed STR bonus | Weapon dice, then **+ (STR / 5)%** of that roll | Extra melee | Keep the fractional percentage and round the final damage |
| Bow STR dice | **1–(STR ÷ 20)** | Extra bow | Helbreath only. Added after the shot |
| Weapon speed | Listed Speed **− ((STR + Angel STR) ÷ 13)** | effective speed **0–15** | Integer. Each attack frame waits **78 + 12 × live** ms. Full order on [weapon speeds](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weapon-speeds) |
| Magic-hit pool | Base magic-hit + **MAG − 50** if MAG **> 50** | Spell connect pool | Helbreath. Compared like a swing |
| Spell scale | Spell base × **(100 + MAG ÷ 3.3)%** | Many damaging names | Same Helbreath. |
| Cast-success add | Circle / Magic-skill / level, then **+ (INT − 50) ÷ 2** if INT **> 50** | Finish chance | Helbreath only |

Behind halves **the target’s defense** before target hit, not your pool.

## Defensive

| Name | Inputs (order) | Result | Clamp / unit |
| --- | --- | --- | --- |
| Defense-ratio pool | **2 × DEX**, then armor / shield listed defense, then item DR, then Defense-Shield **+40** or Great-Defense-Shield **+100** | Evasion pool | Minimum **1**. Shield spells do **not** apply to bows. Full order on [defense formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Defense-formula) |
| Target hit (taken) | **(their hit ÷ your defense) × 50** | Chance they land | **15–99**. Helbreath then rolls **1–100** |
| Vitality absorb | **(1–(VIT ÷ 10)) − 1** | Points off a land | Helbreath dice. Create VIT **10** → **0** |
| Magic-Resistance pool | F8 Magic-Resistance + **MAG − 50** if MAG **> 50** + item MR | Resist pool | Minimum **1**. Creatures use a catalogue number. Full checks on [resistance rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Resistance-rules) |
| Target hit (spell) | **(their magic-hit ÷ your MR) × 50** | Chance the effect lands | **15–99**. Resist trains the skill |

**Protection-From-Magic** skips the resist dice.

## Economy and standing

| Name | Inputs (order) | Result | Clamp / unit |
| --- | --- | --- | --- |
| Shop buy cut | Catalogue price, then **− (CHR − 10) ÷ 4%** | Gold paid | Never at or below **half**. CHR **10** → **0%** |
| War summon points | **CHR × 300** | Event work pool | **Maximum summon points: 12000 points.** at CHR **40** |
| Skill ceiling | **2 ×** matching attribute (or **2 × level** for Magic-Resistance) | F8 row cannot pass | Angel counts on the matching attribute |

Guild founding is a **gate** (CHR **≥ 20** and level **100**), not a rebuild.

## Resource pointers

| Name | Details (later or other) |
| --- | --- |
| Max HP | [HP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hp-capacity) |
| Max MP | [MP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Mp-capacity) |
| Max SP | [SP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Sp-capacity) |
| HP regen | [HP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hp-regeneration) |
| MP regen | [MP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Mp-regeneration) |
| SP regen | [SP regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Sp-regeneration) |
| Carry / Max.Load | [Carry capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Carry-capacity) |
| Skill SSN / +1% | [Skill mastery progression](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-progression) |

Wear floors (**STR × 100**, catalogue effects **10–15**) are gates, listed on [attribute effects](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attribute-effects).
