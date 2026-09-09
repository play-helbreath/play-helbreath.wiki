# Gold

**Gold** is a bag pile, not a hidden wallet. The icon is a **consume** stack named **Gold**. Shops, repairs, and tower study spend that count. How a quote is made is [item properties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-properties) and [prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices). This page is the pile: how it appears, how it moves, and what limits it.

A new character starts with **none**. The first coins are usually a [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell).

## How you tell

One icon. The digit is the count (Helbreath can print commas). There is no second Gold number on F5. Double-click does **nothing**. You cannot [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) Gold (**You cannot sell gold.**).

Listed weight is tiny. Carry still multiplies by the count, then **÷ 20** ([carry weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight)). A result of **0** is treated as **1** raw on the server.

Two Gold piles [merge](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks). There is no player-facing maximum on the count.

## How you get it

| Source | What happens |
| --- | --- |
| Sell to a keeper | **You got N Gold.** The payout merges |
| [Wild kill](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Monster-drops) | A Gold pile on the death tile. Anyone may pick it up. Who is eligible is [creature drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-drops) |
| City hall **Take the Prize Gold.** ([hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall)) | Stored reward Gold becomes a bag pile |
| William hunt turn-in | A **Gold** pile from item **90** ([quest rewards](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-rewards)) |
| [Give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give) / [exchange](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Exchange) / [retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve) | Another pile moves or merges |
| **5000GoldPocket** … **1000000GoldPocket** | Named items with creature-specific sources; see the [item entries](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Items--Index). Using a pocket does **not** convert it into inventory Gold |

**Take the Prize Gold.** lights when stored reward is above **0**. Confirm **The prize gold for your activities is N Gold. Do you wish to receive this now?**

Enemy-kills and some unused-item prices add to that stored number (cap **99,999,999**). The claim uses only **half** of your leftover carry so you can still [buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy). Extra stays stored.

## How you spend and move it

| Action | Details |
| --- | --- |
| Shop stock | [Buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy) |
| Tom repair | [Repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair) |
| Tower study | [Learning magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Learning-magic) |
| Arena booking | [Fight-zone reservations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-reservations) |
| Other fees | [Economic sinks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Economic-sinks) |

A short pile prints **Not enough Gold.** The icon leaves when the count hits **0**.

Drop or give a stack with more than one asks **Dropping Gold.** / **Decide the quantity.** (give: **Gold: give to Name.**). Howard can [deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit) Gold. Warehouse weight does not count on F5.

## Loss

A citizen death that can throw Gold / potions / food can throw this pile ([death drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops)). The whole count leaves. A ground pile ages out in [two minutes](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ground-item-expiry) ([ground-item aging](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Ground-item-aging)).

[Release](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Release) of the icon destroys that count.
