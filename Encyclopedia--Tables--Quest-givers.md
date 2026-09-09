# Quest givers

This is how every mission **starts**. For the ID list, see [quests](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quests). For stages, see [NPC quests](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npc-quests). For how you find the counter, see [quest discovery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-discovery).

**William** offers all **84** listed missions. No other resident assigns these quests.

## The only start

| What | Where |
| --- | --- |
| Actor | `William` |
| Maps | `cityhall_1` (Aresden), `cityhall_2` (Elvine) |
| Tile | **(45, 43)** |
| Button | **Talk** (not **Offer**) |
| Query title | **Cityhall Officer** |

**Offer** is civic ([city hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall)). **Cancel the Quest.** lives there. It does not hand out a new row.

Shop, Tom, Howard, Gandlf, Kennedy, Gail, Guards, and farm folk never start a mission.

## Shared start gates

These must pass before a row is rolled. For detail, see [quest eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-eligibility).

| Gate | Rule |
| --- | --- |
| Town | Helbreath: safe-town label matches your city. |
| Side | Odd IDs Aresden. Even IDs Elvine |
| Hold | You do not already hold William’s mission |
| PK | PK-Count **0** |
| Level | Row min–max |
| Skill | All rows **−1** (no skill) |

A traveler has no side-**0** row.

## Extra start by kind

| Kind | IDs | Extra before offer |
| --- | --- | --- |
| Hunt | **1–28**, **43–90** | Crusade **off**. Contribution floor **0** |
| Observe | **29–34** | Level **50–300**. Contribution at least **70** / **80** / **90** |
| Crusade | **41–42** | Crusade **on**. Level **31–120**. |

Helbreath then picks **one** remaining row at random.

**Accept** writes the hold ([accept a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept)). **Decline** writes nothing.
