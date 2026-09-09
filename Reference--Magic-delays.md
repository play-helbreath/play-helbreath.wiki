# Magic delays

Spell use has separate casting, targeting, and cooldown stages. For the teaching pose, see [casting delay](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Casting-delay). For cancel, see [casting interruption](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Casting-interruption). For the world clock, see [simulation cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Simulation-cadence). For a swing wait, see [attack cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attack-cadence).

Catalogue **Last** is how long the **outcome** stays. That is not this page.

## Units

| Field | Unit | Meaning |
| --- | --- | --- |
| Cast pose | **16 × 88** ms | Local lock. **1,408** ms (~**1.4** s) |
| Catalogue **Delay** | Seconds | Recast lock after a land. Ordinary names are **0** |
| Catalogue **Last** | Seconds | Outcome life. Not a cast wait |
| Target wait | Until click or cancel | No timeout |

Circle One and Circle Ten use the **same** pose. There is no shorter **Magic-Missile** motion.

## The four waits

| Wait | When it starts | Earliest next |
| --- | --- | --- |
| **Pose** | F7 name is accepted | After **1,408** ms. No walk, swing, or second spell until the motion confirms |
| **Target** | Pose confirm | Next world click is the target. **Esc** / right-click: **Canceled**. You **may** walk |
| **Resolve** | The target is accepted | Catalogue **Delay 0**: at once |
| **Recast** | A land that lists Delay **N** | **N** seconds on the caster |

**Resurrection** is the only ordinary name with Delay **600** (**10** min). It shares the special-ability timer. Details: [resurrection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resurrection).

In-flight motions still use the shared **5** / **6** cap ([action cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Action-cadence)).

## What is not a delay

| Event | Result |
| --- | --- |
| [Inhibition-Casting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) | A new pick never starts |
| Skill lock | **Can't cast while using a skill.** |
| Missed success roll | Fail. **0** mana. The pose already played |
| Hit during the pose | You can be injured. A **sent** target is not rewound |
| [Invisibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) | Drops when the pose is accepted, before the target |

Safe-attack raises **mana**, not this wait.
