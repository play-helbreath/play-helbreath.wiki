# Status indicators

This is every **non-bar** mark that stays on the live screen. For the troughs, see [status-bars](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-bars). For what a timed flag does, see [status effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects). For body glows, see [aura effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Aura-effects).

For the chat log, see [chat-log](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Chat-log). For event stacks, see [event-log](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Event-log).

## Shell icons

Left of the six window buttons:

| Mark | Where | When it shows | What it means |
| --- | --- | --- | --- |
| Combat sword | **368, 440** | You are in [attack mode](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#combat-mode) | One frame when [safe-attack](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#safe-attack) is on, another when it is off. Peace draws no sword |
| City-duty icon | **322, 434** | Crusade is event on and you have a duty | Aresden and Elvine use different art. Click opens [event dialogs](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Event-dialogs) |
| Level-up icon | **322, 434** | Unspent [level-up points](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Level-up-points) | Paints over the duty slot. Click does **not** open the F5 spend box on the game. Use **F5** → **Level Up** |

The duty and level-up arts share one square. If you have unspent points, you see the level-up art even during a Crusade. A click there still goes to the duty window if Crusade is on.

Hovering the sword cluster highlights that hit box. **Tab** toggles combat ([combat-mode toggle](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Combat-mode)). **Home** toggles safe-attack ([safe-attack toggle](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Safe-attack)). You cannot toggle either while dead.

The six window buttons to the right light when you point at them. Those are doors, not statuses. They sit later.

The panel art includes a tiny **Helbreath** mark.

## On the playfield

| You see | What it is |
| --- | --- |
| Weapon drawn on your figure | Attack mode. Peace puts it away |
| Yellow **Level Up** | Leftover points. Same pool as the shell icon |
| No body (you or them) | [Invisibility](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects), or Observer |
| Frozen / half-speed step | Ice freeze |
| **Poisoned** on the HP trough | Poison. See [status-bars](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-bars) |

Protects, hold, berserk, illusion, and the rest speak first as [event lines](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages). Nearby players see the glow or the stuck step. **F5 does not list statuses.**

Hunger has no icon. It only prints the starving lines.

## How they leave

| Mark | Goes away when |
| --- | --- |
| Combat sword | You Tab to peace, or you die |
| Safe-attack frame | You press Home, or you die |
| Duty icon | Crusade ends, or you have no duty |
| Level-up icon / yellow label | The unspent-point pool is **0** |
| Poisoned | **Poisoning cured!** |
| Other flags | The vanish line, or [Cancellation](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Status-effects) |

A second spell of the **same** kind does not stack. Wait for the vanish.
