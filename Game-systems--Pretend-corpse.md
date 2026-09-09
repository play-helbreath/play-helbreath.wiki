# Pretend-Corpse

**Pretend-Corpse** is the F8 name-click that makes you look dead on your tile. The shared lock is [skill execution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-execution). Occupancy is [tile occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Occupancy). For the two slots, see [Occupancy](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Occupancy).

## How you start

Learn the row (a **PretendCorpseManual**, or later practice). Open **F8**. Click **Pretend-Corpse**. Mastery **0** prints **You failed the ability attempt.**

A success has **no** success line. Nearby clients see the dying motion ([death poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Death-poses)). You leave the live slot and take the **dead** slot. [SSN](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ssn) rises by **1**. Invisibility ends.

[HP](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hp), [MP](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mp), and [SP](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sp) do not regenerate while you stay down ([regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Regeneration)).

## When it refuses

These print the fail line and leave you standing.

| Refuse | Why |
| --- | --- |
| Fight zone | Arenas block the pose ([fight-zone tickets](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-tickets)) |
| A corpse already on your tile | The dead slot is full |
| A live neighbor (8 squares) | Leave a ring of empty tiles |
| The **1–100** roll | Helbreath only. |

There is no cooldown after a fail ([skill delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-delays)). Click again when the ground is clear.

## What observers see

You look like a corpse. People can walk onto you. A [spell target](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Actor-target-magic) that wants a live occupant skips you. [Scan](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Scan-magic) does too.

Creatures hunting a live owner skip you. Fire, spikes, and other ground effects that already hurt a dead slot still hurt you. You can still die.

A party kill still counts you in the head-count ([experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience)).

**Tab** combat mode is refused while you are down ([combat mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode)).

## How you stand

There is no timer. You stay down until you move.

Helbreath: any walk or **stop** stands you up.

Standing puts you back in the live slot. If someone is already standing on that tile, Helbreath **drops the session**.

The skill lock clears when you stand. You can click the name again at once.
