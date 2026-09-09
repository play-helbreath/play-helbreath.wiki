# Guard protection

A **Guard** is the town’s hunter. Talk is [guard dialogue](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guard-dialogue). Whom they treat as a target is [creature relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-relationships). This page is when they intervene, chase, and stop.

The catalogue names are **Guard-Aresden**, **Guard-Elvine**, and **Guard-Neutral**. The query title is still **Guard**. Street boxes are [map NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-npcs).

## What they watch

Street guards use search **8** (a **17×17** square) and stop walking at reach **5**. The look and the walk are [creature aggro](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-aggro) and [creature chase](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-chase).

| Name | Idle hunt |
| --- | --- |
| **Guard-Aresden** | Elvine citizens, and **Criminals** (including Aresden PKs) |
| **Guard-Elvine** | Aresden citizens, and **Criminals** |
| **Guard-Neutral** | Nobody. The farm-exit structures do not start a fight |

Every Guard skips a **traveler**, a GM, an invisible target it cannot pierce, and a Pretend-Corpse. A same-city innocent is skipped — until that innocent **hits** the Guard. City guards are the one same-side exception: they turn on the ally who landed on them.

Catching a **Criminal** is not itself a crime ([criminal actions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Criminal-actions)).

## What you see

There is no spoken “halt” line. The cues are the plate and the body.

| Cue | Meaning |
| --- | --- |
| **(Friendly)** green | Same-city Guard, and you are innocent |
| **(Enemy)** red | Other-city Guard, or you already show **Criminal** |
| **Criminal of Aresden,** / **Elvine,** / **Criminal,** | You are a target for that city’s Guard |
| A new Guard on your tile | A town crime just summoned one |

F5 writes **Criminal (N)**. The PK lines after a kill are [PK penalties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties).

## Street intervention

An Elvine citizen who walks into Aresden’s **17×17** look is taken at once. There is no grey warning step. The Guard faces, closes to reach **5**, and swings ([creature attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-attack)).

A traveler can walk those streets. Street Guards do not pick travelers.

[Safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack) does not stop **their** swing. It only stops **your** click from becoming a crime.

## Crime spawn

A killing land, poison, or damage field on a protected player can marker a Guard on the attacker. Crusade turns that scoring **off**.

| You stand on | Name that appears |
| --- | --- |
| `aresden` | **Guard-Aresden** |
| `elvine` | **Guard-Elvine** |
| `default` | **Guard-Neutral** |
| Any other map | None |

The body is created on **your** tile and locked onto you. A spawned **Guard-Neutral** will fight. That is not the idle farm-exit marker.

A town field summons **one** Guard even if nobody died. If the map cannot name another NPC, nothing appears.

## Pursuit

Helbreath has no home leash. A street Guard keeps your **current** tile until the target is gone or the usual hunt clock fires (about **20** ticks, unless it is locked).

A crime-spawned Guard is locked. It does not drop you from that clock. It stops when you leave the map, die, recall, or go invisible (unless it pierces).

## Disengagement

| Guard | Stops when |
| --- | --- |
| Street, not locked | Target gone, about **20** hunt ticks, or it [flees](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-flee) |
| Crime-spawn, locked | Target gone (leave, death, recall, invisibility) |
| Guard-Neutral marker | It never started |

Killing the Guard ends that body. A street NPC location can refill later ([spawn generators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spawn-generators)). A crime spawn does not refill from a generator row.
