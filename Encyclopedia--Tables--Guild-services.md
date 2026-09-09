# Guild services

**Kennedy** is the only guild counter. The query title is **Guildhall Officer**. For how you click, see [guild services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-services). For founding, see [create a guild](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#create-guild). For papers, see [guild membership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-membership).

## Provider

Two city halls. No farm hall.

| Who | Tile | Maps |
| --- | --- | --- |
| `Kennedy` | **(42, 44)** | `gldhall_1`, `gldhall_2` |

| Official name | Map | Street | Door tiles |
| --- | --- | --- | --- |
| Aresden Guildhall | `gldhall_1` | `aresden` | **112–114, 96–97** |
| Elvine Guildhall | `gldhall_2` | `elvine` | **76–78, 140–141** |

The telescope name is **GuildHall**. Both doors of a city open the same interior (about **54, 41**). Start tile **(37, 48)**.

You must walk inside. A street Kennedy does not open **Trade**.

Kennedy is not a shop keeper. The world still treats `gldhall…` as a shop floor for the paper buy ([shops](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Shops)).

No other resident founds, disbands, or sells these papers. William, Gail, Tom, Howard, and ShopKeeper-W do not.

There is no guild warehouse and no guild house ([guild locations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-locations)).

## Operations

**Trade** opens the hall menu. **Talk** is flavor (**Talking to Guildhall Officer...**). Grey lines cannot be used.

| Line | Cost | Lights when | Details |
| --- | --- | --- | --- |
| **Make a new guild** | **2000** Gold | Not in a guild, [CHR](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charisma) **20+**, level **20+** | [Create](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#create-guild) |
| **Break up your guild** | None. **2000** is not returned | Rank **0** | [Disband](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#disband-guild) |
| **Buy a guild admission ticket** | Catalogue **5** (confirm says **50Gold**) | Always | [Membership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-membership) |
| **Buy a guild withdrawal ticket** | Catalogue **5** (confirm says **50Gold**) | Always | [Membership](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-membership) |
| **Reserve the arena** | **1500** Gold | Master, no current booking | [Reservations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-reservations) |
| **Get an entrance ticket** | None | Master, booking already held | [Tickets](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-tickets) |

Create still needs level **100**, citizenship of **this** city, and your own hall. The line already lit at **20**. Enemy hall, farm, traveler, or short Gold: **Failed on making a new guild.** / **Guild name already exists.**

[Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#crusade) does not grey create or disband. A live line still does nothing. The world swallows those two packets then.

Join and leave are not hall lines. Buy the paper, then [give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give) it. Kennedy given a secession paper leaves at once (**300** exp lost). Kennedy given an admission paper drops it at your feet.

## Records

There is **no** roster window. For what the world remembers, see [guild records](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#guild-records). For name rules, see [guild names](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-management#guild-names). For ranks, see [guild ranks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-ranks).

`/ban` is not a Kennedy line ([guild dismissal](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-membership#guild-dismissal)).
