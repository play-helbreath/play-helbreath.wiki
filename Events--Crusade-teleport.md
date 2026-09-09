# Crusade guild teleport

This is the **guild jump**. For who sets the marker, see [Crusade commander](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-commander). For the construct mark, see [Crusade construction locations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-construct-loc). For civic teleports, see [teleport services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Teleport-services). For recall, see [recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall).

## Who sets it

The commander button is **Middleland teleport position set**. Help says **Click and select the teleport location.**

Y is kept in **100–600**. X is not clamped here. The client sends map name `middleland`. Other game servers are told the same marker.

There is **no** Gold spend.

A later set replaces the old tile. If the guild-mark table is full, the oldest slot can be overwritten.

## Who can jump

Fighter, constructor, and commander buttons all offer **Teleport to the selected area**. Duty must not be **0**. You must be in that guild. The marker must exist.

Not from `middleland`. You are already there.

A locked-map clock refuses and names the lock ([event map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Events--Restrictions)).

## What fails

| Case | What you see |
| --- | --- |
| No marker, or no guild | Silent. You stay |
| Already on `middleland` | Silent. You stay |
| Locked map | Locked-map notify |
| Crusade off | The game **deletes the client** |
| Duty **0** | The game **deletes the client** |

An unguilded citizen has no guild marker. Travelers have no duty jump.

This is not a William hall card. It is not Recall to the farm.

## After Crusade

The marker is event state, not a house ([guild locations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-locations)). Leave, `/ban`, or disband stops the match. Mode end does not keep it as a civic teleport.

For how both marks are shown together, see [Crusade TC locations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-tc). For the painted map, see [Crusade map status](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-map-status).
