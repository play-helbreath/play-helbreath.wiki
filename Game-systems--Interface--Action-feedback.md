# Action feedback

This is **how the screen tells you** a click worked or failed. The message references list the exact displayed wording. For where text lands, see [chat and event messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages). For wrap and life, see [message text](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Message-text). For the gesture list, see [mouse controls](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Mouse).

## The paths

| Path | How long | What it confirms |
| --- | --- | --- |
| Pose on a figure | One motion | Walk, swing, cast, pickup, death |
| Float over a figure | About a second | **-NPts**, **Critical!**, **SpellName!** |
| Speech over a figure | About **4** s | What that person said |
| [Event stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Event-log) | About **5** s | Results, refuses, loud talk |
| [F9 History](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-log) | Until it scrolls off | Talk to reread |
| [Status bars](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-bars) | Until the number changes | HP / MP / SP now |
| [Status indicators](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-indicators) | Until the mode ends | Sword, duty, unspent LU |
| [Cursor](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Cursors) | While you point | What the next click is |
| [Target marks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Target-indicators) | While you point | Who or which tile |
| Query box | Until you click | NPC Talk, drop confirm |
| Sound | A short clip ([sound effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Sound-effects)) | Hit, open window, refuse |

Silence can still be an answer: a gate failed and printed nothing (short mana on a Helbreath shortcut, an unseen enemy).

## Common outcomes

| You did | Success | Failure |
| --- | --- | --- |
| Walk / run | Figure steps. SP trough if you run | Blocked tile. Stay put |
| Swing | Attack pose. **-NPts** or **Critical!**. HP trough on them | Pose and a miss, or a walk if too far. Peace / safe-attack refuse |
| Cast | Cast pose. Nearby **SpellName!**. MP trough | **Your hands must be free…**, **Can't cast while using a skill.**, or silence if mana is short |
| Pick up | **You got …** | **You can't carry anymore items.** Pile stays |
| Equip | **You equipped …** Icon leaves F6 | Restriction line. Icon stays |
| Use / eat | Pose or vanish. Gauge moves | Dim icon, or a pale-green refuse |
| Talk (NPC) | Query box by the pointer | Out of range. No box |
| Send chat | Speech + F9 | Shut-up, or the line stays local |
| Log Out | **Logging out...N** | Click again. **Logout count stopped.** |

For damage floats, see [damage resolution](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Damage-resolution). For cast timing, see [casting delay](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Casting-delay). For groups of messages, see [notifications](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Notifications).

## Delay

A swing or cast **pose** is the wait. The cursor can go hourglass while a spell is still winding up, then blue or red for the target click.

A skill prints **You are using a skill...** mid-field until it ends.

Logout and Restart counts are numbers on the event list, not a second box.

## Resource and range

The troughs move when HP, MP, or SP change. A short HP trough, or **Warning! HP is very low. Danger!!**, is the low-HP warn.

Too far for a melee swing is a **walk**, not a miss line. A spell target outside the awareness window is ignored. Mana does not move.

## Permission

Peace, safe-attack, dead, held, bag full, and shut-up all refuse. Most print pale green. Some are silent. The sword cursor can still show when a click will not injure.
