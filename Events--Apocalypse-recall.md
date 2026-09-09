# Apocalypse forced recall

This is **how you leave** an Apocalypse map. For shared dumps, see [post-event recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Recall). For ordinary **Recall**, see [recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall). For when the event ends, see [Apocalypse completion](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-completion). For the six flagged floors, see [map event roles](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-event-roles).

## The three pulls

| When | Who | Line | Target |
| --- | --- | --- | --- |
| event **starts** | Occupants of Infernia / Procella | **You are recalled by force, because the Apocalypse is started.** | Home table, at once |
| Login or re-init while the event is **on** | You are on any `ApocalypseMap` | Silent | `druncncity` start **(108, 129)** |
| event is **off** | Anyone still on an `ApocalypseMap` | Silent. No “time has run out” line | Home table |

Home table is farm, town, or `default` by side and level ([recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall)).

Usual home tiles:

| Who | Target |
| --- | --- |
| Traveler | `default` **(134, 37)** |
| Aresden, **80** or below | `arefarm` **(50, 95)** |
| Aresden, **81** or above | `aresden` **(140, 49)** |
| Elvine, **80** or below | `elvfarm` **(124, 151)** |
| Elvine, **81** or above | `elvine` **(158, 57)** |


`icebound` is **not** an `ApocalypseMap`. It is never in these checks.

The six flagged files are `druncncity`, `inferniaA`, `inferniaB`, `maze`, `procella`, and `abaddon`.

## After the event ends

The close line comes first ([closing Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gate-close)). The silent dump is a later **3** s check, not the close tick itself.

If you are standing on a walk corner when the event ends, that walk does **not** send you. The next **3** s check sends you home.

A locked-map timer can steal the target and drop you back on the locked map ([post-event recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Recall)).

On the game the same **3** s walk **stops if a earlier slot went empty** after a pull. A later body on the list waits another **3** s.

## Dead, logout, offline

The jump does not fire while you are dead. After you [Restart](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Restart), you are already on a home or resurrection start. The silent dump never sees that corpse.

A logout count does not cancel a tick already running. Offline players are not pulled. Login later:

| event | Where you were saved | Result |
| --- | --- | --- |
| On | An `ApocalypseMap` | `druncncity` **(108, 129)** |
| Off | An `ApocalypseMap` | Silent home on the next **3** s check |

## What you keep

The bag stays. There is no Apocalypse character field and no war-pile convert ([Apocalypse completion](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-completion)).

A trade in progress is cancelled when the jump starts.

Voluntary **Recall** on `maze` / `procella` / `abaddon` still prints **You can not recall in this map.** and spends mana or the scroll until you are outside that map.

Dying out is another leave path. Restart targets are the ordinary home / `resurr` table, not this dump.
