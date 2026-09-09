# Equipment restrictions

A wearable still has to pass the world’s gates. Where it sits is [equipment positions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-positions). How you drag is [equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip). This page is every shared refuse and the silent take-off.

## Lines you see first

Helbreath checks these on the client and leaves the icon in the bag:

| Gate | Line |
| --- | --- |
| Not a wearable place | **The item is not available.** |
| Current endurance **0** | **The item is exhausted. Fix it to use it.** |
| Listed weight ÷ **100** greater than Strength (+ Angel STR) | **The item is too heavy to equip, need more STR.** |
| Level below the catalogue floor, and the piece is not crafted | **Your level is too low to use it.** |
| A skill is running | **You can't use the item while using current skill.** |
| Gender **(M)** on a female body | **The item is not for male.** |
| Gender **(W)** on a male body | **The item is not for female.** |

Gender **0** is anyone. A crafted flag (the special bit on upgraded pieces) **skips the level floor**. The shop line **\*Your STR should be at least N** is the same weight ÷ 100 gate.

The server repeats weight, gender, level, endurance, and “must be equipment.” If the client skipped a check, the world just leaves the piece off. No second line.

Success prints **You equipped Dagger.**

## Taken off after it looked worn

Some gates run only on the server. The doll may flash the piece on, then:

**Item Name: equipment has been released.**

| Gate | Who it hits |
| --- | --- |
| Extra attribute floor on head, body, arms, or boots (catalogue effect **10**) | Need that much STR / DEX / VIT / INT / MAG / Charisma. Angel counts on the matching row except Vitality and Charisma |
| **StormBringer** | Intelligence (+ Angel) must be **65** or more |
| A second special-ability weapon or armor | The older special-ability piece comes off |
| Bound to someone else’s three character IDs | Comes off. **10–100** Hit Point damage. Can kill |
| Clothing while a **fightzone1** PvP event is on, if the piece is enchanted, or any necklace | You die |

Bound city cloaks and prizes stay on **you**. They skip death drops ([death drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops)). They are not a city-side equip gate: the IDs are stamped when you receive the piece.

**ResurWand(MS.10/20)** is not a refuse. Wearing it with INT and MAG over **99** and a ready special-ability clock grants Resurrection while it remains equipped ([resurrection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resurrection)).

## What is not a gate

| System | Why |
| --- | --- |
| Warrior / Mage class | There is no class check. Hero sets are looks |
| City side | Cloaks use bound IDs, not Aresden vs Elvine on equip |
| Carry Max.Load | [Carry weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight) is the bag, not wear |
| Two-hand vs shield | Occupancy, not a refuse. [Positions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-positions) |
