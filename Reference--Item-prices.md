# Item prices

A shop’s purchase price depends on the item’s listed value, your Charisma, and applicable event pricing.

For sell quotes, see [selling values](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Selling-values). This page is only what you **pay**.

`÷` is integer divide (floor). `(int)` drops the fraction after the multiply.

## Catalogue number

Each item catalog row stores one signed price. Inspect can print that number as **PRICE** or **Value**.

| Stored price | Buy |
| --- | --- |
| **≥ 0** | For sale. That number is the base |
| **< 0** | **Not for sale.** The click is ignored. Sell still uses the absolute size |

For food and arrow base prices, see [shop inventories](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shop-inventories). Purchase availability is unconfirmed; a price does not prove that a shop sells the item.

**Gold** itself is not-for-sale (**−1**).

## One purchase

**Quantity** *N* is *N* separate purchases. The card **PRICE** is one of them. It does **not** multiply by *N*.

Each loop:

1. Build the war total from the catalogue and the pile count.
2. Cut Charisma off that war total.
3. Clamp if the cut would reach half the **catalogue** total.
4. Take that Gold from the bag pile. Short Gold stops the rest (**Not enough Gold.**).

| List name | Catalogue used | Pile count |
| --- | --- | ---: |
| Ordinary row | Its own price | **1** |
| **10Arrows** | `Arrow` (**1**) | **10** |
| **100Arrows** | `Arrow` (**1**) | **100** |

**10Arrows** is not a catalogue row. Charged Gold still starts at **10** (then the usual cuts). The Helbreath pack card **PRICE** is unconfirmed.

A Dagger × **5** is five charges, five icons. Arrows merge.

## War total

Keep both numbers.

**Catalogue total** = catalogue price × pile count.

**War total** starts as that same product.

Then, **on a shop floor** (`gshop…`, `bsmith…`, `gldhall…`):

| Stored side | War total |
| --- | --- |
| Your city is the last [Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-rewards) winner (**1** or **2**) | `(int)(price × 0.9 + 0.5)` × pile count |
| Your city is the last [Heldenian](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-winner) loser | `(int)(price × 2.0)` × pile count |
| Traveler (`NONE`), or winner **0** | Catalogue total |

Heldenian **×2** **replaces** the Crusade **0.9**. You do not pay `0.9 × 2`.

Hunters use their city side. `arehunter` is still Aresden.

The cuts last until another war writes a side. They do **not** need the war to be on.

## Charisma cut

**Ratio** = **(CHR − 10) ÷ 4** percent.

| CHR | Ratio |
| ---: | ---: |
| 10–13 | 0% |
| 14–17 | 1% |
| 18–21 | 2% |
| 50 | 10% |
| 200 | 47% |

**Cut** = `(int)(war total × ratio ÷ 100)`.

**Paid** = war total − cut.

A 1% or 2% cut on a **25**-Gold Dagger is **0**. The first whole Gold leaves at Charisma **26** (4%).

Angel does not add Charisma. Sell does not use this cut.

## Floor

If paid **≤** (catalogue total **÷** **2**), paid becomes **(catalogue total ÷ 2) − 1**.

The half is the **catalogue** product, not the war total. A Heldenian **×2** can still be pulled down toward that same floor.

Legal Charisma **200** almost never hits the floor on a plain catalogue total (47% is still above half). Crusade **0.9** plus high Charisma can.

There is **no** **1,000,000** buy cap (that lid is sell).

Paid **0** does not happen on legal Charisma and these food and arrow transactions.

## Charged examples

| Buy | War | CHR | Charged |
| --- | --- | ---: | ---: |
| Dagger **25** | None | 10 | **25** |
| Dagger **25** | None | 14 | **25** |
| Dagger **25** | None | 26 | **24** |
| Dagger **25** | None | 50 | **23** |
| Dagger **25** | None | 200 | **14** |
| Dagger **25** | Crusade win | 10 | **23** |
| Dagger **25** | Crusade win | 50 | **21** |
| Dagger **25** | Heldenian loss | 10 | **50** |
| Dagger **25** | Heldenian loss | 50 | **45** |
| Dagger **25** × **5** | None | 10 | **125** |
| Meat **10** | Crusade win | 10 | **9** |
| Fish **30** | Crusade win | 200 | **14** |
| **10Arrows** | None | 10 | **10** |
| **10Arrows** | None | 50 | **9** |
| Baguette **5** | None | 50 | **5** |
| GuildAdmissionTicket **5** | None | 10 | **5** |

**You bought a Dagger with 25 Gold.** prints the charged Gold, not the catalogue number.

Kennedy’s confirm line can still say **50Gold** for a **5**-Gold paper. Pay the charged **5**.

## What the Trade list prints

The list and card apply a **client estimate**. It can disagree with the charged Gold.

| Step | Client | Charged (Helbreath world) |
| --- | --- | --- |
| Crusade | `(int)(price × 0.9)` | `(int)(price × 0.9 + 0.5)` |
| Both wars | Add **−10** and **+100** → **×1.9** | Heldenian **×2** only |
| Charisma | Percent of the **catalogue** price | Percent of the **war** total |
| Quantity | Still one unit on the card | *N* charges |

Dagger, Crusade win, Charisma **10**: the card can show **22** and the event list **23**.

Both stored sides (you won Crusade and lost Heldenian): the card can show **×1.9** and you pay **×2**.

## Who may buy

Travelers can buy. They take the Charisma cut. They do **not** take a city war cut.

A name the catalogue does not know, a not-for-sale row, or a buy off a shop floor stays silent. The Gold stays.

Bag full and Max.Load are detailed in [buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy). They are not a price.

William teleports, tower study, guild founding **2000**, and arena **1500** are other fees ([prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices)).

## Related reading

[buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy) · [prices](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Prices) · [Charisma](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charisma)
