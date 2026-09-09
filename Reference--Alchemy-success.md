# Alchemy success

Alchemy combines ingredients into a potion when the recipe requirements and mastery roll succeed.

## Order of checks

1. The six ingredient slots are sorted by item number (high first) and matched as an **exact** twelve-cell list.
2. No match → **Incorrect ingredients to mix the potion.** Parts stay.
3. Alchemy is below the row’s gate → **Your alchemy level is too low to mix the potion.** Parts stay.
4. Chance is Alchemy minus Difficulty, floor **1**. Alchemy **100** then adds **5**.
5. Roll **1d100**. A roll **greater than** that chance is **You failed on mixing a potion.** Parts stay.

The last matching row wins if two lists were identical.

A RedPotion at Alchemy **20** (Difficulty **10**) succeeds on **1–10**. At **100** it succeeds on **1–95**. An OgrePotion (gate **100**, Difficulty **80**) succeeds on **1–25**.

A fail never spends, never adds [SSN](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ssn), and never stocks experience.

## Success

**You successfully mixed a potion!** Every ingredient slot is spent (stacked parts lose their count; other parts are gone).

[SSN](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ssn) **+1**. The ceiling is **2 × INT**.

Experience is **2d(Difficulty ÷ 3)** before experience modifiers. A RedPotion stocks **2d3**. City War rates can still multiply that stock ([event rewards](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Event-rewards)).

The bottle goes to **F6**, or to your feet if the bag or Max.Load cannot take it. Parts and SSN are already gone.

There is no purity and no custom-made color. One mix makes one bottle.

## What is not in the roll

No Charisma. No bowl endurance spend. The bowl stays. Manufacturing and Crafting percents do not help.

The **4,000** ms wait is only the window ([skill delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Skill-delays)).

There is no extra character-level-20 requirement for difficult alchemy recipes.

## Related reading

[alchemy recipes](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Alchemy-recipes) · [alchemy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Alchemy)
