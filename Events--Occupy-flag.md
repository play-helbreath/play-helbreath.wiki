# Occupy Flag

City flags mark territory during Heldenian. Citizens buy their city's flag from Gail for **10 EK**, carry it to the battlefield, and use it on a legal tile. Flags can grant construction-related rewards and, in a fortress assault, complete the attacking side's objective. See [Heldenian flags](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-flags) for the event rules.

## What you are doing

There is no separate Occupy Flag event timetable or start announcement. A citizen spends **10** [EK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-credit) for **AresdenFlag** or **ElvineFlag**, then target-uses the bag icon.

Flags may be planted only while [Heldenian](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian) is **on**. Crusade and City War do not arm it. Middleland weight tiles do not become legal plants.

## Player order

| Phase | What happens | What you do |
| --- | --- | --- |
| Buy | Gail **Taking Flags**. Heldenian need not be on | Walk a Command Hall. Confirm **Take a Flag** |
| Carry | The bag icon stays until a legal plant | Warehouse and give work |
| Plant | Heldenian on. Legal tile spends the flag | Double-click, target a tile |
| Paint | Nearby tiles take city occupy | Stand on friendly paint for target damage |
| Score | Middleland has no active flag-scoring contest | Use the Heldenian objectives instead |
| Reset | Heldenian end wipes poles. Bag flags stay | Buy again if you want another plant |

## Buy

Walk a Command Hall. **Gail**. **Trade**. **Taking Flags**.

**You may acquire Flags with EK points.** / **Price is 10 EK per Flag.** Confirm **Take a Flag**.

A citizen with at least **10** EK receives their city's flag and spends **10** EK. The menu enables this option at **3** EK, but a purchase with **3–9** EK fails without a message. Travelers get nothing. A full bag prints the ordinary cannot-carry line and keeps the EK.

You do **not** need Heldenian running to buy.

**AresdenFlag(Master)** / **ElvineFlag(Master)** sit in the catalogue. Gail does not sell them.

## Plant

Double-click, then target a tile. A legal plant spends the flag. A refuse prints **You can't place flags here!** and the icon stays.

Heldenian must be **on**. Prep still plants. Crusade, City War, and ordinary maps refuse.

| event | Legal map | Who may plant |
| --- | --- | --- |
| Type **1** | `BtField` only | A city side with a flag |
| Type **2** | `GodH` only | An attacking **guild master** (rank **0**). Defenders and guildsmen are refused |

The target **X** must be **59** or **72**. Any other column refuses. Y still has to be a free walkable tile that is not already holding a pole.

`HRampart` never takes a player plant. `middleland` never takes one either, even while Heldenian is on.

A traveler targeted use refuses. A map that already holds too many poles refuses (cap **20001**).

The pole is a [dynamic object](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects) (`aresden-flag` / `elvine-flag`). You do **not** target it. You cannot take an enemy pole down by targeted use. A later Heldenian dump wipes poles ([Heldenian cleanup](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-cleanup)).

## What a plant does

A Gail flag stamps **10** EK into the icon. A legal plant:

- paints nearby tiles (about a **10**-tile box; the pole tile itself is skipped)
- pays **1000 × EK** summon points (cap **12000**)
- pays **100 × EK** war pile
- adds **1** to that city’s stored flag count

Aresden paints negative occupy status. Elvine paints positive. Overlapping plants can stack more paint on the same tile. Standing on a friendly paint can add **+1/3** target damage ([Heldenian flags](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-flags)).

Those stored counts are **not** the type-**1** clock. The overlay’s **Aresden Flags:** lines are **deaths**. Type **1** clock after equal towers uses deaths ([Heldenian winner](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-winner)).

Type **2**: an attacking master on `GodH` also pays an extra **1000 × EK** war pile and ends the event.

## What does not interrupt

| You try | What happens |
| --- | --- |
| Target the pole | Nothing. Poles cannot be targeted |
| Plant on the same tile | **You can't place flags here!** The bag stays |
| Plant on Middleland | Refuse. The three weight tiles are not a plant list |
| Plant during Crusade | Refuse. Crusade does not arm the path |
| Plant during City War | Refuse unless Heldenian is also on (it will not be) |
| Heldenian end | Poles vanish. Leftover bag flags stay |

<a id="middleland-leftover-score"></a>

## Middleland flag locations

Middleland has three strategic locations associated with flags:

| # | Tile | Weight |
| --- | --- | ---: |
| **1** | **(176, 224)** | **2** |
| **2** | **(456, 213)** | **1** |
| **3** | **(275, 286)** | **1** |

These locations do not support an active flag contest. Players cannot plant flags on Middleland, and the listed weights do not produce a score or a reward.

There is **no** Occupy Flag prize icon ([event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-rewards)).

## Master flags

**AresdenFlag(Master)** and **ElvineFlag(Master)** are separate named items. Gail does not sell them, and acquisition during ordinary play is unconfirmed.
