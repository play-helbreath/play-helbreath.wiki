# Scan magic

**Scan** reports the target occupant’s Hit Point and Mana Point on a pale-green game chat line. It does **not** reveal hidden figures. That is [Detect-Invisibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-magic).

Shared click and reach are [spell targeting](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Spell-targeting). The target occupant is [actor-target magic](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Actor-target-magic).

## How you get it

The Helbreath catalogue has **no Scan row**. The wizard tower never sells it. **F7** never lists it. There is no ReqInt, Gold, Circle, or mana number to study.

If a later book, a GM tool, or a test row adds the type, the world still uses the target rules below.

## How you target

Attack mode, a wand or empty hands with no shield, **F7** if the name is there, click a **live occupant**. Empty ground, a corpse, and Pretend-Corpse spend mana (once the target is accepted) and print nothing.

## What you see

Only the caster gets the line. It is a game chat from the game server (pale green, the same channel as other game notices). Helbreath cuts the text at **50** characters.

| Target | Line |
| --- | --- |
| A creature or NPC | ` NPC: Name HP:n MP:n` |
| A player, and you are a GM | ` Player: Name HP:n MP:n.` |
| A player, and you are not a GM | Silent. Mana already gone |
| Protection-From-Magic or Absolute-Magic-Protect. | Silent. Mana already gone |
| Empty target | Silent. Mana already gone |

Helbreath also skips the line when the target is another GM, or when Magic-Resistance wins the ordinary [resist](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Resistance) dice. Circle **9+** can still punch past Protection-From-Magic the usual way.

The target does not change HP or MP. There is no duration.
