# Attribute limits

Each attribute has a minimum, a maximum, and a share of the points earned through character creation and leveling.

All six names share these numbers: Strength, Vitality, Dexterity, Intelligence, Magic, Charisma.

## Boundaries

| Boundary | Value |
| --- | --- |
| Floor (every row) | **10** |
| Create ceiling (every row) | **14** |
| Lifetime ceiling (placed) | **200** |
| Create total | **70** (place **10**) |
| Lifetime total at level N | **70 + 3 × (N − 1)** (**607** at **180**) |
| Points per ordinary level increase | **+3** leftover |
| Enter refuse | Any placed row outside **10–200**, or unspent-point pool outside **0–200** |

The six rows are the same lid. There is no STR-only ceiling.

## Create

Each row starts at **10**. Plus stops at **14** or when the pool is empty. Minus stops at **10**. Create stays dull until the six total **70**.

Warrior / Mage / Priest only fill that same pool ([beginner archetypes](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#archetypes)).

| Button | STR | VIT | DEX | INT | MAG | CHR |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Warrior | 14 | 12 | 14 | 10 | 10 | 10 |
| Mage | 10 | 12 | 10 | 14 | 14 | 10 |
| Priest | 14 | 10 | 10 | 10 | 12 | 14 |

Create **10–14** never reaches the after-**50** combat bonuses. Circle 1 still wants Intelligence **18**.

## After create

**+** on F5 Level Up hides at placed **200**. A spend that would pass **200** is silent. Create **14** does **not** apply after you are in the world.

A level increase that finds a row already over **200** clamps that row back to **200**.

You cannot spend a pool that would push the six-stat total past the lifetime total for this level. The world can shrink an illegal leftover toward that cap.

Unspent leftover is saved. Logging out does not throw it away.

## Angel and gear

[Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) STR / DEX / INT / MAG sits **on top** of the placed row. It is not a seventh spent point. Combined Angel can reach **20**. Vitality and Charisma never take Angel.

Uses add placed + Angel. The painted F5 number can therefore read above **200** while the stored row stays **≤ 200**.

Clothes and armor can add a **wear floor** (catalogue effects **10–15**). Fail it and the piece comes off ([equipment restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-restrictions)). That floor is not a new attribute lid. Weight ÷ **100** is the STR wear gate, not a STR cap.

No status magic in the game adds a placed row.

## State-change

One Gizon removes exactly three placed points and refunds **3** leftover. After the cut, every hit row must stay **10–200**. A guild master’s Charisma must still be **≥ 20**. The six must already total **607**.

For that table, see [state-change point table](https://github.com/play-helbreath/play-helbreath/wiki/Reference--State-change-points).

## Other gates that are not limits

| Rule | Details |
| --- | --- |
| Guild founding Charisma **≥ 20** (and level **100**) | [Create a guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#create-guild) |
| War summon points shown **12000** at Charisma **40** | [Attribute effects](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attribute-effects) |
| Study / ReqInt | [Learning magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Learning-magic) |
| Character level **1–180** | [Level limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Level-limits) |

## Related reading

[attribute effects](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attribute-effects) · [attribute allocation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attribute-allocation) · [starting attributes](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#starting-attributes) · [level-up point table](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Level-up-points)
