# Command hall services

**Gail** is the Command Hall counter. The query title is **Heldenian staff officer**. Finding the door is [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services). How the click opens is [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue). The visual guide sits on the [command hall dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Command-hall-dialog). Crusade duty (fighter / constructor / commander) is **not** this building; that picker is William’s **Change the part of total war.** ([city hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall)).

The hall does not sell shop stock, store piles, or grant civil rights. The fortress map labelled **Gail** (`GodH`) has no staff officer.

## Where the counter is

You must walk into a city Command Hall. There is no farm hall. The telescope name is **Command Hall**.

| City | Map | Street doors (about) |
| --- | --- | --- |
| Aresden | `CmdHall_1` | **94–95, 160–161** and **101–103, 159** |
| Elvine | `CmdHall_2` | **213–214, 88–89** and **220–222, 87** |

Both doors of a city open the same interior. Gail stands near **57, 50**.

Left-click the body. Hold Ctrl and the click is a swing. **Trade** opens the hall menu. There is no **Talk** button.

A skill window already open refuses the query: **Item transaction not finished.**

The world does not re-check the `CmdHall` map name on hire, flag, or Tutelary packets after the menu is open.

## The hall menu

| Line | What it opens |
| --- | --- |
| **Teleport to Battle Field** | Heldenian (or City War) target list ([teleport dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Teleport-dialog)) |
| **Hire a soldier** | Summon-point scroll list |
| **Taking Flags** | Occupy-flag confirm |
| **Receive a Tutelary Angel** | Pendant confirm |

The four journeys stay on their owners. This page is when each line works and what a refuse looks like.

## Teleport to Battle Field

The waiting lines are the same as William’s target search ([teleport services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-services)): **Now it's searching for possible area to teleport.** / **Please wait for a moment.** Rows print **Map Name:… Cost: N**. The hall also reminds **Civilians cannot go some area.** Empty: **There is no area that you can teleport.** The visual guide sits on the [teleport dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Teleport-dialog).

A yellow row is a free jump (cost **0**), not a Gold [charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport). William’s civic list is [teleport lists](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists).

For who may click, see [event eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Eligibility) and [Heldenian eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-eligibility). For how the target click works, see [Heldenian Gail](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-gail). The server responds only while [Heldenian](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#heldenian) or City War is on, you are side **1** or **2**, and you are **not** a civilian (hunter). Travelers and civilians get the empty line.

| Mode | Target |
| --- | --- |
| Heldenian Battle Field | Aresden **BtField 68, 225**. Elvine **BtField 202, 70** |
| Heldenian Rampart, or City War | Last winner **HRampart 81, 42**. The other city **HRampart 156, 153** |

The ground after the jump is [Heldenian realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Heldenian). The scoring journey is [Events and Wars](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#heldenian) and [event objectives](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-objectives).

## Hire a soldier

The hire page prints **You will hire a soldier by summon points**, then the six names. For spends, see [Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points). For how you use the icon, see [Heldenian summon scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-scrolls). The walker you create is a [war unit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-war).

| Menu | Spend |
| --- | --- |
| **Sorceress** | **2000** |
| **Ancient Temple Knight** | **3000** |
| **Elf Master** | **1500** |
| **Dark Shadow Knight** | **3000** |
| **Heavy Battle Tank** | **4000** |
| **Barbarian** | **3000** |

A line stays dull during [Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#crusade) or when your summon points are below that spend. The world also refuses when Heldenian is off (silent). It does **not** check guild. **You should join a guild to hire soldiers.** is always on the page.

The same page prints **Summon points: N**, **Maximum summon points: 12000 points.**, and **Maximum hiring number: 5**. For seed, spend, cap, and loss, see [Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points). The world does not count how many scrolls you already hold. Crusade’s construct budget is a different event ([Crusade construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-points)). It shares the file field. It does not share this cap.

## Taking Flags

**You may acquire Flags with EK points.** / **Price is 10 EK per Flag.** Confirm **Take a Flag**.

The world spends **10** [EK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-credit) and gives **AresdenFlag** or **ElvineFlag**. Travelers get nothing. A full bag prints the ordinary cannot-carry line and keeps the EK. How a planted pole works is [Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag) and [Heldenian flags](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-flags).

This client lights **Take a Flag** from **3** EK. **3–9** EK is a silent refuse.

You do not need Heldenian running to take a flag. Crusade still does not plant it ([Crusade strategic flags](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-flags)).

## Receive a Tutelary Angel

**5 magesty points will be deducted upon receiving the Pendant of Tutelary Angel.** The message is **Item upgrade point: N**. Pick **Tutelary Angel (STR / DEX / INT / MAG)**. Lines stay dull until leftover is **5** or more.

The bag name, wear slot, and loss rules are [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) and [angel items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel-items). For what the name does on a Heldenian map, see [Heldenian Tutelary Angel](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-angel). You do not need a war running.

## Unavailable states

| You try | What you see |
| --- | --- |
| Heldenian and City War off, or traveler / civilian in the game | Empty target list |
| Crusade on, or too few summon points | Dull hire names |
| Heldenian off (hire click) | Silent refuse |
| Under **10** EK, or traveler | Silent flag refuse |
| Under **5** leftover | Dull Tutelary names |
| Full bag (flag / scroll / pendant) | **You cannot carry anymore items.** |
