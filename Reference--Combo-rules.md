# Combo rules

Consecutive successful attacks build a combo and can add damage to later hits.

There is no key sequence and no timer. A player attacker only.

## Count

Starts at **0**. On a target-hit **land** (the **1–100 ≤ target** roll succeeds):

1. Hunger **≤ 10** or SP **0**, and a **1–10** roll of **5**: the land is wasted. Count does not move. No injury.
2. Otherwise **count + 1**. If the result is **> 4**, set **1**.

A target-hit **miss** sets **0**. Equipping a right-hand or two-hand weapon sets **0**. A shield swap does not. An empty or illegal target does not touch the count.

Super Attack lands use the same counter.

## Bonus

Count **≤ 1** adds **0**. Lands **2–4** add the related-skill table to both small-target and large-target raw power, before soak:

| Related skill | 2 | 3 | 4 |
| --- | ---: | ---: | ---: |
| Fencing (**9**) | **+2** | **+4** | **+8** |
| Long-Sword (**8**) | **+1** | **+3** | **+5** |
| Short-Sword (**7**) | **+1** | **+2** | **+3** |
| Axe-Attack (**10**) | **+1** | **+2** | **+3** |
| Staff-Attack (**21**) | **+1** | **+2** | **+3** |
| Hand-Attack (**5**) | **+0** | **+1** | **+2** |
| Archery (**6**) | **+0** | **+0** | **+0** |
| Hammer (**14**) | **+0** | **+0** | **+0** |

Bows and hammers still step the count. They add **0**.

A rare **Consecutive Attack Damage+N** (**AddCD**) is added when count is **> 1**. It is not this table.

## Worked cases

| Skill | Lands so far | Count after | Extra |
| --- | ---: | ---: | ---: |
| Fencing | 1 | **1** | **0** |
| Fencing | 2 | **2** | **+2** |
| Fencing | 3 | **3** | **+4** |
| Fencing | 4 | **4** | **+8** |
| Fencing | 5 | **1** | **0** |
| Fencing | miss after 3 | **0** | next land is **0** |
| Hand-Attack | 3 | **3** | **+1** |
| Archery | 4 | **4** | **0** |
| Fencing + AddCD **3** | 2 | **2** | **+5** |

## Related reading

[combo attacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combo-attacks) · [damage formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Damage-formula)
