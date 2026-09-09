# Attribute effects

Strength, Dexterity, Intelligence, Vitality, Magic, and Charisma affect different parts of your character’s abilities.

Formulas for the three maxima stay on the capacity guide. For combat rebuilds, see [derived-stat formulas](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Derived-stat-formulas). This page is the dependency list.

[Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) STR / DEX / INT / MAG is added **before** these uses. Angel does not add Vitality or Charisma.

## Shared limits

For limits, see [attribute limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attribute-limits).

| Limit | Value |
| --- | ---: |
| Floor | **10** |
| Create ceiling | **14** |
| Lifetime ceiling | **200** |
| Create total | **70** |
| Ordinary level | **+3** unspent |

Clothes can add a second floor (catalogue effects **10–15**). Fail it and the piece comes off.

## Comparative table

| System | STR | VIT | DEX | INT | MAG | CHR |
| --- | --- | --- | --- | --- | --- | --- |
| Max HP | **÷ 2** | **× 3** | — | — | — | — |
| Max MP | — | — | — | **÷ 2** | **× 2** | — |
| Max SP | **× 2** | — | — | — | — | — |
| HP regen amount | — | **1–VIT**, floor **VIT ÷ 2** | — | — | — | — |
| MP regen amount | — | — | — | — | **1–MAG** | — |
| SP regen amount | — | **+ 1–(VIT ÷ 3)** | — | — | — | — |
| Carry cap | **(STR + Angel STR + level) × 500** | — | — | — | — | — |
| Wear weight | **STR × 100** ≥ item | — | — | — | — | — |
| Catalog floor | Effect **10** | Effect **12** | Effect **11** | Effect **13** | Effect **14** | Effect **15** |
| Unarmed dice | **1–(STR ÷ 12)**, min **1** | — | — | — | — | — |
| Sword / mace bonus | **+ (STR / 5)%** | — | — | — | — | — |
| Bow extra | **1–(STR ÷ 20)** | — | — | — | — | — |
| Weapon speed | **− STR ÷ 13** | — | — | — | — | — |
| Melee absorb | — | **(1–(VIT ÷ 10)) − 1** | — | — | — | — |
| Defense ratio | — | — | **× 2** (min **1**) | — | — | — |
| Hit ratio | — | — | **DEX − 50** after **50** | — | — | — |
| ReqInt / study | — | — | — | **≥** catalogue | — | — |
| Cast success | — | — | — | **(INT − 50) ÷ 2** after **50** | — | — |
| Spell scale | — | — | — | — | **MAG ÷ 3.3%** | — |
| Magic-hit add | — | — | — | — | **MAG − 50** after **50** | — |
| Magic resist add | — | — | — | — | **MAG − 50** after **50** | — |
| Shop buy | — | — | — | — | — | **(CHR − 10) ÷ 4%** ([item prices](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-prices)) |
| Found a guild | — | — | — | — | — | **≥ 20** (and level **100**) |
| War summon points | — | — | — | — | — | **CHR × 300** (cap shown **12000** at **40**) |
| Skill ceiling | **2 × STR**: Mining, Farming, Hand-Attack, Manufacturing | **2 × VIT**: Poison-Resistance | **2 × DEX**: Fishing, Archery, melee weapons, Shield, Hammer | **2 × INT**: Alchemy, Pretend-Corpse | **2 × MAG**: Magic, Staff-Attack | — |

Level still adds **2 × level** to all three maxima. Magic-Resistance ceilings on **2 × level**, not Magic.

## What none of them do

| You might expect | Actual owner |
| --- | --- |
| Party lead | Parties have no leader |
| Rating / `/rep+` | [Rating](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Rating) |
| PK / EK / Contribution | Those counters |
| Which city you are | [Affiliation](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#affiliation) |
| Hunger | [Hunger](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hunger) |
| Walk vs run pose time | [Movement poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Movement-poses) |

Charisma does not raise HP, SP, or ReqInt. Dexterity does not raise the three gauges. Vitality does not raise carry.

## Thresholds that change a term

| Value | What unlocks |
| ---: | --- |
| STR **12 / 24 / 36…** | Next unarmed die |
| STR **13 / 26 / 39…** | Another point off live weapon speed ([weapon speeds](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weapon-speeds)) |
| VIT **10 / 20 / 30…** | Next absorb point |
| DEX **50** | Helbreath hit-ratio bonus starts |
| INT **18** | Magic-Missile / Create-Food |
| INT **50** | Helbreath cast-success bonus starts |
| MAG **50** | Helbreath magic-hit and resist bonuses start |
| CHR **20** | Guild founding line |
| CHR **40** | **12000** war summon points |

Create **10–14** never reaches the after-50 combat bonuses.

## Related reading

[attribute allocation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attribute-allocation) · [what each attribute controls](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Attributes) · [derived statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Derived-statistics)
