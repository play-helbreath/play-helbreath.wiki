# Leveling

Your **level** rises when accumulated experience reaches the next threshold. A level increase grants **3 attribute points** and raises the level-dependent terms of HP, MP, stamina, and carrying capacity.

## Gain a level

Experience is applied in periodic updates. After an update, the game compares your total with the next level's threshold. Excess experience is retained and can grant another level during the same update.

The event list reports **Level up!!! Level N!**, a **Level up!** message appears over the character, and the level-up sound plays. **F5** updates the level, next-experience value, and unspent **LU** pool.

| Current level | Next level | Required total experience |
| --- | --- | --- |
| 1 | 2 | **150** |
| 16 | 17 | **7,939** |
| 50 | 51 | **222,326** |
| 139 | 140 | **33,396,064** |
| 140 | 141 | **34,675,498** |
| 179 | 180 | **119,633,989** |

A newly created level-1 character can have **0** experience. The formula's level-1 value of **50** is not an extra requirement before playing. See the [complete experience table](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Experience-levels).

## Spend the attribute points

Open the Level Up controls on **F5** to allocate the **3** points earned per ordinary level. Until you spend them, they remain in the LU pool. Maximum attribute values are **200** before separate bonuses.

Level increases also recalculate equipment effects. HP, MP, and stamina maxima include a **2 × level** term; carrying capacity includes **Strength + level**. See [attribute allocation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attribute-allocation), [level-up points](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Level-up-points), and [derived statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Derived-statistics).

Beginner leveling can add **100 Gold** for a resulting level of **1–5**, or **300 Gold** for **6–20**.

## Citizenship, hunter mode, and the level cap

Travelers cannot retain enough experience to reach level **20**. Their total is limited to **11,873**, one below the level-20 threshold, and the game reports **Travelers cannot level up to 20. Become a citizen.** Take civil rights at city hall to continue progressing.

The starting map `default` also has a level limit of **20**. That is a separate travel restriction: an over-level character can be recalled from the map.

Hunter mode is removed when a level check begins with your character already at level **100 or above**. It need not change during the same update that first raises level 99 to 100.

The ordinary level cap is **180**. Once at the cap, reaching **122,919,139** experience resets the total to **119,633,989** and grants **1 Gizon point**, up to a stored maximum of **150**. See [Gizon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gizon) and [level limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Level-limits).

Thresholds can differ on individual servers. If the displayed next-experience value does not match a level increase, use that server's published progression rules.
