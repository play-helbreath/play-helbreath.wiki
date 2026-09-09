# Event items

An **event item** is a bag icon whose use or value depends on a scheduled mode, a dated booking, or a war menu. It is not a catalogue type of its own. Tickets, flags, and soldier scrolls share a few rules. For each war’s journey, see [Events and Wars](https://github.com/play-helbreath/play-helbreath/wiki/Events--README).

[Slates](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Slate) are assembled loot, not a war ticket. Their buffs and bag rules are that page. For catalogue names, see [event items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-items) and the [item index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Items).

## Shared rules

| Rule | What players see |
| --- | --- |
| Shops | Keepers do **not** stock these names (negative or special prices) |
| Death on a war map | Crusade, Heldenian, and city-war deaths skip the bag pool ([death drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops)) |
| Give / warehouse | Ordinary flags and tickets move. Bound soldier scrolls skip death. Use does not check the stamp |
| Event end | Crusade **structures** leave. Bag flags do **not** vanish. Crusade end zeros construct. Heldenian end does not ([Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points)) |
| Reward conversion | Crusade **war contribution** becomes [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience), not a prize icon ([event contribution](https://github.com/play-helbreath/play-helbreath/wiki/Events--Contribution)) |

## Fight-zone tickets

**ArenaTicket** … **ArenaTicket(9)** come from **Get an entrance ticket** after a guild master books an arena. They are dated. An expired ticket is still spent and does not move you. For pickup, jump, and leave, see [Fight-zone tickets](https://github.com/play-helbreath/play-helbreath/wiki/Events--Fight-zone-tickets). For booking, see [Fight-zone reservation](https://github.com/play-helbreath/play-helbreath/wiki/Events--Fight-zone-reservation).

## Occupy flags

Talk to **Gail** ([command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall)). **Taking Flags** opens **You may acquire Flags with EK points.** / **Price is 10 EK per Flag.** Confirm **Take a Flag**.

For who may buy, see [event eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Eligibility). A citizen with at least **10** [EK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ek-credit) gets **AresdenFlag** or **ElvineFlag** (your city) and spends **10**. Travelers get nothing. A full bag prints the ordinary cannot-carry line.

Double-click, then click a tile ([target use](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item)). A legal plant spends the flag. A refuse prints **You can't place flags here!** Crusade does not arm that plant ([Crusade strategic flags](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-flags)). The planted pole is a [dynamic object](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects) (`aresden-flag` / `elvine-flag`). It is map state, not a second bag icon. **AresdenFlag(Master)** / **ElvineFlag(Master)** exist in the catalogue; this client menu does not sell them.

For heldenian plants, see [Heldenian flags](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-flags). For occupy Flag as a mode, see [Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag). For scores, see [event objectives](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-objectives). For pay, see [event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-rewards).

## Heldenian soldier scrolls

While Heldenian is on, Gail’s **Hire a soldier** spends **summon points** (construction points) for a bound **SummonScroll**. For use, refuse, and the follower cap, see [Heldenian summon scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-scrolls) (rows on [scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Scrolls)):

| Menu | Scroll | Spend |
| --- | --- | --- |
| **Sorceress** | **SummonScroll(SOR)** | **2000** |
| **Ancient Temple Knight** | **SummonScroll(ATK)** | **3000** |
| **Elf Master** | **SummonScroll(ELF)** | **1500** |
| **Dark Shadow Knight** | **SummonScroll(DSK)** | **3000** |
| **Heavy Battle Tank** | **SummonScroll(HBT)** | **4000** |
| **Barbarian** | **SummonScroll(BAR)** | **3000** |

Lines stay dull during Crusade or without enough points. **You should join a guild to hire soldiers.** is advice; the world does not check guild. The window prints **Summon points: N**, **Maximum summon points: 12000 points.**, and **Maximum hiring number: 5**. The hire click itself is [command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall). For the pile, see [Heldenian construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-points).

The scroll is bound to your character IDs and stamped with that Heldenian. [Give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give) can still move the icon. A bound piece skips the death pool ([death drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops)). Use does **not** check those stamps ([Heldenian summon scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-scrolls)). A full bag at hire prints the cannot-carry line and keeps the points.

Gail’s teleport list on the same talk is travel, not a bag item.

## What ends with the event

Crusade end recalls hunters, removes war buildings, and clears duty and summon points. The next check converts stored war contribution into experience (winner and loser use different cuts). It does **not** put a unique prize in F6. For cuts, see [event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-rewards).

Heldenian end removes planted occupy poles on those maps. Leftover bag flags and unused scrolls stay until you use, drop, or lose them.
