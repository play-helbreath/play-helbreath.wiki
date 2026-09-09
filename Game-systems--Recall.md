# Recall

**Recall** is the movement-family name ([spell families](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-families)). It is voluntary return travel. You send yourself to a home map. You do not pick a target from a list. [Charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport) is the paid hall jump. A timer or map rule that sends you home without a click is [forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall).

How to open the spell book is [cast magic](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#cast-magic). How to double-click a bag icon is [use an item](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item). This page is the **Recall** spell and the scroll: how you learn it, how the target works, where you land, and what cancels it.

## How you learn it

**Recall** is Circle Two. [Intelligence](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Intelligence) **20**. Tower Gold **120**. Any character may study it ([spell study requirements](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-study-requirements)). Gandlf or a later manual still consumes Gold or the page ([learning magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Learning-magic)).

## How to start it

| Source | How | What it spends |
| --- | --- | --- |
| **Recall** (Circle 2) | Attack mode, a wand or empty hands with no shield, **F7**, click **your** tile | **15** Mana Point |
| **RecallScroll** ([scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Scrolls)) | **F6**, double-click the icon | The scroll |

The spell must hit the tile you are standing on ([self-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Self-target-magic)). Clicking anyone else, or empty ground next to you, is not a recall. Helbreath spend the mana and leave you there.

The scroll does not need a target click. Helbreath will not send it for **10** seconds after you take a hit: **Item RecallScroll: Scrolls cannot be used until 10 seconds after taking damage.**.

The spell uses the ordinary [cast pose](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Casting-delay) (about **1.4** s). Catalogue **Delay** is **0**. **Esc** or a right-click before the target is sent prints **Canceled** ([casting interruption](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Casting-interruption)). A Helbreath success-dice miss spends **no** mana and never jumps ([mana costs](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mana-costs), [magic in combat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Magic-in-combat)).

Either source cancels invisibility when it fires.

## Where you land

Side and level pick the target map.

| Who you are | Level | Target map |
| --- | --- | --- |
| Traveler (no city) | any | `default` |
| Aresden | **80** or below | Aresden Farm (`arefarm`) |
| Aresden | **81** or above | Aresden (`aresden`) |
| Elvine | **80** or below | Elvine Farm (`elvfarm`) |
| Elvine | **81** or above | Elvine (`elvine`) |

Level **80** still uses the farm. Names follow the [map index](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps). [Affiliation](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#affiliation) is how a traveler becomes a citizen.

| Target map | Tile |
| --- | --- |
| `default` | **134, 37** |
| `arefarm` | **50, 95** |
| `aresden` | **140, 49** |
| `elvfarm` | **124, 151** |
| `elvine` | **158, 57** |

If that target map is not on this game server, the jump is a [server change](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Server-changes). Same-game server Helbreath reloads the playfield — [same-game server travel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Same-shard-travel).

A Helbreath trade in progress is cancelled when the jump actually starts.

## What stops it

| Situation | What you see |
| --- | --- |
| Dead | No jump. |
| Not learned / hands not free / not enough mana | The spell never starts |
| Target is not your own tile | Mana drops; you stay |
| Enemy town (Aresden citizen on an `elvine…` map, or Elvine on an `aresden…` map) | Silent stay. Mana or the scroll is already gone |
| Apocalypse on a no-recall map (`abaddon`, `maze`, `procella`) | **You can not recall in this map.** Helbreath still spends the scroll or the mana ([event map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Events--Restrictions)) |
| Map combat is turned off | The spell is refused; the scroll still works |

Enemy-town is the **city** location name, not the farm. You can recall from the other city’s farm.

Crusade (and similar) **locked-map** time can dump a successful recall onto the locked map instead of home. Event pages own that override.

You cannot recall while dead. Forced home from a timer or a map cap is [forced recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Forced-recall).
