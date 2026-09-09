# Error-message index

Find a refusal or failure message by its exact wording to learn its cause and what to do next.

`%s` / `%d` are filled in. Client spellings are quoted as printed.

## What to do first

1. Read the pale-green line (no speaker name).
2. Find the first words on this page.
3. Fix the cause. Try again. The pile or window usually stays.

For login-host refuses, see [connection troubleshooting](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Connection-troubleshooting) and [startup troubleshooting](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Connection-troubleshooting).

## Bag, weight, and bank

| You see | Cause | What to do | Details |
| --- | --- | --- | --- |
| **You can't carry anymore items.** | Bag **50** or Max.Load | Drop, bank, or sell a pile | [Inventory limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Inventory-limits) |
| **Your bag is full.** | Same lid | Same | [Inventory limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Inventory-limits) |
| **You cannot deposit items any more.** | Warehouse **120** | Retrieve something | [Bank limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Bank-limits) |
| **You cannot withdraw the item because your bag is full.** | Bag full at Howard | Free a slot | [Retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve) |
| **You cannot buy anything because your bag is full.** | Bag full at shop | Free a slot | [Buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy) |
| **Try again after removing weight off your bag.** | Over Max.Load | Drop Gold or gear | [Weight limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Weight-limits) |
| **You can't use this item because it is exhausted.** | Endurance **0** | Repair or stop using it | [Durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Durability) |
| **You can't use the item while using current skill.** / **You can't release equipment while using current skill.** | A skill is running | Wait or cancel | [Skill execution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-execution) |
| **You can't use a potion while exchanging.** | Trade window open | Close the trade | [Give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give) |
| **Item cannot be released** | Bind / angel refuse | See that item’s page | [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) |
| **Item %s: was broken.** | Destroyed on fail | Gone | [Item-upgrade success](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-upgrade-success) |

## Shop and repair

| You see | Cause | What to do | Details |
| --- | --- | --- | --- |
| **You cannot sell gold.** | Gold is not a sale pile | Keep it | [Selling values](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Selling-values) |
| **You cannot sell exhausted items.** / **Item %s: You can't sell an exhausted item.** | Endurance **0** | Repair first, or trash | [Selling values](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Selling-values) |
| **Item %s: You can't sell this item** / **here.** | NFS or wrong counter | Another shop, or keep it | [Selling values](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Selling-values) |
| **You cannot sell more than 12 items at the same time.** | Sell list lid | Sell fewer | [Sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) |
| **You can't sell anymore items because your bag is full.** | Gold or change will not fit | Free a slot | [Sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell) |
| **Item %s: You can't repair this item here.** | Wrong counter | Tom vs ShopKeeper-W | [Repair costs](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Repair-costs) |
| **Item %s: You don't have to repair this item.** | Already full | Leave | [Repair costs](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Repair-costs) |
| **Not enough Gold.** | Price above purse | Earn or sell | [Item prices](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-prices) |
| **You cannot give or sell** | Bound or event piece | Keep it | [Item-operation matrix](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-operation-matrix) |

## Craft, mix, and upgrade

| You see | Cause | What to do | Details |
| --- | --- | --- | --- |
| **There is not enough material** / **There is not enough crafting materials...** | Holes do not match | Fill the exact recipe | [Crafting success](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Crafting-success) |
| **There is not enough Contribution Point** | Necklace mix under **10** | Earn contribution | [Crafting success](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Crafting-success) |
| **Crafting failed** | **1d100** missed Difficulty | Parts may be gone | [Crafting success](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Crafting-success) |
| **Failed on manufacturing item.** / **Failed on manufacture..** | Mastery roll missed | Parts stay | [Manufacturing success](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Manufacturing-success) |
| **There are not enough ingredients to** | Alchemy slots empty | Add parts | [Alchemy success](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Alchemy-success) |
| **You failed on mixing a potion.** | Alchemy roll missed | Parts stay | [Alchemy success](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Alchemy-success) |
| **Incorrect ingredients to mix the potion.** | No row match | Check the bowl list | [Alchemy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Alchemy) |
| **Your alchemy level is too low to mix the potion.** | Mastery under the row | Train Alchemy | [Alchemy success](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Alchemy-success) |
| **Item upgrade has failed.** | Stone miss | Piece may be gone at **+3+** | [Item-upgrade success](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-upgrade-success) |
| **Stone of Xelima or Merien is not present.** | No stone in the strip | Put the stone in | [Item upgrades](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-upgrades) |
| **You can upgrade only armor.** / **only weapon.** | Wrong stone family | Match the stone | [Item-upgrade success](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-upgrade-success) |

