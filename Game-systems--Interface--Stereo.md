# Stereo positioning

This is **left and right**. For how far a clip carries, see [audio distance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Audio-distance). For which clip plays, see [sound effects](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Sound-effects).

## What you are looking at

A world one-shot is panned from the **center of your view**. East is the right ear. West is the left. North and south do **not** move the pan.

The step is **1000** pan units per tile east or west. About **10** tiles is hard right or hard left.

| Source | What you hear |
| --- | --- |
| On your column | Centered |
| Two tiles east | A little right |
| Far east edge | Hard right |
| Far west edge | Hard left |
| Same column, north or south | Still centered. Only quieter if it is far |

The pan is taken when the clip **starts**. Walking does not slide a running play from left to right.

Two bursts can sit in different ears at once. They do not average to center.

## What stays centered

| Source | Why |
| --- | --- |
| BGM | No tile |
| Rain **E38** | No tile |
| UI **E14**, eat, bump, fail, victory voices | Those calls pass pan **0** |
| Menus | Silent, then a centered tick |

A name hover is silent in both ears.
