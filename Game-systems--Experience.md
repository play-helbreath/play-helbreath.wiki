# Experience

**Experience** is the running total used to raise your level. **F5** shows the total and the next threshold. Point at the middle HUD strip or hold **Ctrl** to see **Rest Exp**, the remaining experience display.

Experience awards are collected briefly before appearing on the character sheet. A creature's death and its experience notification need not occur at the same instant.

## Award timing

Awards first enter an experience reserve. About every **10 seconds**, the reserve is added to your displayed total and cleared. The game can then report **Exp has been increased by Npoints.** An empty reserve produces no message.

The level check follows this update. One update can grant several levels when enough experience has accumulated. On a **no-penalty / no-reward** map, the reserve is discarded instead of added.

## Creature experience

A wild creature's initial experience pool is rolled as **ExpDice d4 + ExpDice** when it appears. The killing blow awards one third of that pool plus its remaining experience. Earlier magic hits can award part of the remainder; not every hit is eligible, and summoned creatures do not pay ordinary kill experience.

Read [creature experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-experience) for attribution, remaining-pool rules, and restrictions. Item drops follow a separate [drop procedure](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Monster-drops).

## Level and farm scaling

The award is adjusted using the recipient's level and map before party sharing.

| Condition | Award scale |
| --- | --- |
| Levels **1–80** | Approximately **(80 − level) × 0.025 + 1.025**: **3×** at level 1 and **1.025×** at level 80. |
| Level **81+**, outside the farms | Unscaled award. |
| `arefarm` or `elvfarm`, levels **81–99** | **One quarter** of the award. |
| `arefarm` or `elvfarm`, level **100+** | **One tenth** of the award. |

For example, an award of **100** at level **40** becomes approximately **202** after the fractional part is removed. Actual grants also depend on the source and any applicable bonuses.

## Party sharing

A confirmed party can share a qualifying award among living members on the **same map**. If the scaled award is below **10**, only the source player receives it. With **2–8** eligible members, shares are even and include a party-size bonus; they are not divided in proportion to level despite the wording in the invitation.

| Eligible members | Party-size bonus |
| --- | --- |
| 2 | 2% |
| 3 | 5% |
| 4 | 7% |
| 5 | 10% |
| 6 | 14% |
| 7 | 17% |
| 8 | 20% |

The attacker can receive an additional **one tenth of a share**. A character using **Pretend-Corpse** counts toward the division but receives no share. Dead and off-map members do not receive it. See [party experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party-experience) for rounding and worked examples.

## Other sources and bonuses

| Source | Award |
| --- | --- |
| Placed fish | **Difficulty d6** on success. |
| Ordinary fishing | A small skill-completion award. |
| Mining | Small dice awards, often **1d3**. |
| Farming | Produce-dependent dice, from **3d10** to **10d10**. |
| Alchemy | **2d(difficulty ÷ 3)** on success. |
| Manufacturing | **2d(gate ÷ 4)** on success. |
| Crafting | **2d100** when a supported recipe succeeds. |
| Quest completion | The quest's fixed or rolled amount, followed by the applicable award scaling. |
| Legal enemy-player kills | A dice award to the attacker. |

An idle top-up is checked every **6 minutes**: if you earned less than your level in that interval and the additional award would not raise your level, a level-sized base award can be granted.

**Add Exp** equipment effects increase eligible awards. An **Exp slate** triples the user's award. City War can change awards by side, and Crusade contribution is converted after a war. See [slates](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Slate) and [event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Events--Rewards).

Death can reduce the accumulated total, but never below **0**. Hunger and running affect recovery rather than preventing experience gains. Continue with [leveling](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Leveling) and the [experience table](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Experience-levels).
