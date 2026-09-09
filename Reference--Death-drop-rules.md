# Death-drop rules

Death can leave carried or equipped items on the ground. Citizenship, Criminal status, and item protections determine the risk.

Warehouse slots are never in the pool.

## Who never drops

| Who / where | Bag |
| --- | --- |
| Traveler | Stays |
| Innocent, killed by same city or a traveler | Stays |
| Self, field, hunger, thunder (no player / NPC killer) | Stays |
| **No-penalty / no-reward** map (`type 1`, including fight zones) | Stays. Sort never runs |
| Crusade | Stays. PK-Count can still fall |
| Heldenian or city-war map while that event is on | Stays |

## Who drops, and how many tries

A **citizen** on an ordinary map. Each try rebuilds the pool, then picks **one** slot at random.

The game does **not** define the consume/eat-only flag. Every drop death uses the **whole bag**, including worn pieces.

Under level **80**, one try is removed (never below **1**).

| Your standing | Killer | Tries (≥ 80) | Tries (< 80) |
| --- | --- | ---: | ---: |
| Innocent | Other-city player | **2** | **1** |
| Innocent | Creature | **1** | **1** |
| PK-Count **1–3** | Player or creature | **3** | **2** |
| PK-Count **4–11** | Player or creature | **6** | **5** |
| PK-Count **12+** | Player or creature | **12** | **11** |

A summoned creature still runs the creature row.

Some other the clients keep only Gold / potions / food on an innocent death. Play **any slot** here.

## When a try stays

That try does **not** drop if:

| Reason | What stays |
| --- | --- |
| Bound to you (city cloak and other ID-stamped gear) | That slot |
| A special-ability piece, and the killer did not land an attack special (types **1–5**) | That slot |
| **Lucky** is on and a **1–10** roll of **5** | That slot |

A skipped try is spent. The world does not pick a replacement on that try. An empty pool ends the rest.

A worn piece that does drop is unequipped, then placed. A consume or arrow stack that does drop leaves the whole count.

## Zemstone of Sacrifice

If you hold **ZemstoneofSacrifice**, the random table does not run. The stone itself is chosen:

- Charge **−1** if any remain
- Then it is dropped
- A last charge (lifespan hits **0**) is consumed and does **not** land as a pile

Other bag slots stay.

If the stored stone index points at the wrong item type, the game clears the index and drops **nothing**.

## Where it lands

The pile appears on the death tile. Anyone who can pick it up may. Unused piles age out after two minutes ([ground-item expiry](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ground-item-expiry)).

Helbreath can stack more than one sprite on a tile.

## Worked cases

| You | Killer | Level | Result |
| --- | --- | ---: | --- |
| Aresden innocent | Elvine | 40 | **1** random bag or worn slot |
| Aresden innocent | Elvine | 80 | **2** random slots |
| Aresden innocent | Orc | 40 | **1** random slot |
| Aresden innocent | Aresden | 40 | Nothing |
| Traveler | Anyone | — | Nothing |
| PK 2 | Anyone | 90 | **3** random slots |
| PK 2 | Anyone | 40 | **2** random slots |
| Anyone | — | — | Fight zone: nothing |
| Citizen with Zemstone (2 charges) | Elvine | 80 | Stone only, now 1 charge |
| Citizen with Zemstone (1 charge) | Elvine | 80 | Stone consumed. No pile |

## Related reading

[Death rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Death-rules) · [item drops on death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops)
