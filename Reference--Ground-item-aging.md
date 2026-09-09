# Ground-item aging

Ground items have no guaranteed private recovery period. A character who can legally pick up the pile can take it while it is present.

| Event | Result |
| --- | --- |
| Legal pickup | Remove that pile from the ground and add its item to the recipient's inventory. |
| A thirteenth pile is placed on one tile | Remove the oldest of the previous **12** piles. |
| A map or server restarts | Unsaved ground piles can disappear. |
| Timed cleanup | A two-minute lifetime is not guaranteed; disappearance depends on whether the server applies such cleanup. |

Pick up from the tile beneath your character. If another sprite remains after the first pickup, repeat the action. Ground piles do not occupy the tile in the way a living actor does.

See [pickup](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up), [item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks), and [ground-item persistence](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Ground-item-expiry).
