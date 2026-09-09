# Crusade construction locations

This is the **construct mark**. For who plants, see [Crusade constructor](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-constructor). For what a marker becomes, see [Crusade structures](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-structures). For the guild jump, see [Crusade guild teleport](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-teleport). For how both marks are shown together, see [Crusade TC locations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-tc). For the painted map, see [Crusade map status](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-map-status).

## Who sets it

The commander button is **Middleland construction building set**. Help says **Select the construction area and click.**

There is **no** Gold spend. Y is **not** clamped the teleport way (**100–600**). A later set replaces the old tile.

A construction location always refers to **Middleland**. Setting it while viewing a capital overlay still uses the selected coordinates on Middleland.

Other game servers are told the same mark. If the guild-mark table is full, the oldest slot can be overwritten.

## Where you may plant

Constructors see **Construction location: map near x,y**.

You must stand on the **same map name** as the mark, within **10** tiles. No mark, or the wrong map: the plant refuses.

Legal plant maps in the game are `middleland`, `aresden`, and `elvine`. Indoor fixed-day maps refuse. A mark that names `middleland` does not let you plant on a capital street.

| Extra refuse | Why |
| --- | --- |
| Guild cap **10** | That mark already holds ten constructor structures |
| Tower spacing | Arrow / Cannon within **2** tiles, or Y **≤ 32** / **≥ 783** |
| Duty | You are not duty **2** |

You cannot plant ESG, GMG, or ManaStone. Those are Initial structures ([Crusade structures](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-structures)).

## Ownership

The mark is guild event state, not a house ([guild locations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-locations)). Leave, `/ban`, or disband stops the match. Mode end does not keep it as a civic plot.

Two guilds may mark near each other. Spacing checks the nearby tower, not the other guild’s mark.
