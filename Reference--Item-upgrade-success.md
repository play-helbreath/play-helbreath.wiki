# Item-upgrade success

Item upgrades use different requirements and success rules according to the material or Majestic upgrade selected.

## Ordinary stone chance

Weapons and bows spend one **StoneOfXelima**. Armor, hauberks, and helms spend one **StoneOfMerien**. Armor uses a **doubled** chance.

Roll **1d10000**. Success if the roll is at most **100 ×** the chance below.

| Current +N | Weapon | Armor |
| --- | ---: | ---: |
| **+0 → +1** | **20%** | **40%** |
| **+1 → +2** | **15%** | **30%** |
| **+2 → +3** | **9%** | **18%** |
| **+3 → +4** | **8%** | **16%** |
| **+4 → +5** | **7%** | **14%** |
| **+5 → +6** | **7%** | **14%** |
| **+6 → +7** | **5%** | **10%** |
| **+7 → +8** | **5%** | **10%** |
| **+8 → +9** | **3%** | **6%** |
| **+9 → +10** | **2%** | **4%** |
| **+10** or more | **0%** | **0%** |

A custom-made piece whose stored completion is over **100** (the box showing over **200%**) adds a slice of that completion before the armor double: ÷ **20** while the base chance is above **7**, else ÷ **40**.

Ordinary weapons cap at **+7**. A custom-made weapon can reach **+10**. Armor caps at **+10**. At the cap the stone is not spent.

## Ordinary stone outcomes

| Result | What is gone | Line |
| --- | --- | --- |
| Hit | The stone | **Congratulation! item upgrade has been succeeded.** +N rises **+1** |
| Miss, current **+0** to **+2** | The stone | **Item upgrade has failed.** The piece stays |
| Miss, current **+3** or higher | Stone and piece | **Due to the failure of upgrade, the item is gone. Try next time!** |
| **Ancient** prefix | Nothing | **Upgrading the item is not possible.** |
| Merien plate / DK clothes | Nothing | Same refuse |
| Already at the stone cap | Nothing | +N does not rise |

A successful armor step also raises maximum endurance by **15%** (**20%** on a custom-made piece) and refills that same amount of current endurance.

## Hero cape +1

Your bound **AresdenHeroCape** / **ElvineHeroCape**, one **StoneOfMerien**, **30** EK, and **50** contribution become the **+1** cape. There is no dice. Short EK, contribution, or a cape that is not yours refuses and spends nothing ([hero items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Hero-items)).

## Majestic points

No stones in the bag. A paid weapon or armor step **never** destroys the piece and does not roll. +N rises **+2**, cap **+15**.

Cost is **(N × (N + 6) ÷ 8) + 2** (integer).

| Current +N | Points |
| --- | ---: |
| **0** | **2** |
| **1** | **2** |
| **2** | **4** |
| **3** | **5** |
| **4** | **7** |
| **5** | **8** |
| **6** | **11** |
| **7** | **13** |
| **8** | **16** |
| **9** | **18** |
| **10** | **22** |
| **11** | **25** |
| **12** | **29** |
| **13** | **32** |
| **14** | **37** |

Already **+15**: **Upgrading the item is not possible any more.** Too few points: **A point to upgrade items is not present.**

A bound piece that is not yours, or a name that is not a Majestic target: **Upgrading the item is not possible.**

DK rename steps use the same cost and always hit ([DK items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Dk-items)). **DarkKnightRapier** rises **+1** and caps at **+7**.

## AngelicPandent

Combined +N and hidden Angel points cap at **20**. Roll **1d100**. **1–70** hits and spends the full cost. **71–100** misses, spends **1**, and prints **A point to upgrade items is not present.** The pendant stays.

| Combined | Cost |
| --- | ---: |
| **0** | **10** |
| **1** | **11** |
| **2** | **13** |
| **3** | **16** |
| **4** | **20** |
| **5** | **25** |
| **6** | **31** |
| **7** | **38** |
| **8** | **46** |
| **9** | **55** |
| **10–19** | **57, 59, 61, 63, 65, 67, 69, 71, 73, 75** |

Through combined **15** the visible +N rises. **16–20** go to the hidden Angel pool ([Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel)).

## Related reading

[Majestic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Majestic) · [item upgrades](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-upgrades)
