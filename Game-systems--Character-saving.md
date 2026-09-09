# Character saving

There is no Save button. The world writes your character when a session ends cleanly, when you change game server, and (after you have actually entered) when the connection drops. [Log Out](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--System-menu) is the player-facing way to force that write.

## When a write happens

| Moment | What is stored |
| --- | --- |
| **F12 Log Out** finishes the 11-second count | Full character, then you see the roster |
| The client drops after you are in the world | Same logout write. For the visual box, see [connection-lost](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Connection-lost) |
| You change game servers | A save, then the next game server loads it. See [server changes](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Server-changes) |
| You drop **before** the world finishes entering you | **Nothing.** That session is not written |

A forced logout from outside (**You are forced to logout from outside.**) also writes once the count ends. You cannot cancel that count.

A server-shutdown notice tells you to leave on purpose: **You have to logout now to save your data safely.** After shutdown starts, further bag moves can be lost. For the visual guide, see [shutdown dialog](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Shutdown-dialog).

Helbreath names an auto-save clock in the server, but the game does not tick it. Do not wait for a silent mid-fight save.

There is no **Game saved.** line on a successful write.

## What the file holds

The next login restores what the last write contained:

- Name, [appearance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Appearance), city, level, [experience](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Experience)
- The six attributes, leftover [LU](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Level-up-points), [Gizon](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Gizon)
- Hit Point / Mana Point / Staminar Point / hunger
- Bag, worn gear, bank piles, and [F6 icon positions](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Inventory-ordering)
- [Skill](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Skill-mastery) percents and [spell](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Learning-magic) bits
- Map and tile (unless a later death or recall overwrites them)
- The held [mission](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Quest-journal#quest-accept) (row, remain, prize slot, completed flag).

## What can still be at risk

- The last minutes of a Helbreath session if the game closes unexpectedly before entry finishes
- Moves you make after a shutdown notice

- Stock experience that has not flushed (about 10 seconds) if the write happens first

Death and Restart are not “unsaved.” They write the dead or restarted state. What you keep is the death page.
