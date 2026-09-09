# Heldenian Tutelary Angel

This is what **Tutelary Angel** does during a Heldenian event. For the buy, wear, and blue **F5** totals, see [Angel](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel). For the bag row, see [angel items](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Angel-items). For gail’s click, see [command hall](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Command-hall).

## There is no field guardian

Helbreath does **not** spawn a Tutelary NPC on `BtField`, `HRampart`, or `GodH`. There is no pad, no city side, and nothing you can target.

The only Tutelary you see on those maps is the worn-pendant follower. It is an appearance flag on **you**, not a hire walker ([Heldenian war actors](https://github.com/play-helbreath/play-helbreath/wiki/Events--Heldenian-war-actors)).

## How it appears

Wear **AngelicPandent(STR / DEX / INT / MAG)**. A matching sprite follows you on any map, including the Heldenian trio.

You do **not** need Heldenian on to buy one. Gail’s **Receive a Tutelary Angel** sits on the same **Trade** as target, hire, and flags. It spends **5** leftover Gizon after level **180**.

## What it does on the field

Angel STR / DEX / INT / MAG still add into combat and cast totals. That is the ordinary pendant, not a Heldenian buff.

It does **not**:

- move towers, gates, or deaths
- plant or paint a flag
- change the overlay
- name a winner
- take `/hold` or hunt

Others can see which flavor you wear. They cannot target the sprite.

## How it ends

Unequip, bank, or lose the pendant: the follower leaves. Heldenian end does **not** strip it.

Death on a Heldenian map while the event is on skips the bag pool ([death drops](https://github.com/play-helbreath/play-helbreath/wiki/Game-systems--Death-drops)). The pendant stays with you there. An ordinary-map death can still throw it.
