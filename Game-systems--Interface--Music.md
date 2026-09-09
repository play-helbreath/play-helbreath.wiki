# Music

This is **when a track plays**. For which file a map picks, see [map music](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-music). **F12** On / Off and the volume slider sit on the [system menu](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--System-menu). For rain loops, see [ambient audio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Ambient-audio).

## What you are looking at

Music is one looping `.wav` under `music\`. There is **no** menu track. Login, create, and the goodbye are silent.

The world starts a track when you land. The same file is **not** restarted. A different file stops the old loop and starts the new one.

| Track | When you hear it |
| --- | --- |
| `aresden.wav` | Map name starts `aresden` |
| `elvine.wav` | Map name starts `elvine` |
| `dungeon.wav` | `dglv…`, `middled1…`, `maze` |
| `middleland.wav` | `middleland`, `inferniaA`, `inferniaB` |
| `druncncity.wav` | `druncncity` |
| `abaddon.wav` | `abaddon` |
| `MainTm.wav` | Everything else (halls, farms, Icebound, Heldenian, …) |
| `Carol.wav` | December night **and** snow (status **4–6**). Replaces the table |

For the full map list, see [map music](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-music). `arefarm` is not Aresden music. `2ndmiddle` is not Middleland music.

There is **no** Crusade or Heldenian BGM. Those maps use **MainTm** (or the carol if it is snowing on a map that weathers).

## What starts and stops it

| Event | Music |
| --- | --- |
| Land in the world / change map | Re-pick. Same file keeps playing |
| **Music** On | **Music On.** Starts the current pick |
| **Music** Off | **Music Off.** Stops at once |
| Snow starts (status **4–6**) | Re-pick. This is how `Carol.wav` can swap in |
| Rain starts | Does **not** change the track |
| **Sound** Off | Stops rain noise. Does **not** stop BGM |
| Connection lost / quit | Stops |
| No audio device | The Music row is **disabled**. Nothing plays |

Volume is the F12 **Music Volume** marker (**0–100**, default **100**). It applies to the next start and the current loop.

A hall that never weathers cannot keep the carol after you step inside. Icebound always snows, so December night there is the carol.

## Silence

| You hear nothing | Why |
| --- | --- |
| Before Connect | No BGM on menus |
| Music Off | You turned it off |
| Missing `music\` file | That cue is skipped. The client does not fall back to MainTm at play time |
| Same file after a door | Not silence. The old loop is still running |

Turning Music Off and On restarts the current pick from the beginning.
