# Enter Heldenian through Gail

**Gail** offers free entry to an active Heldenian battlefield from your city's Command Hall. For who may enter, see [Heldenian eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-eligibility). For the event, see [Heldenian](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian). For the hall counter, see [command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall). For the ground, see [Heldenian realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Heldenian). For teleport procedure, see [event entry](https://github.com/play-helbreath/play-helbreath/wiki/Events--Entry) and [teleport services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-services). The visual guide sits on the [teleport dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Teleport-dialog).

## Find Gail

Walk a city **Command Hall**. There is no farm hall. The telescope name is **Command Hall**.

| City | Map | Street doors (about) |
| --- | --- | --- |
| Aresden | `CmdHall_1` | **94–95, 160–161** and **101–103, 159** |
| Elvine | `CmdHall_2` | **213–214, 88–89** and **220–222, 87** |

Both doors of a city open the same interior. Gail stands at **(57, 50)** in both halls.

Left-click the body. Hold Ctrl and the click is a swing. **Trade** opens the hall. There is no **Talk** button. The query title is **Heldenian staff officer**.

The fortress map labelled **Gail** (`GodH`) has no staff officer. Its printed name is **God's Heldenian**.

A skill window already open refuses the query: **Item transaction not finished.**

## Choose the teleport

1. Walk the Command Hall.
2. Left-click **Gail**. **Trade**.
3. Click **Teleport to Battle Field**. The line stays on the menu even when the list will be empty.
4. Wait for **Now it's searching for possible area to teleport.** / **Please wait for a moment.**
5. Click the yellow **Map Name:… Cost: 0** row. That click **is** the confirm. There is no second Yes.

The hall also reminds **Civilians cannot go some area.** Empty: **There is no area that you can teleport.**

You get **one** row. Cost is always **0**. It is not a Gold [charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport).

The printed map name is **Battle Field** (type **1**) or **Heldenian Rampart** (type **2**). The button still says **Teleport to Battle Field** when you land on the Rampart.

Locked-map time can refuse a William list. It does **not** block this Gail teleport.

## Where you land

| Event | Your side | Arrival |
| --- | --- | --- |
| Battle Field (type **1**) | Aresden | `BtField` **(68, 225)** |
| Battle Field (type **1**) | Elvine | `BtField` **(202, 70)** |
| Rampart (type **2**) | City that won the previous event | `HRampart` **(81, 42)** |
| Rampart (type **2**) | The other city | `HRampart` **(156, 153)** |

The Rampart assignment follows the previous winner. It is not permanently tied to Aresden or Elvine.

Type **1** drops you next to your city’s tower line. Type **2** drops the last winner next to the fortress door. The other city lands farther south.

Gail never lists `GodH`. That door is on the Rampart ([Rampart](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-rampart)).

City War uses the same Gail line and the Rampart pair ([City War](https://github.com/play-helbreath/play-helbreath/wiki/Events--City-war)). It is not this event.

## William’s other door

William’s civic list also has **Battle Field** (**0** Gold) from `cityhall_1` / `cityhall_2`. Same hunter / traveler / criminal refuse as his other rows ([teleport lists](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists)).

That teleport uses the Battle Field arrival tiles. It does not lead to the Rampart. It can fire while Heldenian is **off**. Gail’s line answers only while Heldenian (or City War) is on.

## Entry window

Preparation still allows an eligible combatant to enter. The closed-battle entry restriction is for people **already** on those maps ([event map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Events--Restrictions)).

Hire, flags, and Tutelary are other hall lines. They are separate from battlefield entry ([command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall)).
