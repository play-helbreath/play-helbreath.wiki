# Sound effects

This is a **one-shot clip**. For music, see [music](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Music). For the rain loop, see [ambient audio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Ambient-audio). For how far a source carries, see [audio distance](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Audio-distance). For left-right, see [stereo positioning](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Stereo).

**F12** **Sound** and volume sit on the [system menu](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--System-menu).

## What you are looking at

Clips live under `sounds\` as three banks:

| Bank | Files | What they are |
| --- | --- | --- |
| **C** | `C*.wav` | Character: bump, eat, miss, bow, victory voices |
| **E** | `E*.wav` | World and UI: clicks, gold, magic bursts, window open |
| **M** | `M*.wav` | Loaded. Helbreath live draws do **not** play this bank |

Every play is one shot. For the rain file **E38** is the exception: that loop, see [ambient audio](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Ambient-audio).

**Sound** Off, or no audio device, mutes every clip. **Music** Off does not.

Volume is the F12 **Sound Volume** marker (**0–100**, default **100**). Distance then makes a far clip quieter, and can drop it entirely (later: audio distance).

## Families

| You did / saw | Bank | What you hear |
| --- | --- | --- |
| Click a dialog or F12 row | **E14** | Short UI tick. Distance is treated as nearby |
| Gold pile appears | **E12** | Coin. Uses the pile’s tile |
| Bow shot | **C4** | The flying arrow |
| Magic burst / land | **E** (several ids) | The spell light’s family. Fire, ice, and bolt names share a few clips |
| Walk into a closed tile | **C12** (male) / **C13** (female) | A bump grunt |
| Eat food | **C19** (male) / **C20** (female) | A chew |
| **\* Failed! \*** float | **C17** | A miss / fail |
| War-victory text | **E23** plus **C21** and **C22** | Fanfare stacked on two voices |
| Connection lost / many refuses | **E14** again | Same tick as a click |

A swing that lands is the magic or weapon clip on that target, not a second UI tick. A silent gate can still be a refuse ([action feedback](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Interface--Action-feedback)).

The same cue can start again before the last play ends. There is no queue and no “only one E14 at a time” lock.

## What does not play a clip

| Event | Sound |
| --- | --- |
| Menu screens | Silent except later clicks that use **E14** |
| Music On / Off | Event line only. No extra clip |
| Snow start | Re-picks BGM. No snow one-shot |
| Hover a name | Silent |
