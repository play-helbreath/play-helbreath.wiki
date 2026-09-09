# Frequently asked mechanics questions

Find a concise answer and a link to the relevant rule. For how a system works, see [How Helbreath Works](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--README). For the formula book, see [Game Rules Reference](https://github.com/play-helbreath/play-helbreath/wiki/Reference--README).

For a refuse line, see [error-message index](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Error-messages). For a success message, see [notification-message index](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Notification-messages).

## Character

| You ask | Short answer | Details |
| --- | --- | --- |
| How is max HP calculated? | **3 × VIT + 2 × level + (STR + Angel STR) ÷ 2**. A Blood weapon then cuts **Max ÷ 5**. | [HP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hp-capacity) |
| How is max MP calculated? | **2 × (MAG + Angel MAG) + 2 × level + (INT + Angel INT) ÷ 2**. | [MP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Mp-capacity) |
| How is max SP calculated? | **2 × (STR + Angel STR) + 2 × level**. | [SP capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Sp-capacity) |
| How much can I carry? | **50** piles, and **(STR + Angel STR + level) × 500** raw weight (F5 kilos = raw ÷ 100). Those are two limits. | [Inventory limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Inventory-limits); [carry capacity](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Carry-capacity) |
| Why am I stuck at 19? | A traveler cannot hold **11,874** exp. The world cuts to **11,873** and stays **19**. Grant at city hall. | [Level limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Level-limits) |
| What is the level cap? | Ordinary **180**. More exp becomes Gizon, not 181. | [Level limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Level-limits); [Gizon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gizon) |
| What is leftover / LU? | Unspent level-up points. Spend on F5. The leftover mark does **not** open spend. | [Level-up point table](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Level-up-points) |
| What is SA? | **Home** is safe-attack. A glowing piece is a special ability. Both print SA. | [Glossary](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Glossary); [safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Safe-attack) |
| What is MAG? | The F5 attribute. It is not the F7 book. | [Magic attribute](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Magic-attribute) |

`÷` is integer divide (floor).

## Combat and magic

| You ask | Short answer | Details |
| --- | --- | --- |
| Why can't I cast? | Peace mode. **Tab** or the sword. Starting a learned spell also asks for attack. | [Combat-mode toggle](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Combat-mode) |
| Does Home turn combat off? | No. **Home** is safe-attack. **Tab** is peace / attack. | [Safe-attack toggle](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Safe-attack) |
| How does a swing land? | Attacker hit-ratio pool against target defense. F5 does not print the pool. | [Hit formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Hit-formula); [defense formula](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Defense-formula) |
| What does 1d100 mean? | One die of **1 through 100**, not 0–99. | [Dice notation](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Dice-notation) |
| Is a listed A–B inclusive? | Yes, both ends. A remainder pick is **0 through N−1**. | [Random ranges](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Random-ranges) |
| Why did special ability do nothing? | **Page Up** when ready. | [Special abilities](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Special-abilities) |

## Items, shop, and craft

| You ask | Short answer | Details |
| --- | --- | --- |
| Why is the shop not the catalogue number? | Catalogue × pile, then Crusade **0.9** or Heldenian **×2** (replaces), then a CHR cut. Card text can disagree. | [Item prices](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-prices) |
| Why is the sell quote so low? | Groups **11–50** take half × count. **1–10** use endurance half, then a rare add. Traveler ÷ 2. | [Selling values](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Selling-values) |
| Why did the piece vanish on a miss? | Ordinary stone fail at **+3** and above destroys. Majestic and Angel do not. | [Item-upgrade success](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Item-upgrade-success) |
| Bag full or too heavy? | **You can't carry anymore items.** is the **50** or Max.Load lid. **Try again after removing weight** is kilos only. | [Error-message index](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Error-messages) |
| Why can't I sell this? | Gold, endurance **0**, NFS, or the **12**-row sell lid. | [Selling values](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Selling-values) |
| Why did craft eat the parts? | Crafting fail can spend Merien and Risk. Manufacture and alchemy keep parts on a miss. | [Crafting success](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Crafting-success) |

## Travel and maps

| You ask | Short answer | Details |
| --- | --- | --- |
| Why can't I recall? | This map or this event mode blocks it. Walk or a ticket. | [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall); [map restriction matrix](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Map-restriction-matrix) |
| Why can't I enter that door? | Civilian, traveler, enemy interior, or a level band. The target line names the refuse. | [Map restriction matrix](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Map-restriction-matrix); [event restriction matrix](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Event-restriction-matrix) |
| Why can't I go to the enemy city? | A civilian cannot. Change at city hall. Enemy interiors stay closed. | [Side and citizenship](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Side-citizenship-matrix) |
| Where do I start? | New travelers begin on the starting map, then choose a farm and later a city. | [Starting location](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Character-creation#starting-out) |

When an acquisition or location is unconfirmed, the relevant entry states that limitation.

## Chat and commands

| You ask | Short answer | Details |
| --- | --- | --- |
| Why doesn't `/who` work? | The command normally reports **Total players connected: N.** Some locked states can leave it silent. | [Command quick reference](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Commands) |
| What is `!` versus `/who`? | `!` is shout. `/who` asks the world for a count. | [Shout chat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#shout-chat) |
| Why can't I talk? | Shut-up, observer, or a listen Off toggle. | [Chat restrictions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-restrictions); [chat filters](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Chat#chat-filters) |
| How long is a line? | About **63** letters. | [Chat limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Chat-limits) |

## Keys and the client

| You ask | Short answer | Details |
| --- | --- | --- |
| Where is the key list? | [Controls quick reference](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Controls). For first hour, see [essential shortcuts](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Shortcuts). | Same |
| How do I open the guide map? | Helbreath uses **Ctrl+M** or the F12 **Guide Map** line. **F10** is unused in the game. | [Function-key shortcuts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Function-keys) |
| Does Space attack? | No. Click the target while in combat mode. | [Controls quick reference](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Controls) |
| Can I move with WASD? | No. Use the mouse; typing a letter opens chat. | [Keyboard controls](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Keyboard) |
| The client will not connect. | Login-host boxes, not a game refuse. | [Connection troubleshooting](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Connection-troubleshooting) |
