# Shop dialog

This is the **Trade** stock list: names you can buy, not the sell list. For how a purchase settles, see [buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy). For who opens it, see [shopkeeper](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Shopkeeper) or [blacksmith](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Blacksmith).

## What you are looking at

Talk to **ShopKeeper-W** or **Tom**. Click **Trade**. A tall box opens at **70, 50** (**258×339**). You can drag it.

**ITEM** and **PRICE** sit at the top. Up to **thirteen** names show. A rail on the right scrolls the rest. Wheel also scrolls.

Hover turns a row white. Navy is the rest.

**PRICE** is the Gold the card thinks you will pay (Charisma and war cuts already applied). For the charged total, see [item prices](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-prices). For how that **N** is taught, see [prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices).

A negative catalogue row is not on this list.

## The card

Click a name. The list becomes a card:

| Field | What it shows |
| --- | --- |
| Icon + name | The stock row |
| **PRICE** | `: N Gold` (the paid number) |
| **Weight** | `: N Stone` (kilos) |
| **Damage** / **Speed** | Weapons |
| **Defence** | Shields and worn soak |
| **Available for above …** | Attribute gate |
| **Level: above N** | Level gate |
| Red warning | Stat, level, or gender will not wear it |

Those gates do **not** block the buy. They only warn. For wear rules, see [equipment restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-restrictions).

## Quantity

**Quantity:** starts at **1**. It will not pass the free [50 slots](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-capacity).

| Control | Change |
| --- | --- |
| Upper / lower small arrows | **+10** / **−10** |
| Inner arrows | **+1** / **−1** |
| Wheel | Same as **+1** / **−1** |

A Dagger × 5 is five icons. Gold and arrows merge ([item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks)).

## Controls

| Action | Result |
| --- | --- |
| Click a list name | Open that card |
| **Purchase** (left) | Sends the buy. Returns to the list |
| Cancel (right) | Returns to the list. Nothing is spent |
| Close the window | Leave Trade |

If the bag is already full, a list click prints **You cannot buy anything because your bag is full.** and stays on the list.

After **Purchase**:

| Line | Meaning |
| --- | --- |
| **You bought a Name with N Gold.** | Paid. Icon in F6 |
| **Not enough Gold.** | The pile was short |
| **You cannot buy anything because your bag is full.** | No slot, or Max.Load |
