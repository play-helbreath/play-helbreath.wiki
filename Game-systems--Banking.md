# Storing and retrieving items

<a id="bank"></a>

## Bank services

There is no separate Bank NPC. The bank is **Howard** in a Warehouse. The query title is **Warehouse Keeper**. For the catalogue, see [banks](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Banks). Finding the door is [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services). How the click opens is [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue). Putting a pile in is [deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit). Taking a row out is [retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve). The first-hour walk is [first bank](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-bank). The visual guide sits on the [bank dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Bank-dialog).

The extra city warehouses (`arewrhus`, `elvwrhus`) use this same list. The doors are [warehouse services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#warehouse).

<a id="bank-where-the-counter-is"></a>

### Where the counter is

You must be **inside** a Warehouse map. A street Howard does not store. Stay within **8** tiles to deposit. Farther: **Too far to give the item.**

| City | Farm | City |
| --- | --- | --- |
| Aresden | `wrhus_1f` | `wrhus_1` |
| Elvine | `wrhus_2f` | `wrhus_2` |

The catalogue name is **Howard**. The list is one vault per character. Every Howard map reads the same 120 rows.

<a id="bank-how-you-use-the-counter"></a>

### How you use the counter

Left-click the body. Hold Ctrl and the click does nothing.

| Button | What opens |
| --- | --- |
| **Withdraw** | Warehouse list (local). No Talk line. Visual: [bank dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Bank-dialog) |
| **Talk** | Flavor only. **Talking to Warehouse Keeper...** |

Or drag a bag icon onto him:

| Drop | Button |
| --- | --- |
| Onto **Howard** | **Deposit** |

The list help line is **Either drag an item to restore from bag or click an item to take out on the list.**

A skill window already open refuses the query: **Item transaction not finished.**

<a id="bank-what-the-vault-is"></a>

### What the vault is

| Rule | Value |
| --- | --- |
| Places | **120** rows. For limits, see [bank limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Bank-limits) |
| Merge | No. Two Gold deposits stay two rows |
| Weight | Stored piles are not [Max.Load](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight) |
| Families | Any ([categories](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-categories)) |
| Persistence | Stays with the character when you log out |

Equipping, selling, and using only see **F6**. Logged-out goods sit with Howard until you click them out.

<a id="bank-deposit-and-retrieve"></a>

### Deposit and retrieve

| Action | What happens | Details |
| --- | --- | --- |
| Drag onto Howard or onto the list | **Item Name: put in safekeeping.** (or the give-to-keeper line) | [Deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit) |
| Click a listed name | **You took out Name.** The whole row comes out | [Retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve) |

A worn piece is unequipped first (**Item Name: equipment has been released.**), then stored.

| Line | When |
| --- | --- |
| **There is no empty space left in warehouse.** | 120 already listed |
| **You cannot deposit items any more.** | The world refused the same full list |
| **Too far to give the item.** | More than 8 tiles |
| **You cannot withdraw the item because your bag is full.** | Bag already holds 50 piles |
| **You can't carry anymore items.** / ** Your bag is full.** | The row would pass Max.Load |

<a id="deposit"></a>

## Deposit an item

A **deposit** moves a bag pile into Howard’s warehouse. The counter is [banks](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Banks). Taking it back is [retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve). The first-hour walk is [first bank](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-bank). This page is putting something in. The visual guide sits on the [bank dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Bank-dialog).

You must be **inside** a Warehouse map and within **8** tiles of **Howard**. Farther: **Too far to give the item.** A street Howard does not store.

<a id="deposit-how-you-deposit"></a>

### How you deposit

1. Open **F6**.
2. Drag the icon onto **Howard** and confirm **Deposit**, or talk and drag onto the warehouse list.
3. Consume or arrow with count **> 1** asks how many. The rest stay in the bag.

A worn piece comes off first (**Item Name: equipment has been released.**), then goes in.

<a id="deposit-success"></a>

### Success

One of:

- **Item Name: put in safekeeping.**
- **Item N Name: put in safekeeping.**
- **You gave N Name to Warehouse Keeper.**

The icon leaves F6. It is no longer [Max.Load](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight). Howard will take any family ([categories](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-categories)).

Each deposit uses **one** warehouse row. Two Gold drops become two listed piles. They do not merge in the vault.

The list stays with the character when you log out.

<a id="deposit-limits"></a>

### Limits

For limits, see [bank limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Bank-limits). The vault has **120** places.

| Line | Meaning |
| --- | --- |
| **There is no empty space left in warehouse.** | Client: 120 already listed |
| **You cannot deposit items any more.** | The world refused the same full list |

Amount **0** or a deposit sent off a warehouse map is ignored.

<a id="retrieve"></a>

## Retrieve an item

A **retrieve** moves one warehouse row back into the bag. The counter is [banks](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Banks). Putting something in is [deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit). The first-hour walk is [first bank](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-bank). This page is taking a listed pile out. The visual guide sits on the [bank dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Bank-dialog).

You must be **inside** a Warehouse map. A retrieve sent from the street is ignored. Open Howard’s list by talking to him, then click a row.

<a id="retrieve-how-you-retrieve"></a>

### How you retrieve

1. Talk to **Howard** so the warehouse window is open.
2. Click one listed name. The whole row comes out. There is no quantity box on the way back.
3. The window says **Taking back items.** / **Please wait until process is finished.**

The help line is **Either drag an item to restore from bag or click an item to take out on the list.**

<a id="retrieve-success"></a>

### Success

**You took out Name.**

The row leaves the warehouse list. Rows below it move up. The pile is [Max.Load](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight) again.

| What was stored | What the bag does |
| --- | --- |
| Consume or arrow you already hold | The existing icon’s count grows. No new slot. See [item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks) |
| Any other pile, or a consume/arrow you do not hold | A new F6 icon |

A new icon sits at **40, 30**. If you already have that catalogue name (two Daggers, two eat potions), the new icon sits **one** pixel down and right of that existing one. See [inventory ordering](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-ordering).

Two Gold deposits stay two warehouse rows. Taking one of them out merges into bag Gold if you already hold Gold.

<a id="retrieve-limits"></a>

### Limits

The bag still has two limits: **50** piles and [Max.Load](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight). The warehouse pile is not deleted on a refuse.

| Line | Meaning |
| --- | --- |
| **You cannot withdraw the item because your bag is full.** | Client: you already hold 50 piles. The click is not sent. |
| **You can't carry anymore items.** then ** Your bag is full.** | The row would pass Max.Load, including a consume merge that is too heavy |
| Window stops waiting, no new line | No free bag slot, or that list row was already empty |

A retrieve sent off a warehouse map is ignored. The list does not change.

<a id="warehouse"></a>

## Warehouse services

A warehouse is another **door** to Howard’s vault, not a second bank. For the catalogue, see [warehouses](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Warehouses). The counter, the 120 rows, and the deposit and retrieve rules are [banks](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Banks) and [bank services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#bank). This page is the maps and the distinction.

<a id="warehouse-bank-and-warehouse-are-one-list"></a>

### Bank and warehouse are one list

Helbreath has no Bank NPC and no second vault. Players say “bank” and “warehouse” for the same **Howard** list.

| What people say | What it is |
| --- | --- |
| Bank | Howard’s 120-row list |
| Warehouse | The interior map you stand in |
| Guild warehouse | Does not exist |

Deposit in the farm Warehouse and retrieve in the city Warehouse: same rows. Two Gold deposits stay two rows on every door.

There is no city lock. If you can enter the interior, Howard will store or return. Affiliation does not pick a different list.

<a id="warehouse-the-doors"></a>

### The doors

The telescope name is **Aresden Warehouse** or **Elvine Warehouse** on every door of that city.

| Official name | Map | Where the door is |
| --- | --- | --- |
| Aresden Warehouse | `wrhus_1f` | Aresden Farm |
| Aresden Warehouse | `wrhus_1` | Aresden about **101–107, 183–185** |
| Aresden Warehouse | `arewrhus` | Aresden about **217–223, 132–134** |
| Elvine Warehouse | `wrhus_2f` | Elvine Farm |
| Elvine Warehouse | `wrhus_2` | Elvine about **197–203, 127–129** |
| Elvine Warehouse | `elvwrhus` | Elvine about **87–93, 174–176** |

`arewrhus` and `elvwrhus` are extra city interiors, not a larger vault. Howard stands inside each one.

You must be on one of those maps. A street click does not store. Deposit still needs **8** tiles.

<a id="warehouse-ownership"></a>

### Ownership

The list is the **character’s**. It is not the building’s, the city’s, or the guild’s. Log out and the rows stay. Another character on the same account has their own 120.
