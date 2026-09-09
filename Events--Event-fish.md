# Event fish

Event fishing is a contest for a visible fish or floating item. Cast a FishingRod near it, watch the changing success probability, and choose when to pull. The first successful player receives the catch. For ordinary casts on water, see [fishing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fishing); for fishing locations, see [map fishing](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-fishing).

## What you are doing

A **fish** or **fish-object** sprite sits on water. Target the rod near it. A chance window opens. Click the pull. The first successful pull takes the pile.

Fish appear during ordinary play whenever a fishing map has room for another one. There is no fixed event timetable.

## Player order

| Phase | What happens | What you do |
| --- | --- | --- |
| Grow | A sprite appears at a fishing spot | Walk a farm, city canal, Middleland, or Bleeding Island |
| Hook | Target the rod within **2** tiles | **Started to fish...** |
| Wait | The bar moves about every **4** s | Watch **Probability:** |
| Pull | **Attempting to Fish....** | Click the pull |
| Win | **You were successful on fishing!!!** | Pick up the pile at your feet |
| Miss | **You failed to fish...** | Target again, or wait |
| Lost | Another pull, a walk, or the timer | The window closes |

## Where sprites grow

Visible fish appear at designated fishing spots on six maps, up to these map-wide limits:

| Map | Cap |
| --- | ---: |
| `arefarm` / `elvfarm` | **14** |
| `aresden` / `elvine` | **25** |
| `middleland` | **20** |
| `bisle` | **10** |

About every **4** seconds a map under its cap may roll **1 in 4** and place a sprite near a listed point. A sprite lasts **10**, **20**, or **30** minutes, then leaves: **You can't fish anymore. The fish left!**

Other water still takes an ordinary cast. It does not grow this window ([fishing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fishing)).

## Hook and pull

You still need Fishing above **0** and a live **FishingRod**. The rod spends **1** endurance when the target is accepted.

A sprite within **2** tiles opens the window instead of dropping ordinary **Fish**. **Value: N Gold** is half the catalogue price.

The bar starts at **1**. About every **4** seconds your Fishing percent fights that sprite’s difficulty. The bar stays between **1** and **99**.

Up to **30** players can hook the same sprite. You cannot hook a second sprite while the first lock is live.

Click the pull. **1–100** against the live bar.

| Result | Line | What you get |
| --- | --- | --- |
| You win | **You were successful on fishing!!!** | Named pile at your feet. Experience equal to **difficulty d6**, plus Fishing practice based on the catch difficulty |
| You miss | **You failed to fish...** | The sprite stays. You are off the hook |
| Another player won | **The other player took first the fish. What a pity it is!** | The sprite is gone |
| You walk, or a spell breaks the lock | **You can't fish anymore because you were disturbed!** | The sprite stays |

Helbreath walking cancels this lock even if the step is refused.

## What the pile is

A fish sprite is usually one eat-type name:

**RedCarp**, **GreenCarp**, **GoldCarp**, **CrucianCarp**, **BlueSeaBream**, **RedSeaBream**, **Salmon**, **GrayMullet**.

About **1 in 9** rolls can be a rare floating-item sprite: **PowerGreenPotion**, **SuperGreenPotion**, **LongSword+2**, **Scimitar+2**, **Rapier+2**, **Flameberge+2**, **WarAxe+2**, **Ruby**, or **Diamond**. One possible rare-item result produces no catch.

Named carps and breams have **negative** catalogue prices. [Sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) still pays half the absolute price.

There is **no** city score and **no** prize Gold for winning the pull.
