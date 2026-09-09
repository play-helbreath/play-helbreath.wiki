# Items, magic, and skills

<a id="pick-up"></a>

## Pick up an item

A pile on the ground is yours only after it is in the bag (F6). [Pick up](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up) is the rule page (range, 12 piles on a Helbreath tile, the two cannot-carry lines). For how a pile is drawn, see [item sprites](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-sprites).

<a id="pick-up-how-to-pick-it-up"></a>

### How to pick it up

Helbreath: stand **on** the pile. Left-click **yourself** or your own tile. Adjacent piles: walk onto them first.

You cannot pick up while dead. Anyone on the tile can take it.

<a id="pick-up-what-success-looks-like"></a>

### What success looks like

The pile leaves the ground. The event list prints **You got a Map.** or **You got 10 Arrow.** — the Helbreath lines **You got a %s.** and **You got %d %s.** Open F6. The new row is there.

Helbreath can stack more than one sprite on a tile; click again if another pile remains.

Ground piles do not last forever. Unused drops age out after two minutes.

<a id="pick-up-when-it-fails"></a>

### When it fails

The pile stays. The event list can print **You can't carry anymore items.** and ** Your bag is full.** That is 50 slots or [carry weight](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Carry-weight).

Drop or use something, or wait until you are stronger, then click again. A click that is more than one tile away is not a pickup — walk closer.

