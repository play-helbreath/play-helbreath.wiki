# Crusade TC locations

TC is the **pair of guild marks** the world echoes back. For how you jump, see [Crusade guild teleport](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-teleport). For how you plant, see [Crusade construction locations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-construct-loc). For the painted marker list, see [Crusade map status](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-map-status).

## The two marks

| Mark | Window line | Unset line |
| --- | --- | --- |
| Teleport | **Teleport position: map near X, Y** | **Teleport position is not set.** |
| Construct | **Construction location: map near X,Y** | **Construction unavailable: Unable to construct** |

A commander set writes both slots on the same guild row. The next ask copies the construct tile onto you so a plant can check the **10**-tile range.

Duty **0** gets nothing. No guild match is silent.

## Who asks

Duty windows ask about every **10** s while they are open. A commander set also asks at once.

Fighters and constructors use this ask for the text and the ground icons. They do not refresh the structure overlay here.

## What you see

On the commander / constructor / fighter map, a set teleport draws the jump icon. A set construct draws the build icon.

While Crusade is on, those same icons can paint on the playfield at the stored XY. The draw does not test the mark’s map name. A Middleland tile number can still appear on a capital view.

Start values are **−1**. A later set replaces the old pair. Leave, `/ban`, or disband stops the match.

The marks are not strike halls, not ManaStone, and not Occupy poles ([Crusade strategic flags](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-flags)). They do not win Crusade.

For how Y is clamped on a teleport set, see [Crusade guild teleport](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-teleport). For construction locations that always refer to Middleland, see [Crusade construction locations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-construct-loc).
