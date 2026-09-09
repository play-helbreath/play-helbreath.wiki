# Quest services

**William** is the quest counter. **Talk** offers, refuses, or turns in a mission. **Offer** is the civic menu ([city hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall)); **Cancel the Quest.** lives there. How you find that a Talk can become an offer is [quest discovery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-discovery). How the click opens is [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue). The visual guide sits on the [quest dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Quest-dialog).

For nPC-to-stage links, see [NPC quests](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npc-quests). No other civic body assigns a mission. Shop, smith, warehouse, tower, and guild **Talk** are flavor. Guards are [location lines](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guard-dialogue). Hunt kills and the remain count are [hunt services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunt-services).

## Who may ask

The shared gates (town, side, level, contribution, Crusade) are [quest eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-eligibility). You must **Talk** while Helbreath treats you as on a safe-town map whose town label matches your city. That includes your hall (`aresden` / `elvine`). Middleland and the enemy hall are the wrong-town refuse. **Side** then picks your city’s rows. How you find William is [quest discovery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-discovery).

PK-Count above **0** is the criminal refuse ([PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties)).

You may hold **one** mission. An unfinished cityhall mission is the already-on-mission refuse. A mission that is not William’s is treated as “no matching mission” (this catalogue never assigns one from anyone else).

## What Talk can return

Refuse wording is in the client contents pack. The four cases are already on [NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue).

| Situation | What happens |
| --- | --- |
| No mission, you qualify | Offer box (**Accept** / **Decline**) |
| Unfinished William mission | Refuse page (**OK**) |
| Finished William mission | No talk box. The world pays |
| Wrong town | Refuse page (**OK**) |
| PK-Count above **0** | Refuse page (**OK**) |
| No row matches | Refuse page (**OK**) |

**Decline** only closes. **Accept** takes the mission ([accept a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept)).

A hunt offer prints **Objective: slay N Name**, then **Location: Anywhere** or **Map: …** and optional **Position: X,Y within N blocks**, then **Contribution:NPoints**. A go-to-place offer uses **Objective: Observe the enemy**. A Crusade rear-invasion offer uses **Operation plan: Enemy rear invasion** and **Would you try this quest?**

William offers these three kinds of mission. Hunt and observe rows are everyday. Rear-invasion rows only appear while [Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#crusade) is on.

Helbreath picks **one** matching row at random and **one** of three prize slots.

## After you Accept

The world writes the mission and sends the Quest window contents plus a remain count. The F5 **Quest** button shows that card ([track a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-track)).

A hunt or observe mission stays until you finish it or cancel. A Crusade type-**10** Accept is a one-shot jump to the listed target; the mission is then cleared. There is no turn-in.

## Progress and turn-in

When the objective is done, the event list prints **Congratulations! You completed your quest!** Talk to William again. Helbreath pays and clears ([complete a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-complete)). There is no second confirm.

## Cancel

On the civic menu, **Cancel the Quest.** The confirm and what it wipes are [cancel a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-cancel).