Moving items around inside the bag is on [move and reorder inventory items](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#inventory-move).

<a id="inventory-move"></a>

## Move and reorder inventory items

The bag is a picture, not a list. Icons sit wherever you drop them inside the window. Open it with **F6** or the inventory button on the bottom bar. For the visual guide, see [item drag-and-drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-drag). The bag picture sits on the [inventory panel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Inventory). [Inventory ordering](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-ordering) is the rule page for default pixels, Shift-gather, and logout.

<a id="inventory-move-how-to-move-an-icon"></a>

### How to move an icon

1. Left-click an item and hold.
2. Drag it inside the bag.
3. Release.

The icon follows the mouse. On release it stays at that spot. Helbreath clamps the drop to the bag field (about 170 by 105 pixels). You cannot place an icon outside that rectangle and still keep it in the bag.

New pickups often land on the same default corner (around **40, 30** in the game). Drag them apart so you can see each one.

Icons may overlap. The last one you touched is the one the next click hits.

<a id="inventory-move-stacks"></a>

### Stacks

Consume piles and arrows that share a name sit on **one** icon and print a count (Helbreath uses commas when the number is large). Eat-type potions do **not** merge. [Item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks) is the rule page. Dragging moves the whole stack. You do not split a stack by dropping it on empty bag space.

Two weapons of the same name are two icons. They do not merge.

Helbreath: hold **Shift** when you drop, and every other bag icon with the **same name** jumps to that same spot.

<a id="inventory-move-what-is-not-a-reorder"></a>

### What is not a reorder

- Release **outside** the bag and the item goes to the ground. That is a [drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Drop), not a move.
- Double-click, or drop onto the character window, is use or [equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip).
- Worn gear is not drawn in the bag. Take it off first if you want to place that icon.

The cursor can show the item name while you drag. If the icon snaps back, the move did not take — try again inside the bag.

<a id="equip"></a>

## Equip and unequip

Wearable items leave the bag picture and appear on your figure. Open the bag with **F6** and the character window with **F5**.

<a id="equip-how-to-put-something-on"></a>

### How to put something on

Helbreath: pick the icon up and **drop it on the character window** (or the F5 button). Dropping on your own figure does not wear it. For every target, see [item drag-and-drop](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Item-drag).

Success prints **You equipped Dagger.**. The icon leaves the bag. You see the weapon, clothes, or jewelry on the figure and on the F5 doll. [Inventory display](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Inventory-display) is how to read those two windows. The visual guide sits on the [equipment panel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Equipment).

A potion or Map is not wearable. Double-clicking those is [use](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-item).

<a id="equip-slots"></a>

### Slots

Each piece has one place. Putting a second item in the same place takes the first one off. [Equipment positions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-positions) is the conflict table (two-hand versus shield, Santa costume, right finger versus left).

<a id="equip-why-it-can-refuse"></a>

### Why it can refuse

[Equipment restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Equipment-restrictions) is the full gate list. Helbreath prints a line and leaves the icon in the bag, or wears it then releases it.

The starter **Dagger** is meant to go on. The first-hour sequence is [equip the first items](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-equip).

<a id="equip-how-to-take-it-off"></a>

### How to take it off

Helbreath: grab the piece on the F5 doll (or the worn icon) and drop it **inside the bag**. The event list prints **Item Dagger: equipment has been released.** You cannot release gear while a skill is running (**You can't release equipment while using current skill.**). The full take-off page is [release](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Release).

Worn gear is gone from the bag picture until you take it off. Then place it with [bag drag](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#inventory-move).

<a id="use-item"></a>

## Use an item

Wearable gear is [equipped](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip). Everything else that does work when you activate it is **used**. Open **F6**, then **double-click** the icon. The shared lifecycle — every family, every refuse line — is [use an item](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item).

<a id="use-item-the-starter-kit"></a>

### The starter kit

| Item | What a use does |
| --- | --- |
| **BigRedPotion** | Restores Hit Point |
| **BigGreenPotion** | Restores Staminar Point. Also cures poison |
| **BigBluePotion** | Restores Mana Point |
| **Map** | Opens a location picture. The Map is not used up |
| **RecallScroll** | Spends it and [recalls](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall) you. Wait if you just took a hit |

Helbreath reports potions as **You ate BigRedPotion.** (they are eat-type rows).

An eat-type potion is one icon. A use removes that icon. The matching gauge on the bottom bar moves if you were below maximum. Using a potion at full still spends it. Consume stacks (Gold, arrows) are [item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks).

You cannot use items while dead.

<a id="use-item-when-the-game-asks-you-to-click"></a>

### When the game asks you to click

Some tools are not instant. After the double-click, Helbreath says **Item X: Select a position which you want to use.** or **Select an item which you want to use.** Then click the ground or another bag icon. Right-click cancels that pointing.

Alchemy bowls, anvils, and farm seeds belong later. Hands must be empty for those tools (**Your hands should be free to use this item.**).

<a id="use-item-why-a-use-can-refuse"></a>

### Why a use can refuse

The full refuse table is on [use an item](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item). The first-hour lines are:

- **You can use after using the other item.** — wait; one use at a time
- **You can't use a potion while exchanging.**
- **Item X: Scrolls cannot be used until 10 seconds after taking damage.** — RecallScroll and similar

If nothing prints and the icon stays, you did not land a use. Click the icon, not the bag frame.

Magic from the F7 book is on [cast magic](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#cast-magic), not a bag double-click.

<a id="cast-magic"></a>

## Cast magic

A new character knows **no** spells. **F7** opens the book. Ten tabs read **Circle One** through **Circle Ten**. The visual guide sits on the [magic dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-dialog). For how you click a target, see [targeted magic input](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Targeted-magic). For how a land looks, see [magic effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-effects). Until you learn something, the book says:

**You have not learned any magic.** **You can learn magic at the Wizard Tower in town. To learn a spell you need sufficient gold and INT.**

That is the Helbreath empty-book text.

<a id="cast-magic-learn-one-spell-first"></a>

### Learn one spell first

Walk to the [Aresden](https://github.com/play-helbreath/play-helbreath/wiki/World--Maps) or Elvine Wizard Tower (`wzdtwr_1` / `wzdtwr_2`) when you meet the spell requirements. Citizenship is not required. Talk there and buy a spell. **Magic-Missile** is Circle One. It costs gold and needs Intelligence **18** — more than creation allows — so plan a few levels or a Mage lean.

Success prints **Magic(Magic-Missile): learned!** Failures name gold or INT (**INT must be more than 18 to learn.**).

A magic manual in the bag can also teach a named spell. That is still a [use](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-item).

Named spells sit in the [spell index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spells). For reqInt, see [spell requirements](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Spell-requirements). This page is only how to cast. For f2 / F3 / F4, see [magic shortcuts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-shortcuts).

<a id="cast-magic-how-to-cast"></a>

### How to cast

1. **Tab** into [attack mode](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#combat-mode). Peace refuses with **You can't cast magic in peace mode.**
2. Unequip the **Dagger** and any shield. A wand may remain equipped. **Resurrection** specifically requires keeping its ResurWand equipped ([Resurrection](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resurrection)).
3. Open **F7**. Click a learned spell. The book can show **Casting Probability: N%**.
4. Click the target tile or figure. Some spells are self or empty ground.
5. The figure takes the cast pose. Mana Point drops. **Magic-Missile** costs **8** mana.

You cannot cast while dead or while another [skill](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-skill) is running (**Can't cast while using a skill.**).

A fight target, the two rolls, and what a hit does to a cast are [magic in combat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Magic-in-combat).

If the book is still empty, this sequence has nothing to click. The first-hour route is [learn the first magic or skill](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--First-hour#first-learn).

<a id="use-skill"></a>

## Use a skill

**F8** is the skill list. A new character’s numbers are all **0**. The visual guide sits on the [skill dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Skill-dialog). For how a target is clicked, see [targeted skill input](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Targeted-skill). Weapon skills go up when you fight. Most gathering skills go up when you use the matching tool.

The [skill index](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Magic-skills) names every row. This page is how to **activate** one. There is no skill hotkey ([skill shortcuts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Skill-shortcuts)).

<a id="use-skill-what-you-can-click"></a>

### What you can click

Open F8. Click a **learned** skill name (use-method skills). The event list can say **You are using a skill...** Then you get either:

- **You succeeded in using the ability!**
- **You failed the ability attempt.**

Mastery **0** fails. Helbreath end a zero-mastery use that way.

You cannot start a second skill while one is running.

<a id="use-skill-pretend-corpse"></a>

### Pretend-Corpse

The full pose is [Pretend-Corpse](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pretend-corpse). Success makes you look dead. Regen pauses. Moving or stopping stands you up.

It fails in a fight zone, if a corpse is already on your tile, or if someone is standing on a neighbor tile. At create you do not have that mastery.

<a id="use-skill-skills-that-are-not-a-name-click"></a>

### Skills that are not a name-click

- **Short-Sword**, **Hand-Attack**, **Archery**, and the other weapon rows rise when you hit things with that kind of weapon. Equip the [Dagger](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip) and fight.
- **Mining** is a pickaxe attack on a mineral, in attack mode, with mining mastery above 0.
- **Fishing** and **Farming** start from a rod or seed [use](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Use-item), then a ground click.
- **Magic** (the skill, not F7) is granted the first time you open Gandlf’s shop at mastery **0**. That opens the list; it does not waive [ReqInt](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-study-requirements).

Alchemy is [alchemy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Alchemy). Manufacture is [manufacturing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Manufacturing). Neither is the first hour.

[Casting a spell](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#cast-magic) is F7, not F8.

<a id="ability-shortcuts"></a>

## Magic and skill shortcuts

**F2**, **F3**, and **F4** are Helbreath hotkeys for a saved item or spell. They are not extra windows. Skills on **F8** have no F-key assign. For the visual guides, see [magic shortcuts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Magic-shortcuts) and [skill shortcuts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Skill-shortcuts).

<a id="ability-shortcuts-f2-and-f3-assign-then-fire"></a>

### F2 and F3 — assign, then fire

Each key holds one thing: either a bag item (pressing the key **equips** it) or a learned spell (pressing the key starts that cast).

<a id="ability-shortcuts-assign"></a>

#### Assign

1. Equip or pick the item you want, **or** start a spell from [F7](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#cast-magic) so it becomes the recent choice.
2. Hold **Ctrl** and press **F2** or **F3**.

Success prints **Item(Name): set to [F2].** or **Magic(Magic-Missile): set to [F2].** (F3 uses `[F3]`).

If nothing is recent, Helbreath teaches the keys:

- **There is no item or magic for hotkey selected.**
- **To Equip an item, weapon, or magic in the F2 Key**
- **Cast a spell first then press the [control]-[F2] to set as a hotkey**

(The same three lines use F3 when you pressed F3.)

<a id="ability-shortcuts-fire"></a>

#### Fire

Press **F2** or **F3** without Ctrl.

- An item shortcut runs the equip path. A weapon swap is the usual first-hour use.
- A magic shortcut starts that spell the same way a book click does: [attack mode](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#combat-mode), a wand or empty hands with no shield, enough mana, then a target click.

An empty key prints the same three teaching lines.

<a id="ability-shortcuts-f4-last-spell"></a>

### F4 — last spell

**F4** repeats the last spell you started from the book (or from F2 / F3). Helbreath stores that as you begin a cast. It is not assigned with Ctrl. If you have never started a spell, F4 does nothing useful.

A new character has an empty book, so F4 waits until you learn at the Wizard Tower.

<a id="ability-shortcuts-what-is-not-on-these-keys"></a>

### What is not on these keys

| Want | Use |
| --- | --- |
| Open the book / pick a new spell | **F7** |
| Click a skill name | **F8** — no F2 assign |
| Drink a red potion in the game | **Insert** (Big then small red) |
| Drink a blue potion in the game | **Delete** (Big then small blue) |
| Drink a green potion | [Use it](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-item) from F6. There is no matching Helbreath green hotkey |

The keys do nothing useful while you are typing chat. Finish or **Esc** first. They also do nothing on the front-door screens.

[Essential shortcuts](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Shortcuts) covers F5–F12 and Tab.
