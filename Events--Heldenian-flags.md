# Heldenian flags and objectives

This is **what wins a event** and how a planted pole works. For the event, see [Heldenian](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian). For the buy, see [command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall). For the bag icon, see [event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items). For who won, see [Heldenian winner](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-winner). For counts, see [event scoring](https://github.com/play-helbreath/play-helbreath/wiki/Events--Scoring).

## The two jobs

| Type | Win | Flag job |
| --- | --- | --- |
| **1** | Wipe the other city’s `CT` / `AGC`, or the clock (more towers, then fewer deaths) | A plant on `BtField` paints a zone. It does **not** end the war |
| **2** | An attacking **guild master** plants on `GodH` | That plant **is** the win. The clock keeps the last winner |

The overlay’s **Aresden Flags:** lines are **deaths**, not planted poles ([Heldenian Battle Field](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-btfield)).

Occupy Flag as its own mode uses the same bag. In the game that plant still needs Heldenian ([Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag)).

## Buy a flag

Walk a Command Hall. **Gail**. **Trade**. **Taking Flags**.

**You may acquire Flags with EK points.** / **Price is 10 EK per Flag.** Confirm **Take a Flag**.

A citizen with **10** [EK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-credit) gets **AresdenFlag** or **ElvineFlag** (your city) and spends **10**. This client lights the line from **3** EK. **3–9** is a silent refuse. Travelers get nothing.

You do **not** need Heldenian running to buy. Crusade does not plant the icon ([Crusade strategic flags](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-flags)).

**AresdenFlag(Master)** / **ElvineFlag(Master)** sit in the catalogue. Gail does not sell them.

## Plant

Double-click, then target a tile. A legal plant spends the flag. A refuse prints **You can't place flags here!** and the icon stays.

Heldenian must be **on**. Prep still plants. The fight flag is not this gate.

| event | Legal map | Who may plant |
| --- | --- | --- |
| Type **1** | `BtField` only | A city side with a flag |
| Type **2** | `GodH` only | An attacking **guild master** (rank **0**). Defenders and guildsmen are refused |

The target **X** must be **59** or **72**. Any other column refuses. The file names a winning zone at **(59, 72)**. Y still has to be a free walkable tile.

`HRampart` never takes a player plant.

The pole is a [dynamic object](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects) (`aresden-flag` / `elvine-flag`). You do not target it. Mode end wipes poles at the dump. Leftover bag flags stay ([Heldenian cleanup](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-cleanup)).

## What a plant does

A Gail flag stamps **10** EK into the icon. A legal plant:

- paints nearby tiles (about a **10**-tile box)
- pays **1000 × EK** summon points (cap **12000**)
- pays **100 × EK** war pile
- adds **1** to that city’s stored flag count

Aresden paints negative occupy status. Elvine paints positive. Standing on a friendly paint can add **+1/3** target damage.

Type **2**: an attacking master on `GodH` also pays an extra **1000 × EK** war pile and ends the event ([Heldenian winner](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-winner)).

Type **1** stored flag counts are **not** the live clock tie-break. The clock uses deaths.

## Type **2** start pole

Type **2** is meant to drop a defender master pole on the winning-zone tile. On the game that tile is not stored, so the auto plant can fail the **59** / **72** column test. Attackers still win by planting.

## Type **1** towers

The field job is the other city’s type-**87** / **89** structures ([Heldenian Battle Field](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-btfield)). For pads, see [event structures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-structures). The game may start **46** / **46** with no live towers.

Gates on the Rampart are the type-**2** approach, not a flag ([Heldenian Rampart](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-rampart)).
