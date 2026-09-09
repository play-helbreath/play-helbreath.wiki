# Slates

A **slate** is a short character buff from a completed **AcientTablet**. Four corner pieces (**LU**, **LD**, **RU**, **RD**) must be cast into that tablet first. The catalogue keeps the **Acient** spelling. They are not gather tools ([tools](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Tools)). For the five names, see [slate items](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Slate-items). The visual guide sits on the [slate dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Slate-dialog). For feet flames, see [aura effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Aura-effects).

## Assemble a tablet

1. Collect one of each corner: **AcientTablet(LU)**, **(LD)**, **(RU)**, and **(RD)**. A [wild kill](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Monster-drops) can leave a corner on the rare item branch of the game (not the named unique list). Keepers do **not** stock them.
2. Double-click a corner. The slate window opens.
3. Drag each remaining corner onto its matching seat.
4. When all four seats are filled, press **Casting**.

The window shakes and prints **KURURURURURURURURU!!!** Then the four corners are consumed.

Success: **The ancient prophecy slate is completed.** You receive one **AcientTablet**. Its color marks the flavor (you do not pick it): Invincible is one tint, Berserk another, Exp another, Mana another.

Failure: **The slates are broken with a sharp clink.** All four corners are gone. This Helbreath path succeeds less than half the time. **Exp** is the common result; **Berserk** and **Mana** are less common; **Invincible** is rarest. Exact odds belong in [economy and probability](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README#economy-and-probability).

Helbreath also prints a debug **Item ID: N** line when a corner seats.

## Use a completed tablet

Double-click **AcientTablet** in the bag. The tablet is consumed. One buff runs **600** seconds (**10** minutes) ([status delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Status-delays)), then **The effect of the prophecy-slate is disappeared.**

| Flavor | What you see | What it does |
| --- | --- | --- |
| Berserk | **Berserk magic casted!** | The ordinary Berserk spell for those 10 minutes |
| Invincible | **You are invincible by divine protection of Kloness, the GOD OF JUSTICE.** | Incoming hits and many harmful spells do not land |
| Mana | **Your mana will be refilled by great Wizard.** | Casts cost **0** mana |
| Exp | **You've got the wisdom. Now, the amount of experience, wich you get from enermy, is icreased.** | Your kill [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience) is **tripled**. Party mates are not |

You cannot start a second slate while one is running: **You're already using another slate.**

On a Heldenian map while Heldenian is active, Helbreath eats the tablet and grants nothing ([event map restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Events--Restrictions)). Some maps also print **You cannot use it right here.**

A server-change teleport clears the buff early. Logging out ends it.

## As bag items

Corners and the completed tablet are ordinary icons. They are **not** bound to your character IDs. [Give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give), [exchange](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Exchange), [warehouse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit), and a ground [drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Drop) all move them. A citizen death that can throw any bag piece can throw one ([death drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops)).

Banking a completed tablet does not start the buff. Using it spends that icon.

## What slates are not

| System | Details |
| --- | --- |
| Stone / Gizon +N | [Item upgrades](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-upgrades) |
| War tickets and flags | [Event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items) |
| Tutelary pendant | [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) |
| Placed attributes | [Attribute allocation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attribute-allocation) |
