# Magic effects

This is how a **spell looks** on the playfield. For the target click, see [targeted magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Targeted-magic). For the figure, see [combat poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Combat-poses). For what the name **does**, see [spell effects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-effects).

For rain and snow, see [weather effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Weather-effects). For auras on a body, see [aura effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Aura-effects). This page is the lights.

## What you are looking at

| Family | What you see | Trigger | Ends |
| --- | --- | --- | --- |
| Cast float | **SpellName!** over the caster. For letters, see [fonts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Fonts) | Pose accepted | About a second |
| One-shot flash | Burst on a target tile or body | Target lands | A few frames |
| Flying bolt | A sprite travels from the caster toward the target | Some fire / arrow / missile names | On impact |
| Line bolt | A plus that walks toward the target | **Lightning-Bolt**, **Blizzard**, shock-wave names | Target reached |
| Splash | The same burst on a target box | **Energy-Bolt**, **Fire-Ball**, mass names | One-shot |
| Ground fire | Fire tiles. Walkable | **Fire-Field**, **Fire-Wall**, leftover **Fire-Bow** | Timer. Rain can shorten fire |
| Poison puff | Begin, loop, then end | **Poison-Cloud**, **Cloud-Kill** | **30** s |
| Spikes | Spike tiles. Walkable | **Spike-Field** | **30** s |
| Ice storm | One storm sprite | **Ice-Storm** | **30** s |

A low Helbreath detail setting skips some one-shot bursts. Lasting tiles still plant.

Only tiles in your [visibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Visibility) window draw.

## Lasting tiles

One object per tile. A second plant on that square is skipped. The rest of the field or wall still land.

| Shape | Names |
| --- | --- |
| Target square | Fire-Field, Poison-Cloud (**3 × 3**); Spike-Field, Cloud-Kill (**5 × 5**) |
| Cross line | Fire-Wall (**five** fire tiles) |
| One tile | Ice-Storm. The tick box is **5 × 5** around it |

The tiles stay [walkable](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Walkability). When the timer ends, the sprites vanish. There is no extra event-list line.

For shared object rules, see [dynamic magic effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dynamic-effects). For the type list, see [dynamic objects](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Dynamic-objects).

**Celebrating-Light** can still flash a target box and change nothing.

## Layering

Ground objects sit on the tile. One-shot bursts paint over that tile. The caster’s cast pose and **SpellName!** sit on the figure.

A heavy fire land can shake the view. That is not weather.
