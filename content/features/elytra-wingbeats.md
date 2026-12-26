---
title: Elytra Wingbeats
summary: Elytra glide everywhere. In the End, where they come from, they can also beat their wings.
category: elytra
pillar: exploration-navigation
mod: exploration-reloaded
status: stable
since: "0.5.0-beta"
featured: true
order: 5
vanilla: Elytra flight ends at firework rockets. Once you have a gunpowder farm, flight is holding right click in a straight line at a fixed speed, indefinitely.
problem: Rockets delete route planning. Terrain stops mattering, distance stops mattering, and every transportation system you might have built becomes irrelevant the moment the elytra comes out.
solution: Rockets give no thrust. In the Overworld and the Nether, elytra are true gliders. In the End, press Space in flight to beat your wings, rise a couple of blocks and sink back into the glide.
tags: [elytra, flight, end, wingbeat, cloudskipper]
related: [map-book]
wiki: [/wiki/elytra-flight]
decisions: [/design/why-elytra-beat-their-wings-in-the-end, /design/why-rockets-no-longer-power-elytra]
credits:
  - name: Aileron
    author: ryanhcode and Violunae
    url: https://github.com/LodestarMC/Aileron
    license: LGPL-3.0-only
    note: Cloudskipper comes from Aileron, as did the campfire flight this system replaced.
  - name: Eleron
    author: sindercube
    url: https://codeberg.org/sindercube/eleron
    license: LGPL-3.0-only
    note: The Fabric rewrite of Aileron that the first version was built on.
details:
  - label: Where it works
    value: The End only. Elsewhere the wings flutter without lifting you
  - label: Rhythm
    value: One beat every 1.2 seconds
  - label: Lift
    value: About 2 blocks per beat when looking level
  - label: Level flight
    value: About 18 blocks per second while beating in rhythm
  - label: Rockets
    value: No thrust in any dimension, only a trail of smoke
---

## What changed

Elytra glide. That is all they do in the Overworld and the Nether, so height has to come from a mountain, a tower or a cliff. Firework rockets lit in flight leave five seconds of signal smoke and push nothing.

In the End, elytra are home. Press **Space** in mid-flight and the wings beat: they rise, sweep down and lift you, then settle while you sink back into the glide.

## Why only in the End

Whole islands float over the void there. Something holds them up, and elytra grew in that same place, so their wings know how to push against it.

The game shows this instead of telling you:

- In the End, each beat stirs violet particles under the wings.
- Anywhere else, the wings only flutter. They try, and the air gives them nothing.
- The **Native Skies** advancement sits next to the vanilla elytra one and hints at where to go.

## Flying in rhythm

A beat gives a short push, then the wings need 1.2 seconds to recover. Beat steadily and you stay up. Stop and you glide down like anywhere else.

Climbing costs speed. Look slightly down and you cruise at around 20 blocks per second. Look 20 degrees up and you climb well, but slow to about 8. Look too steeply and you stall.

The wings show the timing. When they are back in their glide pose, you can beat again. A dot on screen says the same thing, in first and third person, and other players see your wings move.

## Cloudskipper

**Cloudskipper I to III** returns part of the drag your glide is losing above y=100, up to its maximum around y=230. It works in every dimension and makes long glides longer.

Smokestack, the other elytra enchantment, is gone with the campfires it relied on. Existing worlds clean themselves: gear loses only Smokestack, and a book that held nothing else becomes a plain book.

::tip
**X** folds your wings instantly mid-air. Both keys can be changed in the controls.
::

## Gamerule

| Gamerule | Default | Effect |
| :-- | :-- | :-- |
| `firework_boosts_flight` | false | Set true to restore vanilla rocket propulsion |
