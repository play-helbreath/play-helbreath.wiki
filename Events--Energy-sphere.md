# Energy Sphere

This is the **player order** of the pushable ball. For structures, see [map other resources](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-other-resources). For the body, see [event creatures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creature-event). For city **Contribution (N)**, see [contribution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Contribution). For how N is compared, see [event scoring](https://github.com/play-helbreath/play-helbreath/wiki/Events--Scoring). The field is [Middleland](https://github.com/play-helbreath/play-helbreath/wiki/World--Middleland).

## What you are doing

A melee land shoves **Energy-Sphere**. Drive it into your city’s portal for contribution. Drive it into the enemy’s portal and you lose contribution.

It is **not** a William quest and **not** a Crusade **ESG** generator.

Energy Sphere does not appear automatically during ordinary play. Availability of an organized sphere contest is unconfirmed.

## Player order

| Phase | What happens | What you do |
| --- | --- | --- |
| Drop | **Energy sphere was dropped in (X, Y) of middleland!** then the hint | Walk Middleland (or a fight-zone marker) |
| Push | Melee land. The ball steps away | **Tab**. Hit it. A bow does not push |
| Own portal | **Congulaturations! You brought energy sphere to portal and earned Contribution!** | Last shove onto your marker |
| Enemy portal | **You pushed energy sphere to enemy's portal! Contribution decreased by 10 points.** | Last shove onto the other marker |
| Shout | **Aresden Name: Goal in!** / **Elvine Name: Goal in!** or the enemy-portal shout | Everyone online hears it |
| Cleanup | The ball is deleted. The goal marker clears | Wait for another drop |

## When it appears

There is no ordinary automatic appearance or fixed timetable. If a server makes a sphere available, only one active sphere and goal marker can occupy the event at a time.

Creation and goal tiles:

| Map | Drop | Aresden marker | Elvine marker |
| --- | --- | --- | --- |
| `middleland` | **(161, 219)** | **(237, 182)** | **(179, 284)** |
| `fightzone5` | **(66, 37)** | **(43, 29)** | **(76, 54)** |
| `fightzone6` | **(58, 45)** | **(34, 60)** | **(80, 30)** |
| `fightzone7` | **(56, 43)** | **(41, 60)** | **(72, 27)** |
| `fightzone8` | **(59, 45)** | **(57, 30)** | **(59, 60)** |

A score is a **1**-tile square around that marker. The drop line always says **middleland**, even if the ball landed on a fight zone.

## How you play

Walk to the ball. **Tab** to attack mode. Hit it with a **melee** weapon . The ball steps away from you when hit. It does not hunt or fight back.

Anyone who can land that swing can push, including travelers.

A spell that can shove uses the same goal check. That path pays **no** experience.

## Scoring

The last player who pushed it onto a portal is the scorer.

| Portal | Your city | What Helbreath writes |
| --- | --- | --- |
| Your city’s marker on Middleland | Match | Contribution **+5**. The ball is gone |
| The other city’s marker on Middleland | Mismatch | Contribution **−10** (floor **0** on the client) |
| A fight-zone marker | Either | The same notices. Contribution does **not** move |

The live English own-goal line talks about Contribution. It does **not** pay prize Gold. A melee goal-in can stock leftover NPC experience (this row lists **3000**, then **/ 3**). During Crusade that stock is capped at **10**.

A traveler who scores on Middleland is not a city side, so the world treats the marker as an enemy portal (**−10**).

## Cleanup

Scoring removes the ball and clears the goal marker. Another sphere is not guaranteed to appear.

A server restart removes any active sphere.
