# Apocalypse realms

Apocalypse is the scheduled otherworld route. The player-order journey is [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse). The notices and wipe rules are [Events and Wars](https://github.com/play-helbreath/play-helbreath/wiki/Events--README#apocalypse). For when it turns on, see [event schedules](https://github.com/play-helbreath/play-helbreath/wiki/Events--Schedules). For wipe floors and later gates, see [event map transformations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Transformations). For who may walk in, see [event eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Eligibility). This page is the ground: seven maps on the Apocalypse game server family.

Index: [Apocalypse](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps#apocalypse). Event routing: [event realms](https://github.com/play-helbreath/play-helbreath/wiki/World--Event-realms#apocalypse). Icebound’s ordinary field is [Icebound](https://github.com/play-helbreath/play-helbreath/wiki/World--Icebound).

Crusade and Apocalypse do not run at the same time.

## Why you come here

Walk the otherworld. Clear Infernia so a gate opens. Reach Abaddon. Killing Abaddon is announced to the game server ([event objectives](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Event-objectives)).

## How you enter

Walking an **open gate** tile is the intended start. On this Helbreath set **no** map ships a type-1 gate (the Icebound portal that would open toward `druncncity`). [Icebound](https://github.com/play-helbreath/play-helbreath/wiki/World--Icebound) still has only the Middleland door.

What the game **does** do:

| How | Result |
| --- | --- |
| Login or re-init on an Apocalypse map while the mode is on | Dump onto `druncncity` **(108, 129)** (admins exempt) |
| Mode start on Infernia or Procella | **You are recalled by force, because the Apocalypse is started.** Those three maps wipe and close ordinary refill |
| GM / later target | Can place you on a named floor |

Once you stand on `druncncity`, the painted route below is complete. Each otherworld floor has its own late tileset; `procella` stays a classic field ([map visuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-visuals)).

Destinations listed as **−1, −1** land on that map’s start tile ([map transitions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Map-transitions)).

## The route

```
druncncity ──► inferniaA ◄──► inferniaB
│ │
└── wipe ──► maze ──► procella ── wipe ──► abaddon
```

Procella also has a painted door **back** to `inferniaB`.

| Map | Painted door | Event gate (after a wipe) |
| --- | --- | --- |
| `druncncity` | **33–36, 82–84** → `inferniaA`; **147–150, 62–64** → `inferniaB` | — |
| `inferniaA` | **119, 29** → `inferniaB` | **(115, 105)** → `maze` |
| `inferniaB` | **31, 28** → `inferniaA` | **(39, 119)** → `maze` |
| `maze` | **38, 164** → `procella` | — |
| `procella` | **119, 29** → `inferniaB` | **59–60, 196–197** → `abaddon` |
| `abaddon` | None | — |

A type-2 wipe map opens its gate when the last live body is gone ([opening Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gates); [Apocalypse spawning](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-spawning)).

## Druncnian City (`druncncity`)

For the player journey, see [Druncnian City](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-druncncity).

First otherworld street. Start **(108, 129)**. No-attack pad **104,125–112,133**. the creature population cap **100**. Random band **18**: rare Hellclaw, then Claw-Turtle, Nizie, Giant-Crayfish, Stalker, Giant-Frog. Two Hellclaw boxes. Two other boxes use a type the game maps to **Orc**.

Recall works here.

## Infernia (`inferniaA` / `inferniaB`)

For the player journey, see [Infernia](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-infernia).

Town labels are spelled `interniaA` / `interniaB`. Starts: A **(34, 28)**, B **(117, 28)**. Both files write pad **30–38, 24–32**. That covers A’s start and B’s door to A, not B’s start. the creature population cap **400**.

Pinned names include Zombie, Cyclops, Fire-Wyvern, Liche, Claw-Turtle, Demon, and Centaurus. Mode start force-recalls anyone already standing here.

## Maze (`maze`)

For the player journey, see [Maze](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-maze).

Start **(102, 30)**. No-attack **98,26–106,34**. the creature population cap **100**. Random band **19**: Centaurus, Minotaurs, Gagoyle, Tentocle, Dark-Elf, Beholder. Pinned Gagoyle, Giant-Crayfish, Giant-Plant.

Recall: **You can not recall in this map.** The scroll or mana is still spent ([recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall)).

## Procella (`procella`)

For the player journey, see [Procella](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-procella).

Start **(133, 23)**. No-attack **30,24–38,32** (not the start). the creature population cap **700**. Pinned Stalker, Abaddon, Tentocle, Cannibal-Plant, Giant-Crayfish, Giant-Plant, Giant-Lizard. Two [Abaddon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-bosses) boxes live here (the kill line fires for **any** Abaddon). Same Recall refuse. Mode start force-recalls.

## Abaddon (`abaddon`)

For the player journey, see [Abaddon](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-abaddon).

Start **(168, 170)**. No-attack **164,166–172,174**. the creature population cap **200**. No painted exit. Same Recall refuse. Fixed day. Thunder can strike the whole floor while the event is on ([Thunder floor](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-thunder)).

Pinned Tigerworm, Hellclaw, Barlog, Centaurus, Claw-Turtle, Fire-Wyvern, Giant-Plant. After a wipe, one extra body can be stamped as the map’s marked boss (type **71**, Centaurus box **79,76–136,107**). That mark is not the catalogue Abaddon name ([event creatures](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-event)).

Leave by the event pull, a later target, or dying out. Apocalypse **off** while you still stand on an Apocalypse map is a silent home ([closing Apocalypse gates](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-gate-close); [Apocalypse forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Events--Apocalypse-recall)).

## Shared rules

| Rule | What you see |
| --- | --- |
| Mode start on Infernia / Procella | Force home, then those maps wipe |
| Login on an Apocalypse map (mode on) | `druncncity` |
| `maze` / `procella` / `abaddon` Recall | **You can not recall in this map.** |
| Bags | Ordinary field / event drops |
| Icebound | Ordinary Middleland walk. Not this gate chain in the game |
