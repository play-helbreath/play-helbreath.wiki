# Create your character

<a id="character-name"></a>

## Choose a character name

The create-character screen opens with **Enter a character name.** That name is what other players see and what the roster prints. It is not the account name.

How you reach this screen is on [create a character from the roster](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-roster#create-character-roster). The visual guide sits on the [character creation screen](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Create-character).

<a id="character-name-what-you-can-type"></a>

### What you can type

| Rule | Detail |
| --- | --- |
| Length | 1 to 10 characters |
| Allowed | Letters and digits |
| Refused | Spaces and punctuation, including `.` `_` `-` `@` `' ` and similar marks |

The client will not accept a banned character as you type. A name that is still empty or invalid stays red or keeps the line **Please enter a character name.**

The name is permanent for that character. There is no rename on this screen.

<a id="character-name-confirm-the-name"></a>

### Confirm the name

Create will not send until the name is valid **and** the rest of the create screen is finished (points and class). If only the name is wrong, the status stays **Please enter a character name.**

After you submit:

| What you see | What to do |
| --- | --- |
| **New character created.** / `new character created:` plus the name | The name was accepted. It now appears on the roster |
| **Already existing character name.** / `cannot create character: name already exists` | Someone on this world already has it. Pick another spelling |
| **Cannot create new character!** | The host refused. Check the name first, then the rest of the form |

Two characters on the same account may not share a name. The refusal is the same if the name belongs to another account on that world.

An account name and a character name can look the same. They are still two different fields.

For exact accepted and refused marks, see [name limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Name-limits).

<a id="starting-attributes"></a>

## Allocate starting attributes

On the create-character screen, six numbers sit under the name and look: **Strength**, **Vitality**, **Dexterity**, **Intelligence**, **Magic**, and **Charisma**. You spend a fixed pool on those six. The visual guide sits on the [character creation screen](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Create-character). What each one is for is on [what each attribute controls](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Attributes). This page is how to spend the points so Create will accept the form.

<a id="starting-attributes-the-pool"></a>

### The pool

Every new character starts at **10** in each attribute. The six together must add up to **70**. That leaves **10** points to place.

Each attribute can go from **10** to **14**. You cannot dump the whole pool into one row.

The plus and minus arrows beside a row add or return one point. Plus does nothing when that row is already 14 or when no points are left. Minus does nothing when the row is already 10.

Three class buttons on the bottom row (Warrior, Mage, Priest) fill the six numbers for you and spend the whole pool. You can still nudge the arrows afterward. Comparing those templates is on [beginner archetypes](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#archetypes).

<a id="starting-attributes-when-create-will-send"></a>

### When Create will send

Create stays dull until every leftover point is spent **and** the name is valid.

The six attribute values must total **70**. Check their sum before selecting **Create**.

The right-hand column updates **Hit Point**, **Mana Point**, and **Staminar Point** as you change the rows. Those three numbers are a preview of the starting gauges, not a second pool to spend.

These starting values shape the first hours: how hard you hit, how much you can take, how easily you land or dodge, and how soon magic opens. They are not a later respec. Pick them before you confirm. The shared lifetime rules are [attribute allocation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Attribute-allocation). For limits, see [attribute limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Attribute-limits).

Cancel returns to the roster and throws the allocation away.

<a id="archetypes"></a>

## Beginner archetypes

The create-character screen is not a class lock. Warrior, Mage, and Priest are three ways to spend the same [70-point pool](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#starting-attributes). You can still move the arrows afterward. The visual guide sits on the [character creation screen](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Create-character).

Skills in the F8 window grow by use for every character; there is no fourth “skill user” button.

Every new character still starts with a **Dagger** and the same [starter kit](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#starting-out). The first hour on `default` is melee and potions for all three.

<a id="archetypes-the-three-buttons"></a>

### The three buttons

Hover text on the screen: **Sets stats for a basic Warrior**, **basic Mage**, or **basic Priest**. Helbreath fill the same numbers.

| Button | STR | VIT | DEX | INT | MAG | CHR | What it leans toward |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Warrior | 14 | 12 | 14 | 10 | 10 | 10 | Heavier weapons later, more stamina, better melee hit and evade |
| Mage | 10 | 12 | 10 | 14 | 14 | 10 | Learning spells sooner, more MP |
| Priest | 14 | 10 | 10 | 10 | 12 | 14 | Some melee carry, some MP, cheaper shops, later guild |

The right-hand Hit / Mana / Staminar column updates when you click a button. Warrior raises Hit and Staminar. Mage raises Mana. Priest sits between them.

<a id="archetypes-first-hour-limits"></a>

### First-hour limits

Circle 1 spells in the catalogue still ask for more Intelligence than creation allows. **Magic-Missile** needs Intelligence **18**. A Mage starts at 14, which is the highest you can set here. You do not leave this screen already casting.

Priest Charisma **14** is also the create-screen maximum. You do not found a guild from this form. Shop prices and a later guild are the reason to pick it.

Warrior Dexterity and Strength do not replace a better weapon. Buy that after you reach a city shop.

<a id="archetypes-how-to-pick"></a>

### How to pick

- Want to hit and last with the dagger, then heavier steel: **Warrior**.
- Want the shortest path to F7 magic after Intelligence grows: **Mage**.
- Want cheaper counters and a later guild, with some Strength still on the sheet: **Priest**.
- Want a mix: click a button, then spend a point or two the other way. The six numbers must still total 70 and stay in 10–14.

Affiliation is a later walk, not a button. See [Aresden, Elvine, and travelers](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#affiliation).

<a id="appearance"></a>

## Character appearance

Five rows of left and right arrows sit under the name field. Hover help repeats the Helbreath lines: **Select character's gender**, **skin**, **hairstyle**, **hair color**, and **the color of underwear**. The visual guide sits on the [character creation screen](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Create-character). For how the world figure is built, see [character sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Character-sprites).

The figure on the right is the preview. It walks in place as you change the rows. What you confirm here is what the roster and the world show.

Opening the create screen picks a random look. For the five spans, see [random ranges](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Random-ranges). Cycle the arrows until the preview is the one you want.

<a id="appearance-the-five-rows"></a>

### The five rows

| Row on the form | What you cycle | How many choices |
| --- | --- | --- |
| Gender | Male or female body | 2 |
| Skin Color | Skin tone on that body | 3 |
| Hair Style | Haircut | 8 |
| Hair Color | Hair tint | 16 |
| Underwear Color | Cloth color under later gear | 8 |

The arrows wrap: past the last choice returns to the first.

Gender also picks which sex-matched starter cloth Helbreath may roll (`KneeTrousers(M)` or `Chemise(W)`). That extra piece is on [starting location and equipment](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#starting-out).

After you exist, the same five parts stay on the character. Changing them later is [base appearance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Appearance).

Appearance does not spend attribute points and does not pick a city. Spend the [70-point pool](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#starting-attributes) and walk to a farm after you enter.

<a id="appearance-confirming"></a>

### Confirming

Create sends the look with the name and attributes. Cancel throws the preview away and returns to the roster.

<a id="starting-out"></a>

## Starting location and equipment

A new character is not a citizen of either city. Location is stored as **NONE**. You arrive on the starting map `default`, then walk toward a farm and take civil rights at that city's hall. Walking alone does not change affiliation. Details are on [Aresden, Elvine, and travelers](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#affiliation).

<a id="starting-out-where-you-arrive"></a>

### Where you arrive

`default` is the low-level starting ground (level cap **20**). The safe landing is around **134, 37**. A no-attack rectangle covers that pad. It is [neutral territory](https://github.com/play-helbreath/play-helbreath/wiki/World--Neutral-territory), not a city street.

Two marked exits leave the map:

- Toward **Aresden Farm** (`arefarm`)
- Toward **Elvine Farm** (`elvfarm`)

Open F6 for the bag and Ctrl+M for the guide map once you are in. The [map index](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps) lists those names. There is no shop on `default`; [find town services](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#town-services) after you pick a farm.

Returning characters do not use this pad. They appear on the map they last left.

<a id="starting-out-what-you-carry"></a>

### What you carry

Every new character starts with the same six items. They are in the bag (F6), not a shop:

| Item | Typical first use |
| --- | --- |
| **Dagger** | First weapon. [Wear it](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-equip) |
| **RecallScroll** | Return toward town later ([scrolls](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Scrolls)) |
| **BigRedPotion** | Restore HP |
| **BigGreenPotion** | Restore SP / stamina |
| **BigBluePotion** | Restore MP |
| **Map** | The paper map item |

Helbreath then adds one more random piece: often a **WoodShield**, or **KneeTrousers(M)** / **Chemise(W)** matching the sex you picked.

You start at **level 1** ([level limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Level-limits)). There is no gold line in the new-character item list. Buy more gear after you reach a city shop.

The create screen's Hit / Mana / Staminar numbers are the starting gauges. They follow the attributes you just set.

<a id="affiliation"></a>

## Aresden, Elvine, and travelers

The create-character screen does **not** ask which city you belong to. A new character is a **traveler**: location **NONE**, no guild, no city name under the figure.

You pick a side by walking, then by talking at city hall. How two players relate after that is [player relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Player-relationships).

<a id="affiliation-the-three-standings"></a>

### The three standings

| Standing | How you get it | What it means at the start |
| --- | --- | --- |
| Traveler | Default on a new character | You can walk toward either farm. You are not yet of Aresden or Elvine. Limits: [neutral travelers](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Travelers) |
| Citizen of Aresden | Reach Aresden and take civil rights at the Aresden city hall | The name plate can read as Aresden. The other city is the enemy town. Rights and maps: [Aresden affiliation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Aresden-affiliation) |
| Citizen of Elvine | Reach Elvine and take civil rights at the Elvine city hall | The same, for Elvine. Rights and maps: [Elvine affiliation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Elvine-affiliation) |

City-hall civil rights require **level 5** or higher and that you are still a traveler. The hall copies the town you are standing in (`aresden` or `elvine`). Already-affiliated characters are refused. The grant, persistence, and “no switch” rule are [citizenship](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Citizenship). William’s whole civic menu is [city hall services](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Cityhall).

Helbreath warns **Travelers cannot level up to 20. Become a citizen.** The starting map `default` also has a level cap of 20. Do not plan to stay a traveler through the first grind. The clamp and the level increase are [leveling](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Leveling). Walking to a farm does not change affiliation; only city-hall civil rights do.

<a id="affiliation-what-changes-for-a-beginner"></a>

### What changes for a beginner

- **Shops, warehouse, and hall** in a city are built for that city's people. Enemy-town travel is hostile later; do not treat the other capital as a second hometown.
- **Recall** and some city teleports follow your side. William at city hall is the civic teleport NPC.
- **Crusade and city war** are city-versus-city. A traveler is not a side yet. City talk (`~`) is [side chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#side-chat).
- **Creatures** use that same side number. Helbreath wild packs hunt citizens, not travelers ([creature relationships](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Creature-relationships)).
- The two farm exits from `default` are the first real choice: Aresden Farm (`arefarm`) or Elvine Farm (`elvfarm`). Walk one, live there, then take rights at that city's hall after level 5.

You can look at both farms as a traveler. Taking civil rights is the commitment. Civic menus, enemy-town rules, and war modes have their own related articles.

For legal combinations, see [side and citizenship matrix](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Side-citizenship-matrix).
