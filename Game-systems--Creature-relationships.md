# Creature relationships

Every actor carries a **side**. That number decides whom a creature hunts, whom a guard protects, and what the name plate prints under the figure. Your own standing is [Aresden, Elvine, and travelers](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#affiliation). Player-versus-player plates are [player-versus-player](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Player-versus-player). The pair catalog is [player relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Player-relationships). This page is the creature side of that table.

For catalogue pools, see [creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics). Hunt names sit in [creatures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creatures).

## The four sides

| Side | Who uses it | Default stance |
| --- | --- | --- |
| **0** Neutral | Tom, ShopKeeper-W, Howard, Guard-Neutral, Rabbit, Cat, Unicorn | Does not hunt. Plate **Neutral** |
| **1** Aresden | Guard-Aresden, Aresden summons and war units | Friendly to Aresden citizens. Hostile to Elvine |
| **2** Elvine | Guard-Elvine, Elvine summons and war units | The mirror of side **1** |
| **10** Wild | Slime, Orc, Skeleton, Dummy, most farm and dungeon packs | Hostile to every **citizen**. Same-side wild bodies skip each other |

A player traveler is also side **0**. That is why a Rabbit and a traveler look **Neutral** to each other.

A create flag can overwrite side (war summons, some event spawns). The live number is what counts, not the file row.

## Whom a creature hunts

Helbreath scans the search box ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)). These targets are skipped.

| Target | Who skips them |
| --- | --- |
| A **traveler** (side **0**) | Every NPC, even a traveler **Criminal**. Farm Slimes do **not** swing at travelers |
| Same side, and not a **Criminal** | City guards, summons, and other side **1** / **2** bodies |
| A neutral NPC (side **0**) | Wild packs (they do not farm Tom) |
| Another wild (side **10**) | Other wild packs |
| An invisible target | Every NPC except a spawn that can pierce invisibility |
| Pretend-Corpse / a corpse | The live scan; the dead slot is empty |

Then the remaining nearest target is taken.

| Actor | Hunts |
| --- | --- |
| Wild pack (side **10**) | Aresden and Elvine citizens, and **Criminals** of either city |
| Guard-Aresden | Elvine citizens, and **Criminals** (including Aresden PKs) |
| Guard-Elvine | Aresden citizens, and **Criminals** |
| Guard-Neutral / Tom / shop | Nobody. Action limit also blocks a swing |
| Rabbit / Cat / Unicorn | Nobody (side **0**) |
| Your [summon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning) | The other city. Not travelers. Not your city |

A same-city **Criminal** is hostile to that city’s guards. Catching them is not a crime ([criminal actions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Criminal-actions)).

## What the plate prints

Helbreath writes a second line under the NPC name. Confusion or illusion replaces it with **(Unknown)**.

| Plate | When |
| --- | --- |
| **(Enemy)** red | Wild pack versus a citizen. Other-city guard or summon. A criminal looking at a mismatched side |
| **(Friendly)** green | Same-city guard, shop, or summon, and you are innocent |
| **Neutral** blue | Side **0** actor, or you are a traveler looking at a city NPC |

A Berserk or Frozen suffix can sit on the name. That is a status, not a side change ([status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects)).

## Ownership

A [summon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Summoning) copies the **target master’s** city. It follows that master. It is not wild: it grants **0** experience and leaves no pile.

Ordinary taming is unavailable, so it does not change a wild creature's allegiance.

War units and [event creatures](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-event) keep the side the event assigned. Their objectives are the event pages.

## Event overrides

Crusade, Heldenian, and Apocalypse can spawn city-sided units, flip a structure’s side, or force a recall. Those modes do **not** change every wild pack to your city. A Slime on `arefarm` stays wild.

Crusade also changes how **player** plates are drawn ([Events](https://github.com/play-helbreath/play-helbreath/wiki/Events--README)). The creature hunt table above still uses side and Criminal.
