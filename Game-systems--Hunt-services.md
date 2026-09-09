# Hunt services

A **hunt** is William’s monster-conquering mission. **Talk** hands you the name and the count. How that Talk opens, refuses, pays, or cancels is [quest services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-services). This page is the hunt itself: what ticks **Rest Monster**, when the card says you accomplished it, and what does not count. The shared kill checks are also [monster-hunt objectives](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-monster-hunt).

It is not civilian / hunter play mode ([city hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall)). It is not an observe mission or a Crusade one-shot jump.

## How you get one

**Talk** to William in your city’s hall ([quest discovery](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-discovery)). When the offer is a hunt it prints **Objective: slay N Name**, then **Map: …** (or **Location: Anywhere**), then **Contribution:NPoints**.

**Accept** writes the hunt ([accept a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept)). **Decline** leaves you with none. You may hold only **one** mission.

Everyday hunts depend on citizenship and level and are offered by William. For the ID list, see [quests](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Quests). A first Aresden row is **20 Cat** on `arefarm` (level **11–20**). Elvine’s pair is **20 Cat** on `elvfarm`. Later rows name Slime, Giant-Ant, Amphis, and other farm or hunt-zone bodies. Helbreath picks one matching row at random.

## The Quest card

On F5, the **Quest** lane opens the card ([track a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-track)).

| Line | Meaning |
| --- | --- |
| **You are on a monster conquering quest.** | The hunt is still open |
| **You accomplished the monster conquering quest.** | The count is done. Talk to William |
| **Rest Monster: N** | How many named kills are still needed |
| **Client: Cityhall Officer** | William is the giver |
| **Objective: slay N Name** | The body and the original count |
| **Map: …** | Only that map counts |
| **Contribution: N** | What the turn-in will add |

**Rest Monster** starts at the slay count and falls on each legal kill. **0** is finished.

A cancelled hunt replaces the card with **Your quest has been cancelled.**

The remain number is saved with the character. Log out and it is still there.

## What ticks Rest Monster

The **killing blow** must be yours, the target must be the named NPC type, and you must be on the hunt's required map. The world then subtracts **1** and refreshes the card.

A land that does not kill does not tick. A party member’s kill does not tick your remain, even when you share [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience). A [summon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-summons) or other NPC landing the last blow does not tick.

The named map is checked when you Accept and again when you change map. Accepting in the hall does **not** start the count. Walk to the listed farm or zone first.

The game’s hunt rows all name a map. None use **Location: Anywhere**.

## What does not count

| Event | Remain |
| --- | --- |
| Wrong name (a Slime on a Cat hunt) | Unchanged |
| Right name, wrong map | Unchanged |
| A [summoned](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-summons) copy of the name | Unchanged. |
| A no-reward map (**fightzone1–9**, **bisle**) | Unchanged in the game. The killing-blow block never runs. |
| You already accomplished the hunt | Helbreath can still subtract. Talk and pay before you care |

## Finished

When remain hits **0**, the event list prints **Congratulations! You completed your quest!** The card switches to **You accomplished the monster conquering quest.**

Talk to William ([complete a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-complete)). Helbreath pays the hunt’s experience (or item) prize and the contribution, then clears the card. A full bag keeps the hunt. Cancel is [cancel a quest](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-cancel).


**Aresden Farm Cat hunt:** Cat is not confirmed to appear on Aresden Farm, so completion of that particular hunt is unconfirmed. Killing Cats in Aresden city does not count toward a farm mission. Decline or cancel that offer and request another available hunt, such as Slime or Giant-Ant.
