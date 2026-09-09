# Guild services

**Kennedy** is the Guild Hall counter. The query title is **Guildhall Officer**. For the catalogue, see [guild services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Guild-services). Finding the door is [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services). How the click opens is [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue). The Charisma gate is [charisma](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charisma). Arena booking is [fight-zone reservations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-reservations). The visual guide sits on the [guild dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Guild-dialog).

**Talk** is flavor. The hall does not sell shop stock, store piles, or grant civil rights.

## Where the counter is

You must walk into a city Guild Hall. There is no farm hall. The telescope name is **GuildHall**. The official labels are **Aresden Guildhall** and **Elvine Guildhall**.

| City | Map | Street doors (about) |
| --- | --- | --- |
| Aresden | `gldhall_1` | **112–114, 96–97** |
| Elvine | `gldhall_2` | **76–78, 140–141** |

Both doors of a city open the same interior (about **54, 41**). Kennedy stands near **42, 44**.

Left-click the body. Hold Ctrl and the click is a swing. **Trade** opens the hall menu. **Talk** prints **Talking to Guildhall Officer...** and returns flavor.

A skill window already open refuses the query: **Item transaction not finished.**

The world treats a `gldhall…` map as a shop floor for the paper buy. Create and disband check the map’s town label (`aresden` / `elvine`), not the file name.

## The hall menu

Grey lines cannot be used. The live ones are dark until you point at them. The footer is **\* Select an Item you want.**

| Line | Lights when | What it opens |
| --- | --- | --- |
| **Make a new guild** | Not in a guild, [CHR](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charisma) **20+**, and level **20+** | Name box |
| **Break up your guild** | You are the guild master (rank **0**) | Dismission confirm |
| **Buy a guild admission ticket** | Always | Joining-paper confirm |
| **Buy a guild withdrawal ticket** | Always | Secession-paper confirm |
| **Reserve the arena** | Master, no current booking | Arena list |
| **Get an entrance ticket** | Master, booking already held | One [ArenaTicket](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-tickets) |

**Reserve the arena** stays grey for everyone else. If the booking number is below **0**, **Get an entrance ticket** is grey even for a master.

[Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#crusade) does not grey **Make a new guild** or **Break up your guild**. A live line still does nothing if you click it while Crusade is on. The world also swallows those two packets then.

## Make a new guild

The name box, the **2000** Gold, the level-**100** world gate, and the fail lines are [create a guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#create-guild). This line only lights at level **20**, Charisma **20**, and no guild.

## Break up your guild

Who may click it, the confirm lines, and what members see are [disband a guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#disband-guild). This line only lights for rank **0**.

## Buy a guild admission ticket

Confirm:

**The price for the guild joining paper** **paper is 50Gold. Give it to the master** **of the guild you want to join. He will** **decide to your joining.** **Do you want to buy?**

The hall copy says **50Gold**. The buy is an ordinary shop purchase of **GuildAdmissionTicket**. The catalogue price is **5**. [Charisma](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charisma) uses the shop formula, so **5** almost always leaves the bag.

You must be on a `gldhall…` map. Short Gold or a full bag use the shop refuses (**Not enough Gold.** / **You cannot buy anything because your bag is full.**).

Giving the paper and the master’s Yes / No are [guild membership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-membership). Kennedy given this paper drops it at your feet.

## Buy a guild withdrawal ticket

Confirm (Helbreath English, as printed):

**The price for the guild secession** **paper is 50Gold. Give it to the master** **of the guild you want to join. He will** **to your secession.** **Do you want to buy?**

Same **5** Gold shop buy of **GuildSecessionTicket**. Same shop refuses.

Giving it to your master or to Kennedy is [guild membership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-membership).

**You gave N GuildSecessionTicket to Guildhall Officer.** is the give line.

## Reserve the arena / Get an entrance ticket

Those two lines are the same Kennedy menu. Booking, Gold **1500**, and the day/city pairing are [fight-zone reservations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-reservations). Picking up and using a ticket is [fight-zone tickets](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-tickets).
