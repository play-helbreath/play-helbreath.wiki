# Attack cadence

Attack cadence is the interval between swings. Weapon speed and Frozen affect the animation time. For live Speed, see [weapon speeds](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weapon-speeds). For how the figure looks, see [combat poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Combat-poses). For how you wait as a player, see [attack cadence](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-cadence). For the world clock, see [simulation cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Simulation-cadence). For non-attack waits, see [action cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Action-cadence).

## Client pose lock

The mouse will not send another swing until the local pose ends. Clicks during the pose are ignored, not queued. Hold the button: when the pose ends, the tile under the mouse is read **again**.

Per-frame wait:

**T = 78 + (live × 12)
+ Frozen**

**Frozen** adds **19** ms to each frame. It does **not** take a quarter of the stretched frame.

| Pose | Frames until unlock | Earliest send |
| --- | ---: | --- |
| Ordinary swing (max frame **7**) | **8** | **8 × T** |
| Dash / attack-move (max frame **12**) | **13** | **13 × T** |

| Live | Frozen? | T | Ordinary | Dash |
| ---: | --- | ---: | ---: | ---: |
| **0** | No | **78** | **624** ms | **1,014** ms |
| **0** | Yes | **97** | **776** ms | **1,261** ms |
| **5** | No | **138** | **1,104** ms | **1,794** ms |
| **12** | No | **222** | **1,776** ms | **2,886** ms |

Walk and run use their own frame times (**70** / **42** ms). They do not use the effective weapon speed. A knock-back (damage-move) steals the click.

**Hold Person** / **Paralysis** refuse a dash. A standing swing can still be sent. Dead sends nothing.

## Acknowledgments and lag

Earlier actions must be acknowledged before you can continue:

| Gate | Test | On fail |
| --- | --- | --- |
| In-flight motions | **5** waiting | **Network Traffic/Lag. Please wait a moment!** |
| In-flight motions | **6** waiting | The next motion is not sent |

## Worked case

`BastadSword`, STR **14**, no Angel, not Frozen: live **5**, T **138**. Earliest next ordinary swing: **1,104** ms after the pose started.
