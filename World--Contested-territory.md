# Contested territory

Contested maps sit **between** the two cities. Neither town label owns them. Other-city targets are expected here. City streets stay [faction territories](https://github.com/play-helbreath/play-helbreath/wiki/World--Faction-territories) even when a war is on.

This Helbreath set has **four** contested maps. They are the Middleland game server family and the [Middleland](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps#middleland) heading.

## The maps

| Map | Kind | Access | Conflict note |
| --- | --- | --- | --- |
| `middleland` | Main field | City north/south edges; William teleport (**0** Gold); dungeon and Tower / Icebound doors | Level floor **20**. Other-city PvP. Crusade staging |
| `2ndmiddle` | Second field | Aresden Farm ↔ Elvine Farm | Upper cap **120**. Same meeting-field targets |
| `middled1x` | Field dungeon | Door on `middleland` | Returns to the field. Not a city dungeon |
| `middled1n` | Underground crossing | `arefarm` and both city streets | Level **30**–**100**. Links Aresden and Elvine under the field |

Town labels are the map names (`middleland`, `2ndmiddle`, `middled1n`, `middled1x`), not `aresden` / `elvine`.

## Approach routes

Do not treat these as a full exit list.

- Walk north off `aresden` or south off `elvine` onto `middleland`.
- William in your hall can target **Middleland** for **0** Gold (criminals allowed; civilians get an empty list).
- `2ndmiddle` is the farm-to-farm field (`arefarm` / `elvfarm`).
- `middled1n` is the farm / city underground link.
- `middled1x` is the entrance on the main field.

`middleland` also doors toward Tower of Hell (`toh1`) and Icebound. Those maps are not contested city ground. [Tower of Hell](https://github.com/play-helbreath/play-helbreath/wiki/World--Tower-of-hell) and [Icebound](https://github.com/play-helbreath/play-helbreath/wiki/World--Icebound) own them.

Travel to the Middleland region is [cross-game server travel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cross-shard-travel) when leaving a city region.

## Conflict on this ground

| Rule | What happens |
| --- | --- |
| Other-city combatant target | Hostile. EK if they die ([hostility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hostility)) |
| Same-city innocent target | Legal on the field (not a town **NONPK** street). PK if they die |
| Traveler targeting an innocent | Refused |
| Civilian / hunter (Crusade off) | Immediate [forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall) from `middle…` maps and `2ndmiddle` |
| Below `middleland` level **20** | Forced home |
| Below **30** or at/above **100** on `middled1n` | Forced home |
| Above **120** on `2ndmiddle` | Forced home |
| [Energy Sphere](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Energy-sphere) | Push the ball to a city portal on Middleland. Structures: [map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources) |

This is not a fight-zone arena. Bags can drop. Hunt ticks can count. There is no booking window.

## Event-dependent changes

[Crusade](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade) is staged from Middleland and the two home cities. While it is on, civilian teleport skips lift against the other city, and the hunter pull off these maps stops. The war journey stays on Events.

[Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#apocalypse) can open gates and wipe maps. Icebound is reached from this field and is listed with Apocalypse.

Heldenian is a different set of maps, not this field.

Locked-map time can dump a target or Recall onto the locked map instead of home.

## What is not contested

| Place | Why not |
| --- | --- |
| Aresden / Elvine streets and farms | City-owned. War overlays do not rename them |
| `default`, `bisle`, fight zones | [Neutral territory](https://github.com/play-helbreath/play-helbreath/wiki/World--Neutral-territory) |
| `aresdend1` / `elvined1` | City dungeons ([dungeons](https://github.com/play-helbreath/play-helbreath/wiki/World--Dungeons)) |
| Paid `dglv` floors | [Dungeons](https://github.com/play-helbreath/play-helbreath/wiki/World--Dungeons) |
| Tower of Hell | [Tower of Hell](https://github.com/play-helbreath/play-helbreath/wiki/World--Tower-of-hell) |
| Heldenian / Apocalypse interiors | Event realms |
