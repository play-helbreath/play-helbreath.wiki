# Ground-item persistence

A dropped item remains on its tile until it is picked up, removed by the map's cleanup behavior, or displaced by an overflowing pile stack. Do not rely on an unattended item remaining available indefinitely.

A tile can hold up to **12 item piles**. Adding a thirteenth removes the **oldest** pile. Several sprites can therefore occupy one tile, and picking up the visible item may reveal another beneath it.

An ordinary two-minute disappearance is not guaranteed. Pickup, tile-stack overflow, and a server or map restart can remove an item independently of any timed cleanup.

The map permits anyone who meets the [pickup rules](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Pick-up) to take the item; elapsed time does not transfer an exclusive ownership period. See [ground-item rules](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Ground-item-aging) and [item stacks](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Item-stacks).
