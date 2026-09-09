# Rating

**Rating** is the stored reputation number `character-RATING`. A new character starts at **0**. It is not [Charisma](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charisma), not [contribution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Contribution), and not PK-Count.

This Helbreath client does **not** print the number on **F5**. You see the evaluation lines. The world still stores the value.

## How it moves

| Event | Change |
| --- | ---: |
| `/rep+ Name` | **+1** on them |
| `/rep- Name` | **−1** on them |
| A credited [PK](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pk-penalties) | **−10** on you |
| You kill a [Unicorn](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-bosses) | **−5** on you |

Live `/rep` and PK clamp to **−10000** … **10000**. A file loaded outside that band is reset to **0**.

No other player menu adds Rating in the game.

## How you rate someone

Type `/rep+ Name` or `/rep- Name`. The slash list is [chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat-commands).

| Gate | Result |
| --- | --- |
| Level **15** or higher, citizen, PK-Count **0**, target online on this game server | Their Rating moves **1**. You wait before the next |
| Below level **15** | Silence |
| Traveler, or a Criminal with no wait left | **You must be a friendly citizen to evaluate other players.** |
| Still in the wait | **You can evaluate other players after N seconds.** |
| Target offline or your own name | **Player Name is not connected to the game server** |

A good rate: you see **You gave a good evaluation to Name!** They see **Another player gave you a good evaluation.** A bad rate: you see **You gave a bad evaluation to Name!** They get no target line.

The wait is **1200** ticks of the 3-second world clock (about **60** minutes). The box prints remaining seconds (`ticks × 3`). For that pulse, see [simulation cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Simulation-cadence).

## What the number does

| Use | Details |
| --- | --- |
| [Kloness](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Unique-items) weapons | Extra damage while your Rating is above **0**. A target with Rating below **0** can add a little more |
| PK penalty | The **−10** above |

It does not change city, party, guild, or plate color.
