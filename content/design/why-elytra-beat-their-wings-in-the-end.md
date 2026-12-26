---
title: Why elytra beat their wings in the End
summary: Campfire flight kept rockets out but was not fun to use. Elytra are now gliders everywhere, and powered only in the dimension they come from.
decidedOn: "2026-12-26"
systems: [elytra, exploration, end]
features: [elytra-wingbeats, copper-rails]
---

## Problem

Taking the thrust out of rockets was the right call. Replacing it with campfires was not.

Campfire flight asked you to build a pad, crouch, wait and release. After several months of testing, the verdict was plain: it is not much fun. A lone campfire carried in a pocket also did most of what a large hearth was meant to do, so the infrastructure it hoped for was easy to skip.

## Constraints

**Rockets stay fireworks.** Free, unlimited thrust in every dimension is what erased roads, rails and horses.

**Elytra stay a reward worth chasing.** They come late, and they should feel like it.

**No lesson required.** Hearth power had to be read about. The replacement has to be understood by flying.

## Considered solutions

**Tune the campfires.** Faster charging or stronger launches would leave the same routine in place: stop, crouch, wait.

**Glide only, everywhere.** Simple and fair to other transport, but it turns the End's best reward into a parachute.

**Give the End its thrust back.** A strong push on a key press worked, but it felt like a rocket without the rocket.

**Beat the wings, in the End only.** A small lift, a pause, another beat. Flight becomes a rhythm, and only where it belongs.

## Decision

Elytra are gliders in the Overworld and the Nether. In the End, Space beats the wings. Each beat lifts you about two blocks, then the wings need 1.2 seconds to settle.

The place explains the rule. Entire islands float in the End, and elytra come from there, so their wings push against whatever holds those islands up. Violet particles mark each beat. Outside the End, the wings flutter and find nothing.

Climbing costs speed, and height can be traded back for it. There is no charge, no fuel and no structure to build.

## Consequences

**The End has its own way of moving.** Crossing the void between islands is now a skill rather than a stack of rockets.

**Height matters again elsewhere.** In the Overworld, a mountain or a tower is the only way to go far on wings.

**Long trips need other transport.** Rails, horses and boats keep a role that no elytra can take from them outside the End.

**Smokestack is gone.** It stored campfire charges and had no purpose left. Existing worlds remove it on their own.

**The switch remains.** `firework_boosts_flight` still restores vanilla propulsion for servers that want it.
