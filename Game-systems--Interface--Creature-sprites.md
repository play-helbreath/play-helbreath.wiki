# Creature sprites

This is how a **non-player body** is drawn. For names, see [creatures](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Creatures) and [NPCs](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Npcs). For the whole actor list, see [creature and NPC index](https://github.com/play-helbreath/play-helbreath/wiki/World--Actors). For the player stack, see [character sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-sprites).

For walk frames, see [movement poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Movement-poses). For swing, see [combat poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Combat-poses). For death, see [death poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Death-poses). This page is the picture.

## What you are looking at

One pak body. Eight facings. There is no underwear / hair / armor stack.

The hover **name** is the inspect. It is not a second sprite. There is no sticky ring ([target indicators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Target-indicators)).

| Family | How it looks |
| --- | --- |
| Hunt creature | Full stand / walk / attack / death set. One Type can be shared by two names (`Orc` and `Orc-Mage` are both **14**) |
| Town keeper | Stand-and-face only. ShopKeeper-W, Gandlf, Howard, Tom, William, Kennedy, Gail |
| Street trader | A longer stand set. McGaffin, Perry, Devlin |
| Guard | Combat set. Three names share Type **21** |
| Neutral animal | `Cat`, `Rabbit`, `Unicorn` use hunt bodies. They do not hunt citizens |
| Dummy / Crops | Practice dummy or farm plant. Not a hunt row |
| Event structure | Towers, collectors, ManaStone, knights, tanks. Same one-body rule |
| Wyvern / gate / Abaddon | Shorter motion sets. Still eight facings |
| Summon / tamed | The same hunt body as that name |

**Size** on a catalogue row is target size for *your* weapon dice. It is not how tall the art is.

## Facing and motion

Creatures use the same eight compass points as you. A keeper that only has stand frames still turns.

A missing Type draws nothing. The name can still inspect if the world sent the body.

## Missing and special

| You see | Why |
| --- | --- |
| No body | [Invisibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects), or an unmapped Type |
| A corpse | Death pose (later). The dead slot is not the live picture |
| Two names, one picture | Shared Type. Read the hover name |

Most other bodies do. Helbreath keeps shadow in the sprite.
