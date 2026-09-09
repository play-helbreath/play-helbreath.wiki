# NPC dialogue

A **talk** is a left-click on a civic body that opens a small query, then either a local service window or a talk box from the world. Finding the door is [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services). Named people are in [NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npcs). For every Talk path, see [NPC dialogue (catalogue)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npc-dialogue). Stand tiles are [map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs). How a click chooses talk versus a swing is [target selection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Target-selection). The visual guide sits on the [NPC talk dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Npc-talk-dialog).

[Buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy), [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell), [repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair), [deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit), [retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve), [learn magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Learning-magic), and [teleport lists](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists) are the service windows. This page is the shared conversation: how it starts, which buttons appear, what Talk can return, and how it closes.

## How you start it

In the game, **left-click** the body (no Ctrl). The query sits near the pointer. There is no “too far to talk” check and no facing rule. You only need their tile under the mouse.

**Right-click** does not open talk.

A skill window already open ([use a skill](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-skill)) refuses the query: **Item transaction not finished.**

Walking does not close the query. Changing map does.

## Who opens a query

Leave [attack mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode) first when the row says peace. Hold Ctrl and those three shop bodies do nothing; other civic names become a swing.

| Body | Query title | Ordinary click | Hold Ctrl |
| --- | --- | --- | --- |
| **ShopKeeper-W** | **Shop Keeper** | Query | Nothing |
| **Tom** | **BlackSmith Keeper** | Query | Nothing |
| **Howard** | **Warehouse Keeper** | Query | Nothing |
| **William** | **Cityhall Officer** | Query | Attack |
| **Kennedy** | **Guildhall Officer** | Query | Attack |
| **Gandlf** | **Sorcerer** | Query | Attack |
| **Gail** | **Heldenian staff officer** | Query | Attack |
| **Guard** | **Guard** | Query if peace and friendly | Attack |
| **Unicorn** | **Unicorn** | Query if peace | Attack |
| **McGaffin** | **Mcgaffin** | Query if peace | Attack |
| **Perry** | **Perry** | Query if peace | Attack |
| **Devlin** | **Devlin** | Query if peace | Attack |

An enemy-side Guard does not open the query. Farm creatures and other catalogue names do not talk.

## Query choices

The left button is a **local** service. It does not ask the world to Talk. The right button is **Talk**. Shop and smith also show **Sell** in the middle.

| Title | Left | Middle | Talk |
| --- | --- | --- | --- |
| Shop Keeper | **Trade** ([stock](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Shopkeeper)) | **Sell** | Yes |
| BlackSmith Keeper | **Trade** ([stock](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Blacksmith)) | **Sell** | Yes |
| Warehouse Keeper | **Withdraw** ([vault](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#bank)) | — | Yes |
| Cityhall Officer | **Offer** ([hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall)) | — | Yes |
| Guildhall Officer | **Trade** ([hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-services)) | — | Yes |
| Sorcerer | **Learn** ([tower](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wizard-tower)) | — | Yes |
| Heldenian staff officer | **Trade** ([hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall)) | — | No |
| Guard, Unicorn, town folk | — | — | Yes |

**Talk** is hidden while a talk box is already open. **Gail** has no Talk button.

Dragging a bag icon onto a person reuses this same small box for **Give** / **Exchange**, **Sell** / **Repair**, or **Deposit**. That is not conversation ([give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give), [exchange](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Exchange), [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell), [repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair), [deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit)).

## After Talk

The event list prints one line, the query closes, and the server responds.

| You clicked Talk on | Event list |
| --- | --- |
| Kennedy | **Talking to Guildhall Officer...** |
| ShopKeeper-W | **Talking to Shop Keeper...** |
| Tom | **Talking to Blacksmith Keeper...** |
| William | **Talking to Cityhall Officer...** |
| Howard | **Talking to Warehouse Keeper...** |
| Gandlf | **Talking to Sorcerer...** |
| Guard | **Talking to Guard...** |
| Unicorn | **Talking to Unicorn...** |
| McGaffin | **Talking to a town man...** |
| Perry | **Talking to a town maiden...** |
| Devlin | **Talking to a town magician...** |

The talk box is a scroll of lines plus one of three button rows:

| Buttons | Meaning |
| --- | --- |
| **OK** | Flavor or a refuse page. Close it |
| **Accept** / **Decline** | A mission offer. **Decline** only closes |
| **Next** | Closes the box |

Shop, smith, warehouse, guild, sorcerer, Unicorn, and the three town folk only return flavor. **OK** closes it. The English lives in the client contents pack, which is not in the game.

## Cityhall Talk

**Offer** is the civic menu. **Talk** is the mission path.

| Situation | What you see |
| --- | --- |
| Unfinished cityhall mission | Refuse page (**OK**) |
| A mission from someone else | Refuse page (**OK**) |
| Not standing in your city’s safe town | Refuse page (**OK**) |
| PK count above 0 | Refuse page (**OK**) |
| No row matches side, level, and contribution | Refuse page (**OK**) |
| A row matches | Offer box (**Accept** / **Decline**) |
| Cityhall mission already finished | Helbreath pays and clears ([complete a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-complete)) |

Exact refuse wording is in the contents pack. The gates are [quest eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-eligibility). Finding William, and what is not a bulletin, is [quest discovery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-discovery). Offer, turn-in, and cancel are [quest services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-services).

## Guard Talk

Peace and a friendly Guard open Talk only. The lines are [guard dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guard-dialogue).

Off those maps the Guard falls back to flavor.

## Mission offer (shared box only)

A hunt offer adds **Objective: slay N Name**, then **Location: Anywhere** or **Map: …** and optional **Position: X,Y within N blocks**, then **Contribution:NPoints**, then **I will appreciate it if you succeed.** / **So, would you?**

A go-to-place offer uses **Objective: Observe the enemy** and the same location lines.

A Crusade rear-invasion offer uses **Operation plan: Enemy rear invasion**, the four plan lines, a teleport destination, and **Would you try this quest?**

**Accept** takes the mission ([accept a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept)). **Decline** closes with no change. The counter workflow is [quest services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-services). Hunt remain ticks are [hunt services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunt-services).