## Skills, magic, and farm

| You see | Cause | What to do | Details |
| --- | --- | --- | --- |
| **You can't cast magic in peace mode.** | Combat off | Tab / sword | [Combat mode](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-mode) |
| **You can't use a skill while you are moving.** | Still walking | Stop, then F8 | [Skill execution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-execution) |
| **You failed the ability attempt.** | Skill roll missed | Try again | [Skill execution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-execution) |
| **Magic (%s): You failed learning!** / **Insufficient Gold or Int.** | Study refuse | Gold and ReqInt | [Learning magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Learning-magic) |
| **Failed learning (%s)! Cost:%i Int:%i Str:%i** | Same | Same | [Spell study requirements](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-study-requirements) |
| **INT must be more than %d to learn.** | ReqInt | Place INT | [Spell study requirements](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-study-requirements) |
| **You can't fish anymore because you were disturbed!** / **The fish left!** / **You failed to fish...** | Fish abort | Recast | [Fishing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fishing) |
| **This is not an area to farm.** | No farm bit | Stand on a plot | [Farming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Farming) |
| **Farming is not possible with your current farming skill.** | Mastery too low | Train Farming | [Farming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Farming) |
| **You cannot farm any more.** | Plot or cap | Another tile | [Farming](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Farming) |
| **You're already using another slate.** | Slate still on | Wait it out | [Slate](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Slate) |
| **You cannot use it right here.** | Slate map refuse | Another map | [Slate](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Slate) |
| **The slates are broken with a sharp clink.** | Combine miss | Corners gone | [Slate](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Slate) |

## Travel, target, and events

| You see | Cause | What to do | Details |
| --- | --- | --- | --- |
| **You can not recall in this map.** | Map or mode blocks Recall | Walk or a ticket | [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall) |
| **You can't enter the beginner dungeon...** | Level not **30–80** | Another target | [Charged teleport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Charged-teleport) |
| **You can't enter the enemy's structure** | Enemy interior | Your city’s door | [Map restriction matrix](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Map-restriction-matrix) |
| **A civilian cannot go to a dangerous area...** | Civilian mode | Change at city hall | [Side and citizenship](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Side-citizenship-matrix) |
| **Beginners cannot go to the town during all-out battle.** | Traveler in Crusade | Wait the war out | [Event restriction matrix](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Event-restriction-matrix) |
| **You can't place flags here!** | Not an occupy tile | The marked square | [Event items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Event-items) |
| **You can't move to other position for %d seconds except %s** | Hold / lock | Wait, or the named map | [Status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) |
| **Failed on booking arena.** | Arena refuse | Later, or another number | [Fight-zone reservations](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-reservations) |
| **There isn't any map for this area..** | Telescope / target miss | Another label | [Guide map](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Guide-map) |

## People, guild, and chat

| You see | Cause | What to do | Details |
| --- | --- | --- | --- |
| **Travelers cannot level up to 20. Become a citizen.** | Traveler lid | Grant at city hall | [Level limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Level-limits) |
| **Your stat has not been changed.** / **Stats has NOT been changed** | Illegal LU or Majestic spend | Legal seat and points | [State-change points](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--State-change-points) |
| **Failed on making a new guild.** / **Guild name already exists.** | Name taken or reserved | Another spelling | [Name limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Name-limits) |
| **%s cannot join our guild.** / **Guild is full.** / **Joining the guild failed:** | Invite refuse | Another name | [Guild limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Guild-limits) |
| **He is not your guild member.** / **You don't have rights to use guildmaster command.** | Rank | Master only | [Guild services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-services) |
| **Failed in joining the** / **Failed in withdrawing from the party.** | Party refuse | Try again | [Party limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Party-limits) |
| **You can't refuse your own messages.** | `/rep` yourself | Another name | [Chat](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Chat) |
| **You can't use the administrative command.** | Not GM | Ordinary play | [Chat commands](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-commands) |
| **Impossible to get a Tutelary Angel.** / **You need additional Majesty Points.** / **Only Majesty characters can receive Tutelary Angel** | Gail angel refuse | Gizon and level | [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel) |
| **You are forced to logout from outside. You cannot cancel this logout count.** | Admin / force | Wait it out | [Logout](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Logout) |

## Related reading

[notification-message index](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Notification-messages) · [notifications](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Notifications)
