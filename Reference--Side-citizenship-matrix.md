# Side and citizenship matrix

Travelers and citizens have different rights, affiliations, and combat relationships.

A Criminal flag is not a city. Pairing two bodies sits later on hostility.

## Legal states

One stored town. One play mode, or none.

| Stored town | F5 / hover | Play mode | Side |
| --- | --- | --- | --- |
| **NONE** / empty | **Traveller** | None | **0** |
| `aresden` | **Aresden Combatant** | Combatant | Aresden |
| `arehunter` | **Aresden Civilian** | Hunter | Aresden |
| `elvine` | **Elvine Combatant** | Combatant | Elvine |
| `elvhunter` | **Elvine Civilian** | Hunter | Elvine |

`arehunter` is still Aresden. `elvhunter` is still Elvine. They are not a third city.

A traveler cannot be hunter or combatant.

## Who may do what

| Action | Traveler | Aresden / Elvine combatant | Same-city hunter |
| --- | --- | --- | --- |
| Walk both farms and both cities | Yes | Yes. Enemy town is hostile later | Yes |
| Shop buy | Yes | Yes | Yes |
| Shop sell | Extra half cut | Ordinary half | Ordinary half |
| Level past **19** | **Travelers cannot level up to 20.** | Yes | Yes |
| `~` | Other travelers | Your city, both spellings | Same |
| Party | Other travelers only | Same side | Same side |
| Found / join a guild | Fail / paper does not ask | Same side | Same side |
| William teleports, prize Gold, `/rep` | Grey or refused | After other gates | After other gates. Some targets refuse civilians |
| Wild packs | They skip you | They hunt you | They hunt you |
| Target another player (Crusade off) | Cannot injure a non-criminal | Can, city rules still apply | Target does not land |
| Be dested (Crusade off) | Same | Can | Target does not land |

## Transitions

| From | Action | To |
| --- | --- | --- |
| Create | — | Traveler |
| Traveler, level **5+**, in that city’s hall | **Citizenship request.** | Citizen of that map’s town. Helbreath then sets hunter because you stand in the hall |
| Traveler, below **5** or already a citizen | Same click | **Failed on acquiring citizenship!** |
| Combatant, on `cityhall…`, PK-Count **0** | **Change the play mode.** | Hunter |
| Hunter, same hall | Same click | Combatant |
| Hunter, crossing level **100** | Automatic | Combatant. Cannot become hunter again |
| Combatant, level **≥ 100** | Hall toggle | Stays combatant |
| Any citizen | Join a guild | Master’s town spelling is copied (including hunter) |

Refused in the game:

| Ask | Result |
| --- | --- |
| Switch Aresden ↔ Elvine | Already-citizen fail |
| Resign to **NONE** | No menu |
| Hold two cities | No |
| Traveler play-mode toggle | No play mode |
| Hunter while PK-Count **> 0** | Silent refuse |
| Hunter during Crusade | Line greys |

Death, jail, and guild leave keep the town. Criminal does **not** strip citizenship. The grant fail text names criminals; the world still accepts a traveler with PK-Count above **0**.

## Related reading

[Aresden, Elvine, and travelers](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#affiliation) · [citizenship](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Citizenship) · [hunter mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunter-mode)
