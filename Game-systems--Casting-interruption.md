# Casting interruption

How an in-progress cast **stops** before it lands, and what that does to mana. The pose clock is [casting delay](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Casting-delay). For exact waits, see [magic delays](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Magic-delays). When the bar would have moved is [mana costs](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mana-costs). A missed success roll is not an interrupt; that is [magic in combat](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Magic-in-combat).

## Before the target is sent

You have picked a name. The pose may still be playing. The next left-click is the target.

| What you do | Result | Mana |
| --- | --- | --- |
| **Esc** (this Helbreath client also uses it) | Pointing ends. **Canceled** | No |
| Right-click stop | Pointing ends. **Canceled** | No |
| Pick another F7 name | Refused while pointing is still on | No |
| Die | No new target. No new pick | No |

A left-click is **not** a cancel. That click **is** the target.

## After the target is sent

The world already has the tile. Walking, Tab-to-peace, or a swing aimed at you does **not** undo the cast. The spell either lands or fails its own rolls.

| What happens | Result | Mana |
| --- | --- | --- |
| You walk after the pose confirm | Target still resolves if it was already sent | Per [mana costs](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Mana-costs) |
| Someone hits you during the pose | You can be injured. The target is not cancelled | Same |
| The target tile is empty or illegal | Many names still spend and then do nothing | Same |
| [Hold](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) or death before a **new** pick | No new cast | — |
| Inhibition-Casting | A new pick never starts | No |

A missed Helbreath success roll, or the hunger / **0** stamina waste, is a **fail**, not a cancel. The pose played. Helbreath spends **nothing** on that fail.

## What will not start

These refuse **before** a target is armed. They are not interrupts of a running cast:

| Line | Why |
| --- | --- |
| **You can't cast magic in peace mode.** | Tab first. Starting a spell Tabs you in |
| **Your hands must be free for casting magic.** | Unequip the Dagger and shield; a wand may remain equipped |
| **Can't cast while using a skill.** | Finish or drop the skill |
