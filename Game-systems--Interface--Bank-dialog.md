# Bank dialog

This is Howard’s **warehouse list**. For putting a pile in, see [deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit). For taking a row out, see [retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve). For the vault rules, see [bank](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#bank).

## How it opens

Talk to **Howard**. Click **Withdraw**. Or drag a bag icon onto him and confirm **Deposit** (that can also open the list).

You must be **inside** a Warehouse. Farther than **8** tiles: **Too far to give the item.**

A skill window already open refuses the query: **Item transaction not finished.**

## The list

A **258×339** box opens at **60, 50**. You can drag it.

Up to **thirteen** names show. A rail on the right scrolls the rest (up to **120** rows). Wheel also scrolls.

There is no **ITEM** / **PRICE** header. This is not the Trade list.

While no row is hovered:

**Either drag an item to restore from bag or click an item to take out on the list.**

| Action | Result |
| --- | --- |
| Drop a bag icon on the list | Deposits that pile |
| Drop a stack | [Quantity](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory-dialog) first |
| Click a listed name | Retrieves the whole row |
| Hover a name | Icon plus extra name lines |

A special piece can print **green**. Hover is white.

There is **no** Confirm / Cancel footer. Close the window when you are done.

## Taking a row out

Click one name. The whole row comes out. There is no quantity box on the way back.

The list then says:

**Taking back items.** **Please wait until process is finished.**

Wait. Then **You took out Name.**

If you already hold **50** piles, the click is not sent: **You cannot withdraw the item because your bag is full.**

## Putting a pile in

Success prints one of:

- **Item Name: put in safekeeping.**
- **Item N Name: put in safekeeping.**
- **You gave N Name to Warehouse Keeper.**

Two Gold deposits stay two rows. They do not merge in the vault.

| Line | Why |
| --- | --- |
| **There is no empty space left in warehouse.** | **120** already listed |
| **You cannot deposit items any more.** | The world refused the same full list |
