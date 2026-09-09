# PvP legality

Player-versus-player attacks may be allowed, reduced, or refused depending on citizenship, status, map rules, and attack mode.

A creature target is not this table.

## Order (Helbreath melee)

Player attacker, player target. First match wins. **Denied** means no injury.

| # | Condition | Result |
| ---: | --- | --- |
| 1 | Heldenian map and the fight is not open | Denied |
| 2 | The map has attack off | Denied |
| 3 | Crusade **off** and **you** are a hunter | Denied |
| 4 | You are in peace (combat mode off) | Denied |
| 5 | Target is dead, or the invincible status bit | Denied |
| 6 | Crusade **off**, target is a hunter, target PK **0** | Denied |
| 7 | Target PK **0**, same city, target stands on a town **NONPK** street | Denied |
| 8 | Target PK **0**, target is a traveler, target stands on a town **NONPK** street | Denied |
| 9 | Target is a GM | Denied |
| 10 | **You** are a traveler and target PK **0** | Denied |
| 11 | Same party | Denied |
| 12 | You or target stand on a safe / no-attack tile | Denied |
| 13 | Safe-attack **on** and target is hostile (other city, or either of you is **Criminal**) | **Allowed, half** |
| 14 | Safe-attack **on**, fight zone, same guild | Denied |
| 15 | Safe-attack **on**, fight zone, other guild | **Allowed, half** |
| 16 | Safe-attack **on**, any other pair | Denied |
| 17 | Else | **Allowed, full** |

Hostile for row **13** is relationship **2**, **6**, or **7**: other city, target is Criminal, or you are Criminal against same city.

A Criminal target skips rows **6–8**. Catching them is legal.

Crusade **on** skips rows **3** and **6**. Heldenian does **not**.

## Magic

The same hunter, traveler, party, town **NONPK**, safe-tile, and safe-attack skips run on hostile names. Some buffs also refuse a hunter targeting a combatant.

## Worked cases

| You | Target | Place | SA | Result |
| --- | --- | --- | --- | --- |
| Aresden combatant | Elvine combatant | Field | Off | Full |
| Aresden combatant | Elvine combatant | Field | On | Half |
| Aresden combatant | Aresden innocent | Field | On | Denied |
| Aresden combatant | Aresden innocent | Field | Off | Full (a crime if they die) |
| Aresden combatant | Aresden innocent | Town NONPK | Off | Denied |
| Aresden hunter | Any player | Field, Crusade off | — | Denied |
| Any player | Innocent hunter | Field, Crusade off | — | Denied |
| Traveler | Innocent player | Anywhere | — | Denied |
| Traveler | Criminal | Field | Off | Full |
| Same party | Same party | Anywhere | — | Denied |
| Aresden | Other guild | Fight zone | On | Half |
| Aresden | Same guild | Fight zone | On | Denied |

## Related reading

[player relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Player-relationships) · [hostility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hostility) · [PK rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Pk-rules) · [EK rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Ek-rules)
