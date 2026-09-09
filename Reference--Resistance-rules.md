# Resistance rules

Resistance can prevent hostile magic, poison, or freezing. Each effect uses its own checks. For how you read the classes, see [resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance). For flags that skip a roll, see [protection rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Protection-rules).

`÷` is integer divide (floor). There is no “you resisted” line. The target just does not take the **-NPts** or the status.

## Magic-Resistance

Player pool, in order:

1. F8 **Magic-Resistance** (skill **3**)
2. Item **AddMR**
3. **(MAG + Angel MAG) − 50** if that sum is **> 50**
4. Item **AddResistMagic**

Floor **1**. Creatures use their catalogue magic-resist number instead.

Then target hit is the same clamp as a swing:

**floor(50 × their magic-hit / your resistance pool)**, clamped to **15–99**. This ratio uses fractional division before the final rounding down; for example, magic-hit **25** against resistance **40** gives **31**, not zero.

Roll **1–100**. **≤ target** lands. **> target** resists and trains skill **3**.

Before that roll, Helbreath can skip it:

| Gate | Result |
| --- | --- |
| **Absolute-Magic-Protect.** | Always resist |
| **Protection-From-Magic** and their magic-hit **< 1000** | Always resist |
| Magic-hit **≥ 10000** (Circle **9+**) | Subtract **10000**, then roll |
| Energy-Sphere target | Always land (resist fails) |
| Hero bonus **2** on the target | Their magic-hit **+50** before target |

## Poison-Resistance

Poison is **two** checks.

1. Magic-Resistance, same as any hostile spell.
2. If that **lands**, **Poison-Resistance** (skill **23**) + item **AddPR** versus **1–100**.

Apply: resist succeeds only when the roll is **strictly below** the pool. A pool of **1** never succeeds (every roll is **1–100**). A pool of **0** (creatures) always poisons. A success trains skill **23**.

Tick cure, each poison tick:

**max(10, mastery − 10 + AddPR)** versus **1–100**, **≤** succeeds. Clears **Poisoned**. Ticks stop Hit Point at **1**.

**AddPR ≥ 500** also refuses Hold / Paralyze after Magic-Resistance already failed. That is immunity, not target-hit math.

## Ice / freeze

Not Magic-Resistance.

| Target | Pool | Resist if |
| --- | --- | --- |
| Player | **2 × water-absorb**, floor **1** | **1–100 ≤ pool** |
| Player, warm / thaw in the last **30** s | — | Always |
| Water-attribute creature | — | Always |
| Other creature | catalogue MR − (MR ÷ 3) (about **⅔**), floor **1** | **1–100 ≤ pool** |

## Worked cases

| Check | Pools | Roll | Result |
| --- | --- | --- | --- |
| Magic. Hit **20**, MR **20** | Target **50** | **50** | Lands |
| Magic. Hit **20**, MR **20** | Target **50** | **51** | Resists |
| Magic. MAG **60**, skill **20**, no items | Pool **30** | — | Target uses **30** |
| Poison apply, PR **50** | — | **49** | Stays clean |
| Poison apply, PR **50** | — | **50** | Poisoned |
| Poison apply, PR **1** | — | any | Poisoned |
| Poison tick, mastery **0** | Cure **10** | **10** | Cured |
| Ice, water-absorb **20** | Pool **40** | **40** | No freeze |
| Ice, water-absorb **0** | Pool **1** | **1** | No freeze |
