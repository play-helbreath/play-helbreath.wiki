# Hit formula

Hit rating measures an attacker’s accuracy. It is compared with the target’s defense to determine whether an attack lands.

`÷` is integer divide (floor). The unit is integer pool points. F5 does not print this number.

## Stored pool

On equip rebuild the stored pool starts at **0**, then adds:

| Source | When |
| --- | --- |
| Weapon-skill mastery | The worn weapon’s related F8 row |
| Item hit (catalogue e2) | `NecklaceOfXelima` **+100** and the same add-effect family |

Unarmed stores **0** here (no weapon row). A skill drain on the weapon row can pull the stored pool down; it is floored at **0**.

## Live swing pool

Each physical swing then builds a live number, in order:

1. Start from the stored pool.
2. Unarmed: add **Hand-Attack** mastery (skill **5**).
3. Add **50**.
4. Four-piece hero set: **+100** (city-hall clothes).
5. Super Attack, if this swing is Super: **+100**, plus completion-item attack value, plus the family extras below.
6. Dash: **+20**.
7. Add item **AR** (rare **Hitting Probability**, Magin Diamond purity, and other AddAR gear).
8. If **DEX + Angel DEX > 50**, add **DEX + Angel DEX − 50**.
9. Bow only, then cut by weather.
10. If the pool is below **0**, set **0**.

Super Attack families add the following hit-ratio bonuses. Their damage effects are described separately in [damage formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Damage-formula).

| Weapon skill | Super hit add |
| --- | ---: |
| Archery (6) | **+30** |
| Short-Sword (7) | **0** (damage ×2) |
| Long-Sword (8) | **+30** |
| Axe (10) | **0** |
| Hammer (14) | **+20** |
| Staff-Attack (21) | **+50** |

Bow weather (status **1 / 2 / 3**) cuts the **current** pool by **÷ 20 / ÷ 10 / ÷ 4** (**5% / 10% / 25%**). Clear weather does nothing. Melee is not cut.

Ordinary magic does **not** use this pool.

## Worked cases

No hero set, no Super, no Dash, no AR, no weather, no Angel.

| Setup | Stored | Live |
| --- | ---: | ---: |
| Unarmed, Hand-Attack **20**, DEX **14** | **0** | **70** |
| Short-Sword skill **20**, DEX **14** | **20** | **70** |
| Same, DEX **60** | **20** | **80** |
| Same, Super | **20** | **170** |
| Same, Dash (not Super) | **20** | **90** |
| Bow skill **20**, rain **1** | **20** | **67** (`70 − floor(70/20) = 70 − 3`) |

`70 = 20 + 50`. `80 = 70 + (60 − 50)`. `170 = 70 + 100`. Unarmed live **70** is `0 + 20 + 50`.

## Related reading

[hit ratio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hit-ratio) · [defense formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Defense-formula) · [damage formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Damage-formula)
