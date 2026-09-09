# Crusade Grand Magic

This is the **automatic fire**. For the charge, see [Crusade collected mana](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-mana). For the marker, see [Crusade structures](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-structures). For the shared shout kind, see [event announcements](https://github.com/play-helbreath/play-helbreath/wiki/Events--Announcements). For what the halls do after the horn, see [event victory](https://github.com/play-helbreath/play-helbreath/wiki/Events--Victory).

For the incoming top bar and the hit, see [Crusade meteor warning and strike](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-meteor).

## You do not cast it

There is no spell click and no commander button. Help calls the hit **meteor-strike** or **Metheo-Strike**. The marker’s English name is **Grand Magic Generator**.

A Cannon Guard Tower shot is ordinary magic. It is not this fire.

## When it starts

Crusade must be on. The home GMG must still stand. City stock must sit **above 80**.

Then the world:

1. Zeros GMG stock and the city pool.
2. Tells every other game server.
3. Shows a coming top bar ([Crusade meteor warning and strike](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-meteor)).
4. Arms the enemy capital hit for about **5** s later.

You cannot cancel that armed hit by targeting the GMG. Target it **before** the charge to stop the **next** fire. Hitting the GMG only slows the charge.

## Who it aims at

| Firing GMG | Struck map |
| --- | --- |
| Aresden | `elvine` |
| Elvine | `aresden` |

Always the enemy capital’s four strike halls. Not `middleland`. Not a marked tile.

The warning can be heard outside the target capital. Damage is applied in the capital itself.

## Cost

One fire spends the whole stock and whatever city pool was left. For the drink sizes, see [Crusade collected mana](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-mana).

## What you see after

About **6** s after the hit clock, dialog **18** opens with the result. The struck city names the header:

| Struck | Header |
| --- | --- |
| `aresden` | **It's about the Elvine's magic attack** / **Aresden's damage content** |
| `elvine` | **It's about the Aresden's magic attack** / **Elvine's damage content** |

Then the counts:

| Line | Meaning |
| --- | --- |
| **Quantity of building destroyed:** | Halls that hit **0** this strike |
| **Building damaged:** | Halls that lost HP |
| **Quantity of death:** | Citizens who died in the pulses |
| **Buildings left:** | Halls still above **0** |
| **Building durability:** | The four leftover hall HP |

Travelers get the counts and a sound. Citizens also get a short flavor block: target more ESG, or target the enemy collectors.

If all four halls sit at **0**, the war ends instead of this box ([Crusade victory](https://github.com/play-helbreath/play-helbreath/wiki/Events--Crusade-victory)). Stock GMGs are not rebuilt.
