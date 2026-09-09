# Crusade contribution

This is the **war pile**. For the four numbers, see [event contribution](https://github.com/play-helbreath/play-helbreath/wiki/Events--Contribution). For the construct budget, see [Crusade construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-points). For who won, see [Crusade victory](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-victory). For how the pile becomes experience, see [Crusade rewards](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-rewards). For city **F5 Contribution**, see [contribution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Contribution).

## What it is

Stored as `character-war-contribution`. **F5** does not print it.

A top bar can show **All out war contribution +N** (or **−N**) when the notify lands. Commanders may also see **Warfare unit recall points** on the same line.

Live cap is **500000**. The later convert clamps again.

A Crusade start writes **0**, unless you are only picking leftover commander duty.

## What fills it

The killing blow. Party mates do not share. A walker you recalled pays its commander.

| Action | War add |
| --- | ---: |
| Enemy player target | That kill’s reward exp **× 5** |
| Types **1–6** leftover walkers | **100** |
| Arrow / Cannon tower target | **4000** |
| Mana Collector / Detector target | **2000** |
| ESG target | **5000** |
| GMG target | **10000** |
| Light War Beetle target | **1000** |
| God's Hand Knight / Temple Knight target | **2000** |
| God's Hand Knight Cavalry / Battle Golem target | **3000** |
| Catapult target | **1500** |
| Finish a marker with a PickAxe | **700** / **700** / **500** / **500** (AGT / CGT / collector / detector) |
| Fighter or constructor dump | Those construct points **÷ 6** to the commander |

Travelers do not take this path. A criminal killer is not paid for a player target.

For construct adds for the same targets, see [Crusade construction points](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-points). PickAxe finish does **not** add construct points.

## What zeros it

Target your city’s marker or walker: the pile goes to **0**. The old “minus twice” cut is commented out in the game.

A new Crusade registration that does not match also wipes it.

Hall HP and mana stock do not add to this pile.

## Settlement

The pile waits until Crusade is off and the next experience-stock tick sees a matching event registration ([Crusade rewards](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-rewards)).

Heldenian plants use the same file field. They do not convert this way.
