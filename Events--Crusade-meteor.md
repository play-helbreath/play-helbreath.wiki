# Crusade meteor warning and strike

This is the **incoming hit**. For who fires, see [Crusade Grand Magic](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-grand-magic). For hall shields, see [Crusade structures](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-structures). The leftover box sits on Grand Magic. For who wins, see [Crusade victory](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-victory). For the shared shout kind, see [event announcements](https://github.com/play-helbreath/play-helbreath/wiki/Events--Announcements).

## The warning

About **5** s before the hit, everyone online gets a top bar. Exact map name `aresden` / `elvine` gets the long **Evacuate!** line. Farm copies and other maps get the short “was activated” line.

| Who fired | You stand on | Top bar |
| --- | --- | --- |
| Aresden | `elvine` | **Aresden's Grand magic generator was activated. Soon the magic bombing starts. Evacuate!** |
| Aresden | anywhere else | **Aresden's Grand Magic generator was activated.** |
| Elvine | `aresden` | **Elvine's Grand magic generator was activated. Soon the magic bombing starts. Evacuate!** |
| Elvine | anywhere else | **Elvine's Grand Magic generator was activated.** |

Keep those capital-G differences. They are the file.

## The hit

Only clients on the struck capital see **Meteor Strike** and the falling-sky art.

The four strike halls are judged at once. Each looks in **21×21** for ESG:

| ESG in the window | That hall |
| --- | --- |
| **2** or more | No loss |
| **1** | **−1** HP |
| **0** | **−2** HP |

A hall that hits **0** stops. A hall that loses HP and still stands can plant `fire2` for about **50** minutes ([event map transformations](https://github.com/play-helbreath/play-helbreath/wiki/Events--Transformations)).

Then two player pulses, at about **1** s and **4** s. The result box waits about **6** s ([Crusade Grand Magic](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-grand-magic)).

If no hall still has HP, there is no hit art and no pulse. The 6 s judge still runs.

## Player pulses

Only citizens on that capital map. Travelers are skipped.

Each pulse is **1d(level) + level**, then cap **255**. **Protection-From-Magic** halves it ([protection effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects)).

A death counts as a casualty on the result box. Hold and paralyze drop. Two pulses can hit the same body twice.

## How to step aside

| Move | What it saves |
| --- | --- |
| Leave `aresden` / `elvine` before the **5** s | Your body. Halls still take the hit |
| Keep **2** ESG at a hall | That hall’s HP |
| Target the enemy GMG **before** it fires | The **next** strike, not one already armed |
| Be a traveler on the capital | Your HP. Halls still take the hit |

You cannot click the sky away. Recall and ordinary spells do not cancel an armed strike.
