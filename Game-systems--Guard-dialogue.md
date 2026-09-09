# Guard dialogue

A **Guard** has no Trade, Offer, or target list. The query is **Talk** only. How that click opens is [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue). For every Talk path, see [NPC dialogue (catalogue)](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npc-dialogue). Whom they hunt is [creature relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-relationships). How they hunt and spawn on a crime is [guard protection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guard-protection).

The catalogue names are **Guard-Aresden**, **Guard-Elvine**, and **Guard-Neutral**. The query title is **Guard**.

## How you talk

Leave [attack mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode). Left-click a **friendly** Guard. The query shows **Talk**. Confirm: **Talking to Guard...**

| You | Query |
| --- | --- |
| Peace, and the Guard is friendly | Opens |
| Attack mode | No query |
| Enemy-city Guard | No query. Hold Ctrl to swing |
| Hold Ctrl on a friendly Guard | Attack |

There is no “too far to talk” check. **OK** closes the box.

## Where they stand

Exact boxes are [map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs).

| Name | Where you meet them |
| --- | --- |
| **Guard-Neutral** | `default` farm-exit squares (about **81–82, 72–73** and **129–130, 74–75**) |
| **Guard-Aresden** | Aresden streets |
| **Guard-Elvine** | Elvine streets |

Talk uses **your** side and **this map’s** name, not which body you clicked. The client always sends Guard Talk as one name.

## What they say

The talk box is a contents page. Live Helbreath clicks:

| You are | You stand on | Opening |
| --- | --- | --- |
| Aresden citizen | `aresden…` | **Hello! I see you are hard at work defending our nation!** … **May Aresien be with you...** |
| Elvine citizen | `elvine…` | **How are you!** … **For the peace of Elvine!** … **protection of Eldiniel** |
| Traveler | `aresden…` | **Hello! This is the city nation Aresden** … **Elvine infidels...** |
| Traveler | `elvine…` | **Hello! This is the city nation Elvine** … **Aresden infidels...** |
| Traveler | `default` | **Welcome to the Helbreath continent.** Two nations, step a symbol, press **F1** for Help |

A citizen on `default` (or any map that is not `aresden…` / `elvine…`) gets flavor **...**

The world also has enemy-town pages (**Die! you Aresden's heathen fellow!** / **Die! you Elvine's heathen fellow!**). The Helbreath query never opens on an enemy Guard, so you do not see those lines from a normal click.

## What they do not do

Guards do not sell, repair, store, teleport, or take civil rights. They do not cancel a quest. Those counters are William, Howard, Tom, and ShopKeeper-W.

They do not pardon a [criminal](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties).
