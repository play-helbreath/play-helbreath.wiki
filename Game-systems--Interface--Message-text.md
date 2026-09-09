# Message text

This is **how a line is laid out**. For what a tint means, see [interface colors](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Interface-colors). For the faces, see [fonts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Fonts). For exact message text, see [notifications](https://github.com/play-helbreath/play-helbreath/wiki/Encyclopedia--Tables--Notifications).

For exact send limits, see [chat limits](https://github.com/play-helbreath/play-helbreath/wiki/Reference--Chat-limits). For the first-hour split, see [chat and event messages](https://github.com/play-helbreath/play-helbreath/wiki/Getting-started--Messages). For which path fired, see [action feedback](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Action-feedback).

## What you are looking at

One sentence can appear in more than one place. The **format** changes. The words stay the same.

| Place | Rows | Wrap | Life | Align |
| --- | --- | --- | --- | --- |
| Speech over a figure | **1–3** | **20** letters, then a new row | About **4** s | Centered on that body |
| **F9** History | **8** shown, **80** kept | Fits the box. Next row starts with a space | Until it scrolls off | Left, in the window |
| Upper event stack | **6** | **No**. About **95** letters | **5** s | Left at **10, 10** |
| Lower event stack | **6** | **No**. Same width | **5** s | Left at **10, 322** |
| Chat draft | **1** | Does not wrap. **63** letters | Until you send or cancel | The strip at y **414** |
| **-NPts** / **Critical!** / **SpellName!** | **1** | No wrap | About **1** s. Some wait **650** ms first | Over that body |
| **You have died!** | **2** | Fixed pair | Until you restart | Centered |
| Using-skill line | **1** | No wrap | While the skill runs | Mid-field |
| Dialog body | **1** per row | Clipped to a **15**-pixel box. No wrap | While the box is open | Left, or centered between two x values |
| Top banner | **1** | Full **0–639** strip | While that notice is set | Centered at y **10** |

Nearby **say** is speech plus F9. It does **not** also use the upper stack. Loud channels copy to the upper stack unless F9 is already open.

## Priority

Read pale green with **no** name first. That is the game.

A newer stack line pushes the oldest of **that** stack off. The two stacks do not steal rows from each other.

A float does not hide a stack line. Speech sits higher on the same body than **-NPts**.

**You are using a skill...** is not a stack row. It sits in the middle so you still see both columns.

Substitution is the `%d` and name already in the message string (**You got a Dagger.**, **Restarting game....5**). This page does not invent new wording.

## Truncation

| Surface | Cut |
| --- | --- |
| Speech row | **20** letters, then another row, max **3** |
| Event stack | One row. Extra width is lost |
| Aligned dialog | The 15-pixel rectangle clips the rest |
| Chat draft | Stops at **63** |
| Password | Same width, every letter is `*` |

A missing sprite glyph is a gap, not `?` ([fonts](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Fonts)).
