# State-change point table

A Majestic point can remove three assigned attribute points and return them as unspent Level Up points, allowing a fully developed character to redistribute attributes.

Ordinary **+3** leftover is [level-up point table](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Level-up-points). This page only removes three placed points and refunds them.

## Currency

Helbreath calls the leftover **Majestic Points**. They are also called Gizon. A new character starts at **0**. Ceiling **150**. Floor **0**.

| Source | Quantity |
| --- | --- |
| Overflow at level **180** (`total(181)` = **122,919,139**) | **+1**, then clamp exp to **119,633,989**. Extra after **150** is wasted |

No other player path adds a point for this spend. Item +N and Gail’s pendant *spend* the same leftover; they are not this change.

| Other sink | Cost | Details |
| --- | --- | --- |
| Majestic item upgrade | Recipe’s Majestic cost | [Gizon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gizon) |
| Gail Angelic Pendant | **5** (a miss still spends **1**) | [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) |

## Who can change

You must meet all of these requirements:

| Gate | Value |
| --- | --- |
| unspent Gizon | **≥ 1** |
| Placed six-stat total | **607** (`70 + 3 × (180 − 1)`) |
| After the three cuts | Each hit row stays **10–200** ([attribute limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attribute-limits)) |
| Guild master Charisma | Still **≥ 20** after the cut |

The Helbreath window also requires shown LU **0** and no half-finished Level Up clicks before the left button opens.

You can *hold* Gizon before 607. You cannot state-change until the six rows are full.

## The three seats

Choose three points to remove from any of the following attributes:

| Id | Row |
| --- | --- |
| **1** | Strength |
| **2** | Dexterity |
| **3** | Intelligence |
| **4** | Vitality |
| **5** | Magic |
| **6** | Charisma |

Three seats from one row, or a mix, are legal. The three decrements must total **exactly 3**. There is no **+** on this box.

## Success

1. Those three attributes fall.
2. You receive **3** unspent Level Up points.
3. unspent Gizon **−1**.
4. Current HP is cut to the new maximum if it now sits above it.
5. Helbreath forgets any learned spell whose Int limit is now above Intelligence.
6. Event list: **Your stat has been changed.**

You are no longer at **607**, so you cannot state-change again until you spend the new three LU the ordinary way.

A refused change does not spend the point.

## Rejects

| Condition | Result |
| --- | --- |
| unspent Gizon **≤ 0**, or not yet confirmed | Silent |
| Placed total is not **607** | Silent |
| The three seats do not remove exactly **3** | Failed line |
| A row would fall below **10** or pass **200** | Failed line |
| Guild master Charisma would fall below **20** | Failed line |

## Related reading

[Gizon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gizon) · [majestic statistics dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Majestic-statistics-dialog) · [state-change points](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--State-change-points)
