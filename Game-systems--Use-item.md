# Use an item

A **use** is a bag double-click that is not [wear](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip). The first-hour kit is [use an item](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#use-item). This page is the shared lifecycle: who can be used, what the click asks, what leaves the bag, and every refuse class.

[Categories](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-categories) decide the family. Named effects (recall, slates, tickets, manuals, seeds) stay on their own pages. For family to owner, see [item uses](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Item-uses).

## How you start a use

1. Open **F6**.
2. **Double-click** the icon (not the bag frame).
3. Instant rows fire at once. Pointing rows wait for a second click.

Helbreath **Insert** drinks the first red potion it finds (small, then big). **Delete** drinks the first blue. There is no green key.

You cannot use while dead. The world ignores a use from a corpse.

A worn piece is not used this way. Take it off first ([release](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Release)).

## Who answers a double-click

| Family | What the click does |
| --- | --- |
| Eat (potions, food) | Instant. The icon is gone. **You ate Name.** |
| One-shot use (scrolls, manuals, tickets) | Instant. The icon is gone. **You used Name.** |
| Permanent use (**Map**) | Instant. The icon stays. A location picture opens |
| Target use (dyes, seeds, flags) | Then click a bag icon or a tile |
| Skill tool (rod, pick, bowl, anvil) | Then click a tile, or a craft window opens |
| Equipment | [Equip](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Items-and-abilities#equip), not a use |
| Consume (**Gold**, ores) | Helbreath ignores the click |

Eat is one icon. A use deletes that whole icon, even at a full gauge. Consume and arrow counts are [item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks). Helbreath does not drink Gold.

## Instant success

The matching bar moves only if you were below maximum. A full potion still spends the bottle.

| Line | When |
| --- | --- |
| **You ate Name.** | Eat family |
| **You used Name.** | One-shot use and targeted use that landed |
| **Item Name: exhausted.** | A consume / arrow count hits **0** |

**Map** is not spent. [Recall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Recall), [slates](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Slate), [arena tickets](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Fight-zone-tickets), and the [Bleeding Island ticket](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Special-activities) keep their own target and buff rules.

## When it asks for a second click

| Family | Prompt | Then click |
| --- | --- | --- |
| Skill tool | **Item Name: Select a position which you want to use.** | A ground tile |
| Target use | **Item Name: Select an item which you want to use.** | Another bag icon, or a tile (seeds, flags) |

Right-click cancels that pointing.

Hands must be empty for targeted use and skill tools (**Your hands should be free to use this item.**). A running skill says **You are already using another skill.**

A tool at endurance **0** says **You can't use this item because it is exhausted.** Current versus maximum, and the **−1** on an accepted skill-tool use, are [item durability](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Durability).

Alchemy bowls and smith anvils open a window if you have the skill. Missing Alchemy: **You should learn alchemy skill to use this item.** Missing Manufacturing: **You should learn manufacturing skill to use this item..** (two dots). The bowl mix is [alchemy](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Alchemy). The anvil is [manufacturing](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Manufacturing).

## Delay and one-at-a-time

Eat and one-shot use lock the bag until the server responds (**You can use after using the other item.**). **Insert** / **Delete** use the twin line **You can use after the usage of the other item.**

## Why a use can refuse

| Line | Meaning |
| --- | --- |
| **You can use after using the other item.** | Wait for the last eat / scroll |
| **You can use after the usage of the other item.** | Same lock, from **Insert** / **Delete** |
| **You can't use a potion while exchanging.** | Trade window is open |
| **Item transaction not finished.** | Quantity, give, shop, or craft dialog is open |
| **Item Name: Scrolls cannot be used until 10 seconds after taking damage.** | Recent hit |
| **Your hands should be free to use this item.** | A hand is holding something |
| **You are already using another skill.** | A skill is already running |
| **You can't use this item because it is exhausted.** | Tool endurance is **0** ([item depletion](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Depletion)) |
| **You should learn alchemy skill to use this item.** | No Alchemy mastery |
| **You should learn manufacturing skill to use this item..** | No Manufacturing mastery |
| **You cannot use it right here.** | Slate on a Heldenian map |
| **You're already using another slate.** | A slate buff is already on |

If nothing prints and the icon stays, the click missed the sprite, the family ignores use (**Gold** in the game), or you are dead.
