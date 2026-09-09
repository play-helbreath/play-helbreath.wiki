# Fishing dialog

This is the **placed-sprite chance window**. Ordinary water **Fish** never opens it. For how a rod starts, see [fishing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fishing). For the player order, see [event fish](https://github.com/play-helbreath/play-helbreath/wiki/Events--Event-fish).

## When it opens

Target a live **FishingRod** on water within **2** tiles of a **fish** or **fish-object** sprite.

The event list prints **Started to fish...** This **263×100** box opens at **193, 241**. You can drag it.

Ordinary water still waits **You are using a skill...** and never opens this window.

A **0** Fishing row, a dead rod, or a target that is not water never reaches here.

## What the card shows

| Field | Meaning |
| --- | --- |
| Prize name | The pile you are fighting for |
| Prize picture | The same item art |
| **Value: N Gold** | Half the catalogue price |
| **Probability: N%** | Live pull chance. Updates about every **4** s. Stays **1–99** |

**Try Now!** (right) is the only control. Hover lights it.

There is no Cancel button and no second confirm.

## The pull

Click **Try Now!** The box closes at once. The event list prints **Attempting to Fish....**

| Result | Line |
| --- | --- |
| You win | **You were successful on fishing!!!** The pile lands at your feet |
| You miss | **You failed to fish...** The sprite stays |
| Another pull won | **The other player took first the fish. What a pity it is!** |
| You walk, or a lock break | **You can't fish anymore because you were disturbed!** |
| The sprite timed out | **You can't fish anymore. The fish left!** |

A walk also prints **Stopped using the skill.** and closes the box if it is still open. Helbreath walking cancels even when the step is refused.

Up to **30** players can hook the same sprite. The first successful pull takes it.
