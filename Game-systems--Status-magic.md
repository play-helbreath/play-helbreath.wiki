# Status magic

How a status **spell** tries to hang a flag. Which names sit in this family is [spell families](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-families). For how long that flag lives, and the ON / OFF lines, see [status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects). The five shields are [protection effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Protection-effects). Poison ticks are [resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance).

## How you target

| Kind | Target |
| --- | --- |
| Hold-Person, Paralyze, Invisibility, Berserk, Mass-Berkserk, Poison, Mass-Poison, Cure, Inhibition-Casting | One [actor](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Actor-target-magic) (or you) |
| Confuse-Language, Confusion, Illusion, Mass-Confusion, Mass-Illusion, Illusion-Movement, Mass-Illusion-Movement | The target [box](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rectangle-target-magic). Same-city targets skip |
| Chill-Wind, Ice-Strike, Mass-Chill-Wind, Mass-Ice-Strike | The target box, then freeze if ice resist fails |
| Detect-Invisibility | Target **± 8** in the game ([area-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Area-target-magic)) |

Shared click and reach are [spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting). A dead target does not take a new flag. Mana can still leave.

## After the target

1. Party, civilian, traveler, and safe-attack skips ([actor-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Actor-target-magic)).
2. [Resistance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance) (protects skip this dice). Ice uses water-absorb, not Magic-Resistance.
3. If that kind is **already on**, the new name is ignored. It does **not** refresh.
4. The catalogue **Last** seconds start ([status delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Status-delays)). Nearby clients get the ON line.

**Cancellation** strips most flags. It does **not** clear poison ([status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects)).

An empty target, or a target that already has that kind, still spends mana once the target was accepted ([mana costs](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mana-costs)).
