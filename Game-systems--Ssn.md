# SSN

**SSN** is the hidden practice count on each [skill](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery). F8 never prints it. You only see the percent jump (or stall) when the count crosses the next threshold.

## How the count moves

The same live actions that train mastery add SSN: a landed weapon hit, a kill bonus, a successful mine / catch / farm / craft, a cast, a resisted spell, a poison tick, a successful Pretend-Corpse. Typical adds are **1**. A fish catch can add the fish’s **difficulty**. A weapon kill can add extra dice.

SSN does **not** rise if:

- Mastery on that row is **0**
- You are dead
- The skill index is invalid

A failed use does not add SSN. The count is per skill, not shared.

## When mastery ticks

Each mastery percent has a next-SSN target. After an add, if mastery is under **100** and SSN is **greater than** that target, mastery tries to rise by **1**.

- Through mastery **49 → 50**, the target is the next percent itself (going to **20** needs more than **20** SSN).
- From **50 → 51** onward the target is **(next × next) ÷ 10** (going to **51** needs more than **260**).

For the exact table, see [skill mastery progression](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-progression).

If the rise is **allowed**, SSN resets to **0** and F8 prints **Skill Name: increased by 1%.**

If the rise is **refused** (attribute or level ceiling), mastery stays and SSN is put **back** to the value before that add. Further practice keeps bouncing off the same wall until you raise the ceiling.

## Reset and drain

| Event | What happens to SSN |
| --- | --- |
| Successful +1 mastery | Set to **0** |
| Blocked +1 (ceiling) | Restored to the previous value |
| Another skill ate the **700** bag and this row fell | Set to just below the new next target (almost ready to climb again) |
| A skill manual first-learn | Mastery is written; SSN starts at **0** |

You cannot spend, bank, or see SSN. Logging out keeps it on the character file with the mastery row.

## Why this is not mastery

Mastery is the visible percent and the number that hit-ratio and recipes read. SSN is only the fill bar between two percents. Two characters at Short-Sword **20** can have very different SSN; the one closer to the target level increases first.
