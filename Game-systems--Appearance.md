# Base appearance

**Base appearance** is the body under the gear: sex, skin, haircut, hair tint, and underwear color. You pick it on [create](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#appearance). It is saved with the character. Equipment draws on top ([equipment presentation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-presentation)). For how the playfield stack is built, see [character sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-sprites).

## What stays on the character

| Part | Choices | Where it lives |
| --- | --- | --- |
| Sex | Male or female | The body type (male skins 1–3, female 4–6) |
| Skin | 3 tones | That body type |
| Hair style | 8 cuts | Packed with tint and underwear |
| Hair color | 16 tints | Same pack |
| Underwear | 8 cloth colors | Same pack; shows when no pants / armor hide it |

These are not attributes. They do not change Hit Point, carry, or skills. Sex-locked `(M)` / `(W)` cloth still cares which body you are.

A helmet can hide the haircut. The saved cut is still there when the helm comes off.

There is no in-game salon. After create, the only legal change is a potion.

## Change potions

Each use consumes the potion and steps that row **forward one**, then wraps. Nearby players see the new look at once. There is no chat confirm.

| Potion | What cycles |
| --- | --- |
| **HairColorPotion** | Hair tint (0…15 → 0) |
| **HairStylePotion** | Haircut (0…7 → 0) |
| **SkinColorPotion** | Skin (1…3 → 1) |
| **UnderWearPotion** | Underwear cloth (0…7 → 0) |
| **SexChangePotion** | Male ↔ female, same skin |

**SexChangePotion** does nothing to the body if chest armor, a hauberk / arms piece, or pants are on. Helbreath still drink the potion. Strip those slots first.

A failed or blocked drink does not roll a random look. Hair, skin, and underwear potions always take the next index.

How you brew the bottles is [alchemy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Alchemy). The catalogue rows are [potions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Potions). Shops can also sell some of them.
