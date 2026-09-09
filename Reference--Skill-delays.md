# Skill delays

Skills use different timings: Fishing waits after targeting the water, production windows spend four seconds processing a mix, and Mining and Farming follow ordinary attack timing. Mastery does not shorten these waits.

See [skill execution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-execution) for controls, [simulation cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Simulation-cadence) for recurring checks, and [magic delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Magic-delays) for spells.

## Units

Times below are in seconds or milliseconds; **1 second = 1,000 milliseconds**. A skill’s success roll is separate from its waiting time.

<a id="stock-value2"></a>

## Skill timings

| Skill or activity | Wait |
| --- | --- |
| Fishing with a FishingRod | **6 seconds** after selecting the target |
| Mining with a PickAxe | [Attack cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attack-cadence) |
| Planting a seed | Immediate |
| Farming with a Hoe | Attack cadence |
| Alchemy | **4 seconds** after **Try Now!** |
| Manufacturing | **4 seconds** after **Manufacture** |
| Crafting | The window waits **4 seconds**; successful recipe production is unavailable during ordinary play |
| Pretend-Corpse | No timed cooldown; a successful pose remains until canceled |

## The four waits

| Stage | What happens |
| --- | --- |
| Fishing target accepted | **You are using a skill...** appears; wait six seconds for the attempt |
| Selecting an F8 skill | The attempt starts immediately, subject to that skill’s requirements |
| Processing a production recipe | Wait four seconds for the result |
| Pretend-Corpse active | Stand up to end the pose |

You cannot start a second skill or cast while a skill is in use. Attempting to cast produces **Can't cast while using a skill.** A failed attempt has no extra cooldown after its active wait ends.

<a id="type-8-target-fishing"></a>

## Fishing

The rod loses **1** endurance when the target is accepted. If this spends its last point, the attempt does not begin. See [Fishing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fishing).

After six seconds, ordinary water uses a **1–105** roll against Fishing mastery. Even **100** mastery can miss. Failure clears the active attempt and grants no [SSN](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ssn).

A placed fish within **2 tiles** opens the [event-fishing](https://github.com/play-helbreath/play-helbreath/wiki/Events--Event-fish) chance window instead. Its changing chance bar is separate from the initial waiting time.

## Dialog mix

Alchemy, Manufacturing, and Crafting windows process the attempt for **4 seconds**, displaying **Creating...** or **Please wait until manufacture finishes.**

Read the recipe requirements before starting: [Alchemy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Alchemy), [Manufacturing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Manufacturing), and [Crafting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Crafting).

## What is not a delay

A non-water target, zero Fishing mastery, or a rod already in use causes an immediate refusal. No six-second attempt begins. Mining and hoe strikes use their attack animations; planting a seed is immediate.

Walking, taking a hit, or dying interrupts an active skill. Event fishing reports **canceled** when its attempt ends this way.
