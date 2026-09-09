# Event map transformations

This is **what the ground gains and loses** when a mode turns. For which maps a mode uses, see [event maps](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-maps). For structure life, see [event structure life](https://github.com/play-helbreath/play-helbreath/wiki/Events--Structures). For what you cannot click, see [event map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Events--Restrictions). How leftovers are swept sits on the cleanup guide.

The AMD file does not change. Tiles stay the same size.

## Every mode

| Mode | Trigger | What appears | What leaves | Reversal |
| --- | --- | --- | --- | --- |
| Crusade | Mode start | ESG / GMG / ManaStone. Strike halls at **13** HP. Later towers and walkers | Nothing of the street | Mode end deletes types **36–42** and walkers. Halls stay as buildings |
| Heldenian | Mode start | Type **1**: **92** `BtField` towers. Type **2**: winner gates on `HRampart`; auto flag on `GodH` | Anyone already on those maps. Old NPCs and occupy poles | **5** min safe window. Ordinary end often leaves structures. Next start wipes ([Heldenian cleanup](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-cleanup)) |
| Apocalypse | Mode start | Later type-**2** gates after a wipe | Extra spawns on Infernia / Procella (the creature population cap **0**). People on those floors go to town ([Apocalypse spawning](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-spawning)) | Gates close. Object cap returns. Standing on an `ApocalypseMap` while off dumps you to town |
| City War | Starter, if armed | Intended Rampart gates | The game has no live `gate-n` | Same Heldenian targets go dull |
| Occupy Flag | Target-use | A city pole (dynamic object) | The bag flag | The pole stays until a later wipe ([Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag)) |
| Energy Sphere | Availability unconfirmed | The ball and a goal marker | The last ball | Goal-in deletes both |
| Fight zones | A live book | Occupied arena | The leftover `fightzone9` is not on the hall menu | The window ends |

Safe pads on civic maps do **not** move ([map safe zones](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-safe-zones)). `BtField` has none.

## Crusade ground

Each city strike building returns to **13 HP**. Initial structures appear when Crusade begins ([map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources)).

A meteor that leaves a hall standing can plant `fire2` for about **50** minutes. That sprite is its own timer. Mode end does not wait for it ([dynamic objects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects)).

Street NPCs stay. Constructor towers and recalled walkers are extra bodies ([war units](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-war)).

## Heldenian ground

Start first empties the three fortress maps. Then it builds the type you got. Prep lasts **5** minutes. The fight-closed state is a later restriction, not a new tile.

Random hunt on those maps stays off while Heldenian (or the safe window) is on.

Type **2** gates are `gate-a` / `gate-e` from the winner’s last side. City War was meant to use `gate-n`. That name is not live here.

## Apocalypse ground

Infernia A/B and Procella zero their object cap and force-recall occupants. When the floor is empty, the type-**2** gate can send you on ([opening Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gates)).

`druncncity`, `maze`, and `abaddon` do **not** wipe at start. Login on an `ApocalypseMap` dumps `druncncity` **(108, 129)**.

The game has no type-**1** Icebound gate. Killing **Abaddon** does not close the route.

Thunder can still strike on Abaddon maps ([Thunder floor](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-thunder)).

## What does not transform

| Look | Why |
| --- | --- |
| Map size and terrain | Permanent terrain remains unchanged |
| Civic shop and bank structures | They keep standing |
| Icebound weather | Always snow. Not an `ApocalypseMap` |
| Middleland hunt | Crusade does not wipe the field |
