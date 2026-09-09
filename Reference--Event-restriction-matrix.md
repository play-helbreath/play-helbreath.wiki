# Event restriction matrix

Events add restrictions to ordinary map rules, including entry, travel, fighting, and item use.

Level floors and enemy-town minutes do **not** turn off because a war is on.

## Mode × rule

| Mode | Enter / target | Recall | Combat / magic | Items / other |
| --- | --- | --- | --- | --- |
| **Off** (ordinary) | Map class only | Map class only | [Hostility matrix](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hostility-matrix) | Ordinary |
| Crusade | Locked-map targets can dump you back. Civilian teleports **work** | Enemy-town stay still runs. Travelers in a capital dump fast | Other-city targets work even for civilians. Hunter-pull **stops** | Guild create / disband swallowed. Opposite-city `@` / `^` muted |
| Heldenian | Hunters: empty Gail list. Closed fight: no player target | Ordinary Recall still works on these files | Prep and **5** min safe: melee **0**, many spells refused | Slate eaten, no buff. Hire scrolls need the fight on. Death skips the usual drop |
| Apocalypse | No city gate. Login on an `ApocalypseMap` dumps `druncncity` | **You can not recall in this map.** on Maze / Procella / Abaddon. Mana or the scroll is still spent | Ordinary. Wipe start dumps Infernia / Procella | `icebound` is **not** an ApocalypseMap |
| City War | Same Heldenian targets | `GodH` can dump you at once | Hunters still cannot injure a player while Crusade is off | No live `gate-n` in the game |
| Occupy Flag | Ordinary Middleland targets | Ordinary | Ordinary | **You can't place flags here!** on a bad tile |
| Energy Sphere | Ordinary Middleland targets | Ordinary | Melee shove only | Fight-zone structures shout and do not pay |
| Fight zones | Book or ticket | Clock dumps you ~**2** min before the window ends | Ordinary | Hire scrolls refuse. Expired **ArenaTicket** is still spent |

**Magic casting is forbidden until real battle.** is the Heldenian prep / safe bar.

Splash / spot magic on a Heldenian map stays skipped **even after** the fight starts.

## Precedence

First match that is **on**:

1. Heldenian closed target refuse (those three maps).
2. Crusade civilian-target lift and hunter-pull stop.
3. Apocalypse no-recall and wipe dump.
4. Fight-zone / jail / enemy-town clocks from the map class.
5. Ordinary hostility and map dumps.

Heldenian does **not** copy the Crusade hunter-pull lift.

Logout does not cancel a stay timer. Death delays a forced pull until you stand.

Party has no extra event refuse. Civic shops and banks stay open.

## What still works

| Action | Note |
| --- | --- |
| Home shops and Howard | Street NPC locations stay |
| William teleports | Crusade duty picker is extra, not a lock |
| Ordinary logout | Does not stop a pull already ticking |
| Same-side party | No extra event refuse |

## Related reading

[event map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Events--Restrictions) · [map restriction matrix](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Map-restriction-matrix) · [event eligibility](https://github.com/play-helbreath/play-helbreath/wiki/Events--Eligibility)
