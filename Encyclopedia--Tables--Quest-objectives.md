# Quest objectives

This is the work on every William stage. For target names and tiles, see [quests](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quests). For how Talk pays, see [quest rewards](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-rewards).

There is **no** fetch item, **no** escort, and **no** player timer ([quest time](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-time), [quest items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quest-items)).

## Shared hold

You hold **one** stage. Accept writes it ([accept a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept)). The F5 card is [track a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-track).

| Kind | IDs | Work | Done when |
| --- | --- | --- | --- |
| Hunt | **1–28**, **43–90** | Slay *N* of a type on the listed map | **Rest Monster** **0**, then Talk |
| Observe | **29–34** | Stand in the enemy-city box | Inside the box, then Talk |
| Crusade | **41–42** | Accept the jump | Accept. **No** turn-in |

A catalogue-ID abort can wipe the hold ([quest invalidation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-invalidation)). Death and logout do not.

## Hunt validation

For detail, see [monster-hunt objectives](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-monster-hunt). For counts, see [hunt services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunt-services).

All **76** hunts use the same checks. The killing blow must be **yours**. The body must be an NPC of the named **type**. You must be on the listed map (first **10** letters). Remain falls by **1**.

| Also true in the game |
| --- |
| A summon of that name does not tick |
| `fightzone1–9` and `bisle` never tick |
| A party or follower last hit does not tick |

Type **14** (`Orc` / `Orc-Mage`) counts **either** name. There is no Unicorn hunt in this file.

Accept in the hall does **not** start the count. Walk onto the target map first. **Location: Anywhere** is unused.

Further matching kills can still subtract after remain hits **0**. Pay first if you care.

## Observe validation

For detail, see [location objectives](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-location).

All **six** boxes use range **3**. Aresden walks `elvine`. Elvine walks `aresden`. For tiles, see [quests](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quests).

Helbreath tests the tile you are **leaving**. The first step in does not finish. The next step does. Enter, login, or a target that lands inside can finish on that enter.

Only your body. A party member or follower in the box does nothing.

## Crusade validation

**Accept** is the whole stage. Helbreath clears the hold and jumps to `huntzone1` (Aresden) or `huntzone2` (Elvine). Painted coordinates are **−1** (a free tile). There is no remain, no F5 card, and no William pay.

## Finish

Hunt and observe become **accomplished**, then **Talk** pays ([complete a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-complete)). Turn-in does **not** reuse the offer town gate. Either William pays.

Type **10** never reaches that Talk.
