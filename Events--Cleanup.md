# Event cleanup

This is **what disappears when a mode ends**. For how you leave, see [post-event recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Recall). For what the ground gained, see [event map transformations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Transformations). For structure life, see [event structure life](https://github.com/play-helbreath/play-helbreath/wiki/Events--Structures). For ready-for-next, see [event reset](https://github.com/play-helbreath/play-helbreath/wiki/Events--Reset).

## Every mode

| Mode | Goes | Stays |
| --- | --- | --- |
| Crusade | Types **36–42** (towers, ESG, GMG, ManaStone). Walkers **43–47** and **51**. About **3** s linger | Civic halls. `fire2` until its **50** min timer. Bag is untouched |
| Heldenian | Occupy poles at the first finale dump. Leftover NPCs wait for target, linger, or the next start | Bag flags and leftover **SummonScroll**. The **5** min safe window. Ordinary end often leaves towers and gates ([Heldenian cleanup](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-cleanup)) |
| Apocalypse | Open type-**2** gates. Object cap returns | Ordinary piles. **Abaddon** leftover if no starter is armed. Route maps themselves |
| City War | Intended gates. The game has none live | Same targets go dull |
| Occupy Flag | Fortress poles at Heldenian end | Bag flags. Middleland weights wait ([Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag)) |
| Energy Sphere | The ball and its goal marker on a score | Nothing scheduled |
| Fight zones | The live book | `fightzone9` leftover. Unused tickets in the bag |

Unresolved players who are offline keep their bag. The world does not mail leftover icons.

## Crusade

Mode end deletes constructor and Initial structures, then kills recalled walkers. Strike halls stay as buildings. Their HP waits for the next start restore.

A meteor `fire2` ([Crusade meteor warning and strike](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-meteor)) is its own dynamic object. Cleanup does not wait for it ([dynamic objects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects)).

Duty, event registration, and war contribution are **not** wiped in this sweep. The next convert tick clears them ([event reward delivery](https://github.com/play-helbreath/play-helbreath/wiki/Events--Rewards)).

## Heldenian

Occupy poles strip when the first finale dump fires. Ordinary end often **leaves** towers, gates, and hire bodies. See [Heldenian cleanup](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-cleanup) for the structures that can remain. Bag flags stay. Hire scrolls stay bound to the previous event registration until you use or drop them.

The safe window is still on the maps. Swings stay **0** there until it ends ([event map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Events--Restrictions)).

## Apocalypse

Gates close. Infernia / Procella can spawn again. Killing **Abaddon** does **not** run this sweep ([Apocalypse completion](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-completion)).

In the game no Apocalypse starter is armed, so end does **not** kill a leftover **Abaddon** body. It can stand until someone drops it.

## What is not cleanup

| Look | Details |
| --- | --- |
| Home jump | [Post-event recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Recall); [Heldenian recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-recall) |
| Shop cut / last winner | [Event reset](https://github.com/play-helbreath/play-helbreath/wiki/Events--Reset); [event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-rewards) |
| Street ShopKeeper / Tom | They never left |
