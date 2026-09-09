# NPC dialogue

This is every player-facing **Talk** path. For how the click opens, see [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue). For identity, see [NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npcs). For buttons, see [NPC services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npc-services). Quest stages sit on later quest records.

The English for flavor pages lives in the client contents pack, which is **not** in the game. For guard openings that were clicked in the game, see [guard dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guard-dialogue).

## How a path starts

Leave [attack mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode) when the row says peace. **Left-click** the body. **Right-click** does not talk. A skill window already open prints **Item transaction not finished.**

| You | Query |
| --- | --- |
| Peace, friendly civic or Guard | Opens |
| Attack mode on Shop / Tom / Howard | Nothing |
| Attack mode on William / Kennedy / Gandlf / Gail / Guard / Unicorn / folk | Swing if you hold Ctrl; else no query |
| Enemy-side Guard | No query |
| **Gail** | Query, but **no Talk** button |

## Query titles and buttons

| Who | Title | Left | Middle | Talk |
| --- | --- | --- | --- | --- |
| `ShopKeeper-W` | **Shop Keeper** | **Trade** | **Sell** | Flavor |
| `Tom` | **BlackSmith Keeper** | **Trade** | **Sell** | Flavor |
| `Howard` | **Warehouse Keeper** | **Withdraw** | — | Flavor |
| `William` | **Cityhall Officer** | **Offer** | — | Mission path |
| `Kennedy` | **Guildhall Officer** | **Trade** | — | Flavor |
| `Gandlf` | **Sorcerer** | **Learn** | — | Flavor |
| `Gail` | **Heldenian staff officer** | **Trade** | — | **None** |
| Guard | **Guard** | — | — | Location page |
| `Unicorn` | **Unicorn** | — | — | Flavor |
| `McGaffin` | **Mcgaffin** | — | — | Flavor |
| `Perry` | **Perry** | — | — | Flavor |
| `Devlin` | **Devlin** | — | — | Flavor |

**Talk** is hidden while a talk box is already open.

## Confirm lines

Talk prints one event-list line, then the server responds.

| Who | Event list |
| --- | --- |
| `Kennedy` | **Talking to Guildhall Officer...** |
| `ShopKeeper-W` | **Talking to Shop Keeper...** |
| `Tom` | **Talking to Blacksmith Keeper...** |
| `William` | **Talking to Cityhall Officer...** |
| `Howard` | **Talking to Warehouse Keeper...** |
| `Gandlf` | **Talking to Sorcerer...** |
| Guard | **Talking to Guard...** |
| `Unicorn` | **Talking to Unicorn...** |
| `McGaffin` | **Talking to a town man...** |
| `Perry` | **Talking to a town maiden...** |
| `Devlin` | **Talking to a town magician...** |

`Gail` never prints a Talk line.

## William Talk

**Offer** is civic. **Talk** is the only mission door ([quest discovery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-discovery)).

| Condition | Box | Buttons |
| --- | --- | --- |
| Unfinished cityhall mission | Refuse | **OK** |
| A mission from someone else | Refuse | **OK** |
| Not in your city’s safe town | Refuse | **OK** |
| PK count above **0** | Refuse | **OK** |
| No row matches side, level, contribution | Refuse | **OK** |
| A row matches | Offer | **Accept** / **Decline** |
| Cityhall mission already finished | Pays and clears | — |

Exact refuse wording is in the contents pack. For offer text, see [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue). For **Accept** / **Decline**, see [quest services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-services).

## Guard Talk

Talk uses **your** side and **this map’s** name, not which body you clicked.

| You | Map | Page |
| --- | --- | --- |
| Aresden citizen | `aresden…` | Own-city |
| Elvine citizen | `elvine…` | Own-city |
| Traveler | `aresden…` | Neutral Aresden |
| Traveler | `elvine…` | Neutral Elvine |
| Traveler | `default` | Welcome / **F1** |
| Citizen | Any other map | Flavor **...** |
| Enemy town (if Talk arrived) | Other city | Enemy-heathen page |

The Helbreath query never opens on an enemy Guard, so you do not see the heathen lines from a normal click. For openings, see [guard dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guard-dialogue).

## Flavor-only Talk

These names return a contents page. **OK** closes it. No mission, no stock change.

`ShopKeeper-W`, `Tom`, `Howard`, `Kennedy`, `Gandlf`, `Unicorn`, `McGaffin`, `Perry`, `Devlin`.

Farm creatures and other hunt names do not talk. `Unicorn` is the exception among catalogue hunt rows.

## Box buttons

| Buttons | Meaning |
| --- | --- |
| **OK** | Flavor or refuse. Close |
| **Accept** / **Decline** | Mission offer. **Decline** only closes |
| **Next** | Closes the box |

Give / Exchange / Sell / Repair / Deposit reuse the small query. That is not conversation ([give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give)).
