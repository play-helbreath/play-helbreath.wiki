# Crusade map status

This is the **commander map**. For structures, see [Crusade structures](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-structures). For guild marks, see [Crusade guild teleport](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-teleport) and [Crusade construction locations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-construct-loc). For how both marks arrive together, see [Crusade TC locations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-tc). For heldenian overlay, see [event scoring](https://github.com/play-helbreath/play-helbreath/wiki/Events--Scoring).

## Who sees what

The commander window (dialog **36**) is the live map. It asks for `middleland` about every **10** s while it is open.

Fighters and constructors get one Middleland snapshot when Crusade starts (if they are citizens). Their windows only draw **ManaStone**. They do not refresh that overlay.

| Icon | Meaning | Who sees it |
| --- | --- | --- |
| Collector | **Mana Collector** | Commander |
| Tower | **Arrow Guard Tower**, **Cannon Guard Tower**, or **Detector** | Commander |
| ManaStone | Neutral marker | Commander, and the start snapshot |
| You | Your tile, if you stand on `middleland` | Commander |

City **1** and city **2** use different colors on collectors and towers. ManaStone has one icon.

## What is not on the map

| Thing | Why |
| --- | --- |
| ESG / GMG | Never added to the overlay list |
| Strike halls | Footprints, not structures |
| Walkers | Not structures |
| Capital constructor structures | This client always asks for `middleland` |
| Other maps | A remote ask that is not `middleland` is refused |

You still fight ESG and GMG on the street ([Crusade structures](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-structures)).

A down Middleland game server leaves the remote list empty.

## Refresh

The Middleland host copies its marker list to the other game servers about every **3** s. Opening the commander map then pulls that copy.

The list can hold **300** structures. The world sends them in chunks of **100**.

Non-commanders are cut to the first **3** list slots, and only **ManaStone** is copied into those slots. After a stone is destroyed, a later snapshot can go blank. Fighters do not ask again.

Duty **0** does not get guild marks with the overlay ask.
