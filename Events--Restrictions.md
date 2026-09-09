# Event map restrictions

This is **what a mode blocks**. For who may walk in, see [event eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Eligibility). For the click path, see [event entry](https://github.com/play-helbreath/play-helbreath/wiki/Events--Entry). For per-map floors, see [map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-restrictions). For the pull itself, see [forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall). For end dumps, see [post-event recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Recall) and [Heldenian recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-recall).

## Every mode

| Mode | Target / door | Recall | Fight and magic | Items / followers |
| --- | --- | --- | --- | --- |
| Crusade | Locked-map targets can dump you back. Civilian teleports **work** | Enemy-town stay still runs. Travelers in a capital dump fast | Other-city targets work even for civilians | Guild create / disband swallowed. Opposite-city `@` / `^` muted |
| Heldenian | Hunters get an empty Gail list. Closed fight: no player target | Ordinary Recall still works on these files | Prep and the **5** min safe window: no melee, many spells | Slate is eaten with no buff. Hire scrolls need the fight on |
| Apocalypse | No city gate. Login on an `ApocalypseMap` dumps `druncncity` | **You can not recall in this map.** on `maze` / `procella` / `abaddon`. Mana or the scroll is still spent | Ordinary combat | Wipe start dumps Infernia / Procella |
| City War | Same Heldenian targets | `GodH` can dump you at once | Hunters still cannot injure a player while Crusade is off | No live `gate-n` ([City War](https://github.com/play-helbreath/play-helbreath/wiki/Events--City-war)) |
| Occupy Flag | **You can't place flags here!** on a bad tile | Ordinary | Ordinary | Spent only on a legal plant ([Occupy Flag](https://github.com/play-helbreath/play-helbreath/wiki/Events--Occupy-flag)) |
| Energy Sphere | Ordinary Middleland targets | Ordinary | Melee shove only | Fight-zone structures shout and do not pay |
| Fight zones | Book or ticket | Arena clock dumps you about **2** min before the window ends | Ordinary | Hire scrolls refuse. Expired **ArenaTicket** is still spent |

Level floors and enemy-town minutes do **not** turn off because a war is on ([forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall)).

## Crusade

Hunter-pull on Middleland and the other civilian hunt maps **stops** while Crusade is on. Heldenian does **not** copy that lift ([faction participation](https://github.com/play-helbreath/play-helbreath/wiki/Events--Faction); [hostility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hostility)).

A guild teleport while already on `middleland` is refused. Duty **0** is not a legal guild jump.

Locked-map time can send a door or target back onto the locked map ([map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-restrictions)).

Logout does not cancel a stay timer. Death delays a forced pull until you stand.

## Heldenian

Until the fight starts, and again in the **5** minute safe window:

- swings do **0**
- a long list of spells is refused
- the top bar prints **Magic casting is forbidden until real battle.**

Splash / spot magic damage on a Heldenian map stays skipped **even after** the fight starts.

A Heldenian map while the event is on eats an ancient slate with no buff ([slates](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Slate)).

**SummonScroll** only creates the walker if the fight is on. The safe window refuses it. Booked arenas refuse it too ([Heldenian summon scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-scrolls)).

Death on these maps during Heldenian or City War skips the usual drop penalty.

## Apocalypse

Standing on an `ApocalypseMap` while the mode is **off** dumps you to town. Start on Infernia or Procella dumps you with **You are recalled by force, because the Apocalypse is started.** For dests, see [Apocalypse forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-recall).

`icebound` still has its level-**20** floor. It is not an `ApocalypseMap`.

## What still works

| Action | Note |
| --- | --- |
| Civic shops and banks | Street NPC locations stay |
| William teleports in city hall | Crusade duty picker is extra, not a lock |
| Ordinary logout | The count does not stop a pull already ticking |
| Party | No extra event refuse |
