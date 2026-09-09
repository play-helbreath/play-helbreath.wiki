# Your first hour

Begin by equipping your Dagger, finding the route to a farm, and trying a Slime hunt near protected ground. Then learn where to recover, sell loot, repair equipment, and store spare items. You can follow these activities at your own pace; citizenship and spell study become available as your character gains levels and Gold.

<a id="town-services"></a>

## Find town services

A new character lands on `default`. That map has **no** shop, smith, warehouse, or hall. The first services are on the farm you walk to, then the matching city.

Choose which farm to visit. Walking there does not grant citizenship; you begin as a neutral traveler. See [Aresden, Elvine, and travelers](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#affiliation) before choosing a city. The [map index](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps), [NPC finder](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-npc), and [service finder](https://github.com/play-helbreath/play-helbreath/wiki/World--Find-service) can help you locate later destinations.

<a id="town-services-leave-the-starting-pad"></a>

### Leave the starting pad

You appear around **134, 37** inside a no-attack rectangle. Two ground exits:

| Walk toward | Tiles on `default` | You arrive |
| --- | --- | --- |
| Aresden Farm | about **80–82, 75–76** | `arefarm` near **50, 95** |
| Elvine Farm | about **127–129, 78–79** | `elvfarm` near **124, 151** |

Open the [guide map](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Guide-map) (Ctrl+M) after the farm loads. Hover a building; the telescope names it. The full building list is [map buildings](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Map-buildings).

Do not take the farm exits labeled Middle Land, Hunt-Zone, or Dungeon yet. Those are later maps.

<a id="town-services-farm-services-first-stop"></a>

### Farm services (first stop)

Each farm has a small civic cluster. Step onto the doorway tiles to enter the interior.

| Need | Telescope name | Who is inside | Aresden farm | Elvine farm |
| --- | --- | --- | --- | --- |
| Buy / sell | Shop | **ShopKeeper-W** | `gshop_1f` around **59–64, 69–70** | `gshop_2f` around **88–93, 178–179** |
| Repair / smith | BlackSmith | **Tom** | `bsmith_1f` around **63–75, 86–93** | `bsmith_2f` around **111–123, 186–193** |
| Bank / warehouse | Warehouse | **Howard** | `wrhus_1f` around **34–40, 88–90** | `wrhus_2f` around **66–72, 195–197** |

The selling, repair, and banking steps below explain how to use these counters. Shop inventories are unconfirmed, so check the **Trade** menu for available purchases.

A Barrack doorway is nearby. Skip it until you need that map.

<a id="town-services-city-services-second-stop"></a>

### City services (second stop)

Walk to the farm-to-city gate:

- **arefarm** west edge around **20, 22–30** → `aresden` at **275, 205**
- **elvfarm** west edge around **20, 147–155** → `elvine` at **274, 196**

On the city telescope, hover until the name appears, then walk there and enter.

| Need | Telescope name | Who | Aresden map | Elvine map |
| --- | --- | --- | --- | --- |
| Buy / sell | Shop | **ShopKeeper-W** | `gshop_1` | `gshop_2` |
| Repair / smith | BlackSmith | **Tom** | `bsmith_1` | `bsmith_2` |
| Bank / warehouse | Warehouse | **Howard** | `wrhus_1` (a second door is `arewrhus`) | `wrhus_2` (a second door is `elvwrhus`) |
| Civil rights / civic teleport | Cityhall | **William** ([hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall)) | `cityhall_1` | `cityhall_2` |
| Learn magic | Magicshop | **Gandlf** ([tower](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wizard-tower)) | `wzdtwr_1` | `wzdtwr_2` |
| Church | Church | (cathedral) | `cath_1` | `cath_2` |

City hall rights need [level 5+](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#affiliation). The Wizard Tower is where you [learn a first spell](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-learn) after you have gold and INT. Guild Hall (**Kennedy**, [guild services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Guild-services)) and Command Hall (**Gail**, [command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall)) are not first-hour stops.

<a id="town-services-how-you-know-you-found-it"></a>

### How you know you found it

The playfield changes to an interior map (`gshop_1f`, `bsmith_1`, `cityhall_2`, …). A named NPC stands inside. Switch to peace mode and click the NPC to [talk](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Npc-dialogue). Their menu offers the services available at that counter.

If the doorway does nothing, you are not on the teleport tiles. Nudge one step. If the telescope is blank, walk the farm cluster by the table above.

<a id="first-equip"></a>

## Equip the first items

Your [starter kit](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#starting-out) is already in the inventory. Equip the Dagger and any clothing or shield you received. Potions, the Map, and the RecallScroll are used directly from the inventory.

<a id="first-equip-what-to-wear-now"></a>

### What to wear now

| In the bag | Wear it? |
| --- | --- |
| **Dagger** | Yes, in the right hand. |
| **WoodShield** (random starting item) | Yes, left hand, if you have it |
| **KneeTrousers(M)** or **Chemise(W)** (random starting item) | Yes, if you have that cloth |
| **BigRedPotion** / **BigGreenPotion** / **BigBluePotion** | No. [Use](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-item) later |
| **Map** | No. Use it for the picture |
| **RecallScroll** | No. Keep it |

The Dagger does not ask for more Strength or a higher level than a new character has.

<a id="first-equip-put-the-dagger-on"></a>

### Put the Dagger on

1. Open **F6**.
2. Drag it onto the character window or onto your figure.
3. The event list prints **You equipped Dagger.**
4. The icon leaves the bag. The F5 doll and your playfield figure show the blade.

If you received a shield or clothing, equip it the same way. A second item in the same place takes the first one off.

<a id="first-equip-confirm-it-stuck"></a>

### Confirm it stuck

- F5 paper doll: a weapon on the right hand
- Your figure in the world looks armed
- F6 no longer shows that Dagger icon

[Inventory display](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Inventory-display) is how to read those two windows. If the line is a refusal (**too heavy**, **not for male**, **exhausted**), the item stayed in the bag — the starter Dagger should not hit those.

Take it off only if you need empty hands to [cast](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#cast-magic). For the first fight, leave it on.

<a id="first-combat"></a>

## Fight the first creature

The first legal hunt is a **Slime**. It lives on `default` south of the pad, and again on both city farms. Wear the [Dagger](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-equip) first. How Tab and Home work is on [combat mode](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#combat-mode) and [safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#safe-attack). The held-weapon rules are [melee weapon combat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Melee-weapon-combat). Choose one Slime at a time and stay near the route back to protected ground.

<a id="first-combat-before-you-walk-off-the-pad"></a>

### Before you walk off the pad

1. Put the Dagger on.
2. Press **Tab** so the event list says **Converted to attack mode.**
3. Press **Home** until safe-attack is **on**.
4. Keep a **BigRedPotion** ready in F6.

The pad around **134, 37** is a no-attack rectangle. Outside it, citizens can be attacked by creatures; neutral travelers are ignored by ordinary creature targeting. People on the pad should not be your target.

<a id="first-combat-find-a-slime"></a>

### Find a Slime

Walk south from the pad. `default` keeps Slime packs in the ground south of the two farm exits (around **100–130, 80–130** and west of that). The [guide map](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Guide-map) does not name them; the hover name on the figure does. The boxes themselves are [creature spawn placement](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-spawn-placement). A Slime has **4–10** Hit Points ([creature statistics](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-statistics)). Slimes wander within their spawn areas ([creature patrol](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-patrol)).

On the farm, stay near the shop cluster and look for **Slime** or **Giant-Ant**. Do **not** start on **Scorpion**, **Amphis**, or a golem. Those farm packs are the next step after you can kill a Slime without emptying the red bar.

Point at the creature and confirm that its displayed name is **Slime**.

<a id="first-combat-how-to-land-a-hit"></a>

### How to land a hit

Stand on a tile **next** to the Slime.

| Action | How you swing |
| --- | --- |
| Attack | Left-click or right-click the adjacent Slime |

A click on empty ground still walks. A click from two tiles away walks you in; it is not a ranged stab. Shared reach is [attack range](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-range). Wait for the pose before the next click — [attack cadence](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attack-cadence).

You must be in attack mode to swing. An empty hand uses [unarmed combat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Unarmed-combat) instead of the Dagger.

<a id="first-combat-what-success-looks-like"></a>

### What success looks like

- Your figure takes the attack pose.
- A short damage number floats on the Slime.
- **Critical!** can print on a strong swing.
- Creatures can attack citizens ([creature attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-attack)); ordinary targeting ignores neutral travelers. Your HP bar moves. If it falls under **20**, Helbreath warns **Warning! HP is very low. Danger!!**
- When the Slime dies it vanishes. **Exp has been increased by Npoints.** can print when accumulated experience is credited, normally about every 10 seconds — [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience). A pile on that tile is loot — [monster drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Monster-drops), then [pick it up](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#pick-up) if you want it.

Pause after your first kill to check your Hit Points and collect any loot. Slimes return as their spawn areas refill ([creature respawn](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-respawn)).

<a id="first-combat-disengage"></a>

### Disengage

Walk back to the pad, or into a farm doorway, if:

- the red bar is dropping faster than you like
- a second Slime or an Ant joins
- you clicked the wrong name

Chasing can continue beyond the creature's starting area. Reach protected ground or enter a safe building; distance alone does not guarantee escape. Drink **BigRedPotion** on the pad. How to read the bars is [HP, MP, SP, hunger, and status](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Vitals). The habit is [recover after a fight](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-recover).

If you die: [survive death and restart](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-death). Do not treat a first death as a failed character.

Leave attack mode (**Tab**) before you walk into a shop. Talk and trade expect peace.

<a id="first-recover"></a>

## Recover HP, MP, SP, and hunger

After a [Slime fight](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-combat), check the bottom bars before you walk out again. How to read them is [HP, MP, SP, hunger, and status](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Vitals). Recover before beginning another fight.

<a id="first-recover-what-to-refill"></a>

### What to refill

| If this is low | Do this now |
| --- | --- |
| **HP** (red) | Drink **BigRedPotion** from F6, or stand still and wait |
| **SP** (stamina) | Drink **BigGreenPotion**, or wait. Walk instead of run until it rises |
| **MP** (blue) | Drink **BigBluePotion**, or wait. You do not need mana for the dagger |
| A hunger line | Eat food. Potions do not feed you |

You start with one of each big potion and **no gold**. Do not drink at full — the potion is still spent.

<a id="first-recover-wait-then-drink"></a>

### Wait, then drink

Alive, not starving, and not pretending to be dead, the bars come back on their own: HP about every **15** seconds, MP **20**, SP **10**. Stand on the `default` pad or inside a farm shop. The clocks are [regeneration](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Regeneration).

If the red bar is already short and something is still hitting you, drink first, then walk to the pad. Waiting in the pack is how first deaths happen.

Using a potion is a [double-click in F6](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-item). Helbreath prints **You ate BigRedPotion.**

<a id="first-recover-food-and-hunger"></a>

### Food and hunger

New characters start full. In the game, hunger does not fall before level **20**, so a first-hour traveler may never see a hunger line.

If you see **You are hungry...** or a stronger warning, [use](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-item) food such as **Baguette**, **Meat**, or **Fish**. Check available shop stock, obtain food from another player, or use a documented [food source](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Food). Purchase availability is unconfirmed.

There is no sit or inn command. Standing still is the rest.

<a id="first-recover-when-you-are-ready-to-go-out-again"></a>

### When you are ready to go out again

- HP is not in the danger band (Helbreath warns below **20**)
- You have at least one red potion left, or you are willing to wait between pulls
- Attack mode is off before you talk to a shopkeeper

Save your remaining potions for emergencies. Check the farm shop's **Trade** menu for supplies, but do not assume that every listed potion is sold there. See [potions](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Potions) for documented sources.

<a id="first-learn"></a>

## Learn the first magic or skill

A new character's **F7** magic book is empty and every **F8** skill starts at **0**. You can fight with the Dagger immediately, but Short-Sword mastery only improves after the skill is learned. Spell study needs enough Intelligence and Gold. See [cast magic](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#cast-magic) and [use a skill](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-skill) for the controls.

<a id="first-learn-after-the-first-slime"></a>

### After the first Slime

Open **F8** and find **Short-Sword**, the skill associated with a Dagger. It remains at **0** until learned. A **ShortSwordManual** teaches the skill, after which successful hits can improve mastery. Manual acquisition is unconfirmed; fighting alone does not teach an unlearned skill.

Trying **Pretend-Corpse** at mastery **0** prints **You failed the ability attempt.** Its **PretendCorpseManual** teaches the skill; consult [manuals](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Manuals) for learning effects and acquisition information.

<a id="first-learn-learn-magic-missile"></a>

### Learn Magic-Missile

Walk from the farm into the city and enter the Wizard Tower ([find town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services)): `wzdtwr_1` (Aresden) or `wzdtwr_2` (Elvine). Talk to **Gandlf** in the [Wizard Tower](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Wizard-tower). If your F8 **Magic** mastery is 0, the introductory confirmation grants 20 mastery before you open the spell list.

**Magic-Missile** is Circle One. Intelligence gates for later spells are on [Intelligence](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Intelligence).

| Need | Value |
| --- | --- |
| Intelligence | **18** (create max is 14) |
| Gold | **100** |
| Mana to cast | **8** |

Successful study prints **Magic(Magic-Missile): learned!** Failure names gold or INT (**INT must be more than 18 to learn.**).

**Heal** is also Circle One but wants INT **20**. **Create-Food** wants INT **18** and the same **100** gold. Magic-Missile is the first attack spell to buy.

You will not have 18 INT on the pad. Add Intelligence on later level-ups (or start as a Mage and still need four more INT). Farm Slimes and [sell](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services) until you have 100 gold, then come back.

A magic manual in the bag can teach a named spell the same way as a [use](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-item). The tower is the first-hour route. Who may study is [spell study requirements](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-study-requirements). The spend and the event-list lines are [learning magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Learning-magic).

<a id="first-learn-cast-it-once-you-know-it"></a>

### Cast it once you know it

1. **Tab** to attack mode.
2. Unequip the Dagger (**Your hands must be free for casting magic.**).
3. **F7**, click **Magic-Missile**, click the Slime (or the tile).
4. Mana drops by 8.

Until the book has a name, F7 still says you have not learned any magic. That is expected on day one. Return to Gandlf once your Intelligence and Gold meet the requirements.

<a id="first-sell"></a>

## Sell an item

Gold does not start in the bag. The pile itself is [Gold](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gold). The first coins come from selling loot at a shop or smith. Finding the door is [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services). For the full pricing and eligibility rules, see [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell). The visual guide sits on the [sell dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Sell-dialog).

Keep the starter **Dagger**, **Map**, **RecallScroll**, and the last potions. Sell a pile you picked up after the [Slime](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-combat).

<a id="first-sell-who-buys"></a>

### Who buys

**ShopKeeper-W** in the farm or city Shop, and **Tom** at the BlackSmith. Either one will take a first-hour pile. You must be standing next to them.

<a id="first-sell-quote-one-item-drop-on-the-keeper"></a>

### Quote one item (drop on the keeper)

1. Open **F6**.
2. Drag the icon onto **ShopKeeper-W** or **Tom**.
3. The query box offers **Sell** (the smith also offers [Repair](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-repair)).
4. Click **Sell**.

The quote box shows the item name, **Endurance: N**, **Value: N Gold**, and **Do you want to sell?** Confirm. The box can say **Processing the item sale..** while the server responds.

You cannot give or sell again until that finishes.

<a id="first-sell-sell-a-list-talk-then-sell"></a>

### Sell a list (talk, then Sell)

Talk to the keeper. The same query can open **Sell**, which is an empty list.

1. Drag bag icons onto the list (up to **12**).
2. Stacks ask how many.
3. Click a listed name to take it back.
4. Confirm **Sell**, or cancel.

<a id="first-sell-confirmation"></a>

### Confirmation

A completed sale removes the item from the bag and adds **Gold**. The event list uses the usual obtain line: **You got N Gold.** or **You got a Gold.** The gold icon appears in the bag. That is the sale succeeding.

The quote **Value** is what you should see, not the shop’s [buy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Buy) price. Travelers (no city yet) get half of that already-halved figure. Weapons and armor scale with remaining endurance. Consumables do not.

<a id="first-sell-what-you-cannot-sell"></a>

### What you cannot sell

| Cue | Why |
| --- | --- |
| **You cannot sell gold.** | Gold is the payout, not stock. |
| **That is already on the list.** | Same bag slot twice. |
| **You cannot sell more than 12 items at the same time.** | List is full. |
| **You cannot sell exhausted items.** / **Item %s: You can't sell an exhausted item.** | Endurance **0** — [item depletion](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Depletion). |
| **Item %s: You can't sell this item here.** | Wrong merchant or type. |
| **Item %s: You can't sell this item.** | Not a sellable category. |
| **You should get a citizenship to sell this item.** | City rights later; not the first pile. |
| **You can't sell anymore items because your bag is full.** / **Try again after removing weight off your bag.** | The gold would not fit. |

Relics and similar quest pieces are the “can't sell this item” case. Do not hunt those in the first hour.

<a id="first-repair"></a>

## Repair an item

Weapons lose **endurance** when they hit ([item durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Durability), [combat durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Combat-durability)). A zero-endurance Dagger is exhausted and will not sell. **Tom** at the farm or city BlackSmith puts the points back. Finding the door is [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services). Selling loot for gold is [sell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Sell). Every repair rule is [repair](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Repair). The visual guide sits on the [repair dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Repair-dialog).

<a id="first-repair-take-the-dagger-to-tom"></a>

### Take the Dagger to Tom

1. Walk into **BlackSmith** (`bsmith_1f` / `bsmith_2f` on the farm, `bsmith_1` / `bsmith_2` in the city).
2. Stand next to **Tom**.
3. Open **F6**. Drag the **Dagger** onto him.
4. The query offers **Sell** and **Repair**. Click **Repair**.

The quote box shows the name, **Endurance: N**, **Cost: N Gold**, and **Do you want to repair?** Confirm. It can say **Processing the item repair...** while the server responds.

Success: **Item Dagger: repaired.** Endurance is full again.

A brand-new Dagger that has not been swung can quote **Cost: 0 Gold**. Confirming still prints the repaired line. After the first Slime the cost is usually a few coins. **Not enough Gold.** means sell a pile first.

You must be inside a shop or smith map. Repairing out on the farm field does nothing.

<a id="first-repair-who-repairs-what"></a>

### Who repairs what

| Item kind | Who |
| --- | --- |
| Weapons and armor (the Dagger) | **Tom** only |
| Clothes, boots, fishing rods, pickaxes | **ShopKeeper-W** only |

Drag the Dagger onto the shop lady and pick Repair: **Item Dagger: You can't repair this item here.** That is the wrong merchant, not a broken Dagger.

<a id="first-repair-what-cannot-be-repaired"></a>

### What cannot be repaired

| Cue | Why |
| --- | --- |
| **Item %s: You don't have to repair this item.** | Potions, the Map, Gold, relics — not a repairable kind. |
| **Item %s: You can't repair this item here.** | Right kind, wrong keeper. |
| **Not enough Gold.** | The quote is more than the bag holds. |

Do not try to repair a stack of potions. Keep the starter kit except a spare loot pile.

<a id="first-bank"></a>

## Bank an item

The bag is what you carry. The warehouse is a second list that stays with the character when you log out. **Howard** keeps it. The counter is [banks](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Banks). Finding the door is [town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services). For the complete storage rules, see [deposit](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#deposit). The visual guide sits on the [bank dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Bank-dialog).

Do not bank the Dagger you are fighting with. Put away a spare loot pile or an extra potion.

<a id="first-bank-find-howard"></a>

### Find Howard

Enter **Warehouse** on the farm (`wrhus_1f` / `wrhus_2f`) or in the city (`wrhus_1` / `wrhus_2`). Stand next to **Howard**. You must be inside a warehouse map. Giving him something on the street does nothing.

Stay within about **8** tiles. Farther: **Too far to give the item.** Player-to-player give is [give](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Give) (**4** tiles).

<a id="first-bank-deposit"></a>

### Deposit

Two ways, same result:

1. Drag the bag icon onto **Howard**. The query offers **Deposit**. Confirm.
2. Talk, then open the warehouse window. Drag an icon from the bag onto that list.

Stacks ask how many.

Confirmation is one of:

- **Item %s: put in safekeeping.**
- **Item %d %s: put in safekeeping.**
- **You gave %d %s to Warehouse Keeper.**

The icon leaves **F6**. It is no longer weight on your back.

<a id="first-bank-see-it-again"></a>

### See it again

The warehouse window lists stored names. Click a row to take it back. Every retrieve rule is [retrieve](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Banking#retrieve). The bag gets the icon (or a stack grows). The window can say **Taking back items.** / **Please wait until process is finished.**

If you are overweight or the bag already holds 50 piles: the retrieve fails and the item stays listed. Drop or sell something, then click again.

The bag and the warehouse are different lists. Equipping, selling, and using only see **F6**. Logged-out goods sit with Howard until you click them out.

<a id="first-bank-when-it-will-not-take-more"></a>

### When it will not take more

| Cue | Why |
| --- | --- |
| **There is no empty space left in warehouse.** | The list is full (120 places). |
| **You cannot deposit items any more.** | Same full-warehouse reject from the world. |
| **Too far to give the item.** | Step closer to Howard. |

A new character’s warehouse starts empty. Keep equipment you intend to use in your inventory.

<a id="first-death"></a>

## Survive death and restart

A citizen can be killed by a Slime or another creature. That is not a lost roster slot. The world tells you what to click, then you walk out again.

The [system menu](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--System-menu) contains the restart controls. See [death resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-resolution) for penalties and exceptions. For how the fall looks, see [death poses](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Death-poses).

<a id="first-death-you-are-dead"></a>

### You are dead

Hit Point hits **0**. Movement and attacks stop. The event list prints two lines:

**You have died! Click the restart button in system menu** **to start again, or click the Log Out button to exit.**

You cannot drink, swing, or walk until you Restart or Log Out. Leave the bag alone; the body is already down.

<a id="first-death-what-you-keep"></a>

### What you keep

If you have not taken citizenship, you are still a **traveler**:

- The bag stays. Travelers do **not** drop items on death.
- Warehouse piles stay with [Howard](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-bank).
- Experience can still fall. Helbreath takes a small death penalty (a traveler loses one third of that roll). The number cannot go below **0**. You do not lose a level from one Slime.

Citizens can drop gear. That table is [item drops on death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops). Do not treat a first death as a strip.

<a id="first-death-restart"></a>

### Restart

1. **F12**.
2. Click **Restart** (only visible while dead).
3. Wait **Restarting game....5**.

Helbreath puts a traveler back on `default` (the starting pad), Hit Point full, hunger **100**. A citizen at this level lands on the matching farm (`arefarm` / `elvfarm`), not the city. Every target is [Restart after death](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Restart). Log Out instead if you want the roster.

Crusade locks, enemy-city jail, and [resurrection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resurrection) offers are not the first hour. For the visual guide, see [resurrection dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Resurrection-dialog).

<a id="first-death-after-you-stand-up"></a>

### After you stand up

You are alive. Equip the [Dagger](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-equip) if it came off the doll. Drink a red potion if the bar is not full. Leave the pad or farm the same way you did the first time ([town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services)).

A second death in the same hour is the same buttons. Bank extra loot before you hunt again if you want it off the bag.

<a id="first-party"></a>

## Join other players

The first hour can stay solo. If someone else is on the farm, you can talk and share a hunt. How to type is [chat](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Chat). Use local chat to agree on a hunt before forming a party. The visual guide sits on the [party dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Party-dialog).

<a id="first-party-find-someone"></a>

### Find someone

Hover a figure. A player name appears. Same-map people hear an unmarked say. **F9** keeps the log.

- Say: type and send.
- Whisper: `/to Name` then a later line ([whisper chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#whisper-chat)).
- Shout (`!`) reaches the game server. Keep it short.

Use [exchange](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Exchange) when trading items with another player.

How a new party is first formed, who is registered first, and `/createparty` are [create a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#create-party). Entering a group that already exists is [join a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#join-party).

<a id="first-party-join-a-party"></a>

### Join a party

1. **Tab** so you are in **peace** mode. The other player must be in peace too.
2. Open **F5**. Click **Party**.
3. Click **Join a party.**
4. Click the other character.
5. They see **Would you like to join party?** plus the share-exp lines.

Success: **You joined the party.** / **%s joined the party.** Experience from a shared kill splits **evenly** among living same-map members, not by level. The share cases are [party experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party-experience). You do not need [safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#safe-attack) against a party member.

The invite fails if they refuse, they are an enemy city, or they are still in attack mode: **Failed in joining the party...** **A character for party member has not been selected** means you never clicked a person.

While you wait: **You asked %s to join party.** Cancel from the same window. After you are in: withdraw, or **See the list of party members.** One remaining member dismisses the party automatically.

Party chat is `$` in front of the line ([party chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#party-chat)).

Both travelers can party each other (same side). A later Aresden / Elvine citizen cannot invite the opposite city.

<a id="first-party-a-first-shared-hunt"></a>

### A first shared hunt

Agree on one [Slime](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-combat). Stay in sight. If you must leave: **Withdraw from the party.** ([leave a party](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Party#leave-party)). Logging out also drops you out if withdraw keeps failing.
