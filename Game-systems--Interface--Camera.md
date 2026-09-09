# Camera

This is how the [viewport](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Viewport) follows you. The cut itself is still 640×427.

The ordinary camera remains centered on your character. For all mouse gestures, see [mouse controls](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Mouse).

For status bars, see [status-bars](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Status-bars).

## What the view follows

In ordinary play the camera stays on **you**. You sit about **ten** tiles from the left edge and **seven** from the top. The view eases when you walk. It does not snap each step.

A map change, or the first land after Play, jumps to that same offset at once.

You cannot look past the last map tile. Empty space beyond the map boundary is not a room you can pan into.

There is **no** everyday restore key. Stop walking and the ease finishes on you.

## What you cannot do in the game

A living character cannot drag the world. Right-click is a [turn](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Movement-and-combat#turn-face) or a stop, not a pan. The mouse at a screen edge does nothing.

Walk toward what you want to see, or open the [guide map](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Guide-map). That square is a telescope, not this camera.

## Shake

Some large spells jitter the view for a moment. The ease then puts you back. That is not a target you chose.

## Observer Mode

A server-granted watch is the only Helbreath pan. The event list prints **Observer Mode On. Press 'SHIFT + ESC' to Log Out...** Push the mouse to a screen edge to slide. The host must accept that look. Ordinary play on `default` never opens it.

The pointer becomes a five-dot mark. Your body is not drawn for other people.
