# Weapon speeds

Weapon Speed controls the length of an attack animation. Strength reduces a weapon's listed Speed to its effective Speed; lower values produce faster attacks. See [weapon combat properties](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Weapon-combat-properties) for the shop display and [attack cadence](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attack-cadence) for attack timing.

`÷` is integer divide (floor). Empty hands have **no** card. Their effective speed is **0**.

## Listed Speed

Each weapon has a listed Speed, shown in the **Spd** column of these comparisons:

- [weapons](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Weapons) (**110** names)
- [bows](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Bows) (**6** names)
- [wands](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Wands) (**17** names)

A pickaxe is a tool, not this table.

The shop prints **Speed(Min.~Max.)**:

| Listed | Printed band |
| ---: | --- |
| **0** | `0(10~10)` (hard-coded, not the wear floor) |
| **1+** | `listed (weight÷100 ~ listed×13)` |

**Min** is the Strength to wear the piece (weight ÷ 100). **Max** is the Strength that would take the effective speed to **0**.

## Live Speed

On wear (right-hand or two-hand):

**live = listed − ((STR + Angel STR) ÷ 13)**

An **Agile** prefix lowers the item's listed Speed by **1**, to a minimum of **0**. The equip formula then uses that reduced value.

Hammers use the ordinary effective-speed floor; they do not receive a special floor of **1**.

## Pose stretch

The player attack pose is **not** a flat 0.6 seconds.

Each attack or dash frame waits

**78 + (live × 12)** ms

**Frozen** then adds a quarter of the **base** 78 ms to that wait. Walk and run do not use this speed value.

Ordinary swing: **eight** frames (max frame **7**). A mastery-**100** dash uses the longer attack-move pose at the same per-frame wait.

| Live | ms / frame | Eight-frame swing |
| ---: | ---: | ---: |
| **0** (fists, Dagger) | **78** | **624** ms |
| **5** | **138** | **1,104** ms |
| **12** | **222** | **1,776** ms |
| **15** | **258** | **2,064** ms |

The world still refuses two hits closer than **100** ms. A live-**0** pose already sits above that floor.

## Worked cases

| Piece | Listed | STR + Angel | Live | Eight-frame wait |
| --- | ---: | ---: | ---: | ---: |
| `Dagger` | **0** | 14 | **0** | **624** ms |
| `Dagger` + Agile | **0** | 14 | **0** | **624** ms |
| `BastadSword` | **6** | 14 | **5** | **1,104** ms |
| `BastadSword` | **6** | 78 | **0** | **624** ms |
| `BattleAxe` | **13** | 14 | **12** | **1,776** ms |
| `BarbarianHammer` | **15** | 0 | **15** | **2,064** ms |
| `ShortBow` | **4** | 26 | **2** | **816** ms |

STR **13 / 26 / 39…** is one more point off.
