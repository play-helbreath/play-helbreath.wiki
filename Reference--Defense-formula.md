# Defense formula

Defense is the defender’s evasion rating. Comparing it with the attacker’s hit rating determines the chance that an attack connects.

For the percentage and hit-chance calculations, multiply before discarding the fractional result. F5 does not display these hidden defense values.

## Stored pool

On equip rebuild the stored pool starts at **2 × (DEX + Angel DEX)**, then adds:

| Source | When |
| --- | --- |
| Armor / shield listed defense | Worn piece’s catalogue e1 |
| Completion extra | **trunc(completion bonus × listed defense / 200)** on a manufactured piece, where truncation discards the fraction toward zero |
| Jewelry add-effect DR | Add-effect **4** (e2) |

The stored pool cannot sit at **0**. After a completion cut it is floored at **1**.

Creatures use a catalogue number, not **2 × DEX** ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)).

## Live defense

Each incoming physical swing then builds a live number, in order:

1. Start from the stored pool.
2. Add item **DR** (rare **Defense Ratio+N** and other AddDR).
3. Melee / unarmed only: **Defense-Shield +40** or **Great-Defense-Shield +100**.
4. If the attacker’s facing equals yours (they are [behind](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Facing-requirements) you), **halve** the live pool.
5. If the pool is below **1**, set **1**.

Those two shield spells do **not** raise defense against a bow. **Protection-From-Arrow** refuses the shot entirely (no target-hit roll).

## Target-hit compare

**Target hit = floor(50 × their live hit / your live defense)**

Then clamp **15–99**.

Helbreath rolls **1–100**. If the roll is **at or under** target hit, the swing lands.

A target of **15** still lands on a **15**. A target of **99** misses only on **100**.

After a Helbreath land, hunger **≤ 10** or SP **0** has a **1 in 10** chance to waste the hit ([hunger rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hunger-rules)). That is not a target-hit change.

## Worked cases

No armor, no Angel, no DR, no shield spell, not behind. Attacker live hit **70** (unarmed skill **20**).

| DEX | Stored / live | Target hit | Helbreath land |
| ---: | ---: | ---: | --- |
| 10 | **20** | **99** (`175` clamped) | **1–99** |
| 14 | **28** | **99** (`125` clamped) | **1–99** |
| 50 | **100** | **35** | **1–35** |
| 60 | **120** | **29** | **1–29** |

DEX **50** from behind: live **50**, target **floor(50 × 70 / 50) = 70**.

DEX **14** plus Defense-Shield **+40** (melee): live **68**, target **51**.

## Related reading

[defense ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Defense-ratio) · [hit formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hit-formula) · [armor](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Armor-formula)
