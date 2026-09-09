# Prices and valuation

Every Gold number you see is a **quote**. The pile itself is [Gold](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gold). How you click Buy, Sell, or Repair stays on those pages. This page is how **N** is made.

## The catalogue number

Each row stores one price. Inspect and the shop card print it as **PRICE** or **Value**. A **negative** catalogue price means **not for sale**. [Sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) still uses the absolute size of that number.

## Buy

Start from the catalogue price × quantity (arrow bundles use the bundle row). Then:

1. If your city won the last [Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#crusade), multiply by **0.9** ([Crusade rewards](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-rewards)).
2. If you are in a shop and your city **lost** the last [Heldenian](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-winner), multiply by **2**. That **×2** replaces the Crusade **0.9**.
3. Cut [Charisma](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charisma) **(CHR − 10) ÷ 4** percent. If the result would reach half the **catalogue** total, charged Gold becomes half minus **1**.

For exact order, rounding, and worked totals, see [item prices](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-prices). The Trade list can disagree with the Gold that leaves.

The Trade list and card print an estimate ([shop dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Shop-dialog)). The event list prints the Gold that left (**You bought a Dagger with 25 Gold.**).

## Sell

| Family | Quote |
| --- | --- |
| Groups **11–50** (cloth, food, tools, tickets) | Half the catalogue price × count |
| Groups **1–10** (weapons and armor, including **Arrow**) | Half the catalogue price × **current endurance / maximum** × count, then a rare add |

Travelers take **half of that already-halved** figure. The paid pile is never below **1** and never above **1,000,000**. Endurance **0** on a weapon or armor cannot be sold.

A [rare](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rare-items) prefix on a weapon or armor multiplies that endurance quote, then adds a further percent from the prefix’s stored grade. Light and Strong are the small extras; Sharp, Poison, Righteous, and Ancient sit higher. A second rare word (Hit, Gold+N%, …) can add again. For exact multipliers, see [selling values](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Selling-values).

Charisma does **not** change a sell quote.

## Repair

| Condition | Gold |
| --- | --- |
| Full endurance | **0** |
| Some chips | Half the catalogue price minus **(current / maximum) × half the catalogue price** |
| Endurance **0** | Half the catalogue price |

For exact credit and keeper doors, see [repair costs](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Repair-costs). For wrong keeper and “don’t have to repair”, see [repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair).

## Other quotes

| Surface | How N is made |
| --- | --- |
| William **Map Name:… Cost: N** | The target row’s listed Gold ([teleport lists](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists)). **5000** for dungeon 2 in this catalogue |
| Tower study | Fixed **100** for Circle One in the game ([learning magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Learning-magic)) |
| Guild founding | **2000** plus Charisma **20** and level **100** ([create a guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#create-guild)) |
| Arena booking | **1500** ([fight-zone reservations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-reservations)) |

Those fees are sinks. [Economic sinks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Economic-sinks) lists who takes the Gold. This page is only the number.
