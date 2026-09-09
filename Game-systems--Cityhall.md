# City hall services

**William** is the Cityhall Officer. **Offer** opens the civic menu. **Talk** is the mission path ([NPC dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue)). Finding the door is [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services). Which maps hold a hall is [map services](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-services). Affiliation itself is [Aresden, Elvine, and travelers](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#affiliation).

## Where the counter is

You must be **inside** a city hall. There is no farm hall.

| City | Map | Street door (about) |
| --- | --- | --- |
| Aresden | `cityhall_1` | **135–146, 122–129** |
| Elvine | `cityhall_2` | **135–146, 126–133** |

Left-click William. Hold Ctrl and the click is a swing. **Offer** opens the menu. **Talk** prints **Talking to Cityhall Officer...** and asks the world for a mission.

A skill window already open refuses the query: **Item transaction not finished.**

## The civic menu

Grey lines cannot be used. The live ones are dark until you point at them.

| Line | Lights when | What it does |
| --- | --- | --- |
| **Citizenship request.** | You are still a traveler | Ask for this city’s rights |
| **Take the Prize Gold.** | Stored reward Gold is above **0** | Move that Gold into the bag |
| **Take the HERO's items.** | At least **100** EK and **10** contribution (the line). Click only checks **100** EK | Open the hero list ([hero status](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hero-status)) |
| **Cancel the Quest.** | You have a current quest | Drop that mission |
| **Change the play mode.** | Citizen, PK-Count **0**, Crusade off, and you are not a combatant at level **100+** | Toggle civilian / combatant |
| **Teleporting to dungeon level 2.** | Citizen, PK-Count **0**, Crusade off | Open William’s target list ([teleport dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Teleport-dialog)) |
| **Change the part of total war.** | Citizen and Crusade is on | Open the [Crusade duty dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Crusade-duty-dialog) |

## Citizenship request

Confirm **Would you do your duty and responsibility as a citizen of our town?** The waiting line is **Offering Citizenship...**

The world copies the **map’s** town name (`aresden` or `elvine`). You must still be a traveler and at least **level 5**. Already-affiliated characters are refused. A PK count does not prevent this citizenship request.

Success: **Congratulations!! You acquired Citizenship.** A party is broken. The world then toggles you to **civilian** (`arehunter` / `elvhunter`) because you are standing in the hall.

Fail always prints **Failed on acquiring citizenship!** then **Low Level or Criminal Character** / **can't be a citizen** — even when the real reason is “already a citizen.”

The lifecycle (who may ask, what is stored, and that you cannot switch cities) is [citizenship](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Citizenship). The privilege list on the confirm page is [civil rights](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Civil-rights). What each city means is [Aresden](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Aresden-affiliation) or [Elvine](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Elvine-affiliation). The traveler level warning is [leveling](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Leveling).

## Prize Gold, hero items, quests

| Line | Details |
| --- | --- |
| **Take the Prize Gold.** | [Gold](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gold). Confirm **The prize gold for your activities is N Gold. Do you wish to receive this now?** |
| **Take the HERO's items.** | [Hero items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hero-items). **Here are the available HERO's items:** then EK / contribution prices |
| **Cancel the Quest.** | Confirm **Do you want to cancel** / **current quest?** [Cancel a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-cancel) |
| **Talk** (not Offer) | [Quest discovery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-discovery) then [quest services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-services). Offer a mission, refuse, or turn one in |

Travelers never receive a hero piece. A full bag refuses **You cannot carry anymore items.**

## Change the play mode

Civilian is hunter standing (`arehunter` / `elvhunter`). Combatant is ordinary city standing (`aresden` / `elvine`).

The confirm page prints **\*You are a civilian now\*** or **\*You are a combatant now\***, then the Civilian / Combatant lines, then **Would you like to change play mode?**

The world only answers this on a `cityhall…` map. PK-Count above **0** is a silent refuse ([PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties)).

A combatant above level **100** cannot become civilian again. Crossing **100** also turns hunter off ([leveling](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Leveling)). A civilian above **100** can still switch to combatant, then cannot switch back.

Who may enter hunter standing is [hunter mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunter-mode). What “safe” means is [civilian mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Civilian-mode). For target skips and empty William lists, see [actor-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Actor-target-magic) and [teleport lists](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists).

## Teleport and Crusade duty

**Teleporting to dungeon level 2.** asks the world for the list. The search, the click, and Gail’s wartime list are [teleport services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-services). Rows and costs are [teleport lists](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-lists). Paying a yellow row is [charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport). Empty: **There is no area that you can teleport.** The hall also reminds **Civilians cannot go some area.**

**Change the part of total war.** opens the Crusade duty picker (fighter / constructor / commander). For who may pick, see [event eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Eligibility). That journey is [Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade). For commander tools, see [Crusade commander](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-commander). The client draws the line; the hover range is empty, so a later click may not change duty. It is not the [command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall).
