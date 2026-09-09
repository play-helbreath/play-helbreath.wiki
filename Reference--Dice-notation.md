# Dice notation

Dice notation describes the random ranges used for damage, recovery, experience, and other rewards.

`÷` is integer divide (floor). Each face of a die is treated as equally likely.

## How to read

| Written | Meaning |
| --- | --- |
| `NdS` | **N** dice. Each die is **1** through **S**. Add them |
| `NdS+B` | That sum, then add **B** |
| `NdS−B` | That sum, then subtract **B** |
| `1dN` | One die, **1** through **N** |
| `1–N` on a roll page | The same as `1dN`, unless that page says otherwise |
| `iDice(N, S)` | The helper. Same as `NdS` |

**N** is how many dice. **S** is how many faces on each die. **B** is a fixed bonus (it may be negative).

## Bounds

| Expression | Minimum | Maximum |
| --- | --- | --- |
| `NdS` | **N** | **N × S** |
| `NdS+B` | **N + B** | **N × S + B** |

Every integer in that span can appear. The middle values are more common when **N** is greater than **1**.

`1dS` can be any face **1** through **S** with the same chance.

## Zero and invalid

If **S** is **0** or less, the roll is **0**. No die is thrown.

If **N** is **0** or less, the roll is **0**. The loop does not run.

A side count that comes from a `÷` can hit this bound. `1d(STR ÷ 12)` at Strength **11** is `1d0` → **0**. The unarmed page then floors that start at **1**.

## Comparisons

The roll happens first. Then the test.

| Written | Hits when |
| --- | --- |
| `1d100 ≤ 70` | **1–70** (70%) |
| `1d100 > 70` | **71–100** (30%) |
| `1d3 == 2` | Exactly **2** (1 in 3) |
| `1d10000 ≤ 2000` | **1–2000** (20%) |
| `1 in K` | Usually `1dK ==` one fixed face |

`1d2` is **1** or **2**, not **0** or **1**. A list slot written `1dN − 1` is **0** through **N − 1**.

## Repeated rolls

Each written roll is a new throw. Two `1d100` steps on the same page are independent.

A page that says “roll again” means a second call, not a reuse of the first face.

## Worked examples

| Written | Expands to |
| --- | --- |
| `1d100` | **1–100** |
| `2d100` | **2–200** (craft Exp) |
| `7d6+17` | **24–59** (Armor-Break target) |
| `3d8+40` | **43–64** (BigRedPotion) |
| `2d(20 ÷ 4)` | `2d5` → **2–10** |
| `1d(10 × 10)` | `1d100` → **1–100**, then that page may multiply |
| `1d3 == 2` | One create in three eligible pulses |
| `(1d(VIT ÷ 10)) − 1` at VIT **10** | `1d1 − 1` → **0** |
| `(1d(VIT ÷ 10)) − 1` at VIT **9** | `1d0 − 1` → **−1** |

Manufacturing Exp `2d(gate ÷ 4)` uses the truncated gate. Alchemy Exp `2d(Difficulty ÷ 3)` does the same.

A creature start written `HDd8 + HD` is **2×HD** through **9×HD**.

## Related reading

[spell values](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-values) · [drop probabilities](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Drop-probabilities) · [spawn probability](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Spawn-probability)
