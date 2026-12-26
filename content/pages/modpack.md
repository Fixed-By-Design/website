---
title: The modpack
description: What ships in the Fixed by Design modpack, and a clear line between what the project designed and what it only bundles.
---

The **Fixed by Design modpack** is the distribution. It combines the four first-party mods with a curated set of third-party mods, resource packs, shaders and configuration.

Three variants are planned for every release: **server**, **client** and **full**. The full pack will be what the Modrinth page offers by default.

::warning
The pack is not published yet. Everything below describes what it contains; the download will appear here when it ships.
::

| | |
| :-- | :-- |
| Minecraft | 26.1.2 |
| Fabric Loader | 0.19.2 |
| Mods | 89 |
| Resource packs | 8 |
| Shader packs | 2 |

## Designed by Fixed by Design

These four mods are the project. Everything on this website documents them.

| Mod | Version | What it does |
| :-- | :-- | :-- |
| [Enchantment Overhaul](/features?mod=enchantment-overhaul) | 0.9.0 | The Catalogue, smithing upgrades, enchantment slots, material resistances, anvil and repair rework |
| [Exploration Reloaded](/features?mod=exploration-reloaded) | 0.3.0-beta | Wither Compass teleportation, covered campfire flight stations, the Map Book, fishing, mounts and exploration loot |
| [Fairlands](/features?mod=fairlands) | 0.2.1-beta | Partial keep inventory, bonus hearts, spawn protection, PvP rules, ore progression |
| [Minecarts Overhaul](/features?mod=minecarts-overhaul) | 0.5.0-beta | Copper rails, furnace locomotives, trains, the Dispenser Minecart |

A fifth first-party project, **Bare Bones x Enchantment Overhaul**, is a resource pack adding Bare Bones textures for everything Enchantment Overhaul introduces. Art by LolloNapo.

## Third-party mods

::warning
Everything below is made by other people. Fixed by Design bundles and configures these mods; it did not create them. Credit, licensing and support for each one belong to its own author.
::

**Performance and rendering.** Sodium, Sodium Extra, Reese's Sodium Options, Lithium, ScalableLux, FerriteCore, ModernFix, Krypton, C2ME, VMP, ImmediatelyFast, More Culling, Entity Culling, Dynamic FPS, voxy and Voxy Server Side.

**Visual.** Iris Shaders, Continuity, Entity Model Features, Entity Texture Features, Fancy Entity Renderer, Not Enough Animations, Player Animation Library, LambDynamicLights, Particle Rain, Visuality, 3D Skin Layers, Capes, skin overrides, Cubes Without Borders, Screencopy.

**Audio.** Simple Voice Chat, Sound Physics Remastered, AmbientSounds, Presence Footsteps, Sounds, Raise Sound Limit Simplified.

**Interface and information.** Jade, BetterF3, AppleSkin, Enchantment Descriptions, Effect Insights, Shulker Box Tooltip, Pick Up Notifier, Mod Menu, Controlling, Searchables, More Chat History, Chat Heads, Chat Animation, Centered Crosshair, Gamma Utils, Zoomify, SpeedFOVLimiter, FancyMenu, Melody, Konkrete, DeathLogPlus, Fast IP Ping.

**Inventory and crafting.** Better Recipe Book (Extended), Crafting Tweaks, Mouse Tweaks, InvMove, Lightweight Inventory Sorting, Visual Workbench, Armor Stand Arms.

**Gameplay.** Additional Additions, Horseman, Cut Through, Debugify, NetherPortalFix, Old Combat Mod, Emotecraft.

The wiki page [Bundled Mods](/wiki/bundled-mods) goes through the ones that change how the game plays, what each one actually does, and who made it.

**Libraries.** Fabric API, Fabric Language Kotlin, Cloth Config API, Balm, CreativeCore, Forge Config API Port, Puzzles Lib, Prickle, M.R.U, Text Placeholder API, YetAnotherConfigLib, Language Reload.

## Standing on other people's work

Two projects are not bundled here but are part of why the pack looks the way it does.

**[Aileron](https://github.com/LodestarMC/Aileron)** by ryanhcode and Violunae, and **[Eleron](https://codeberg.org/sindercube/eleron)** by sindercube, are elytra overhauls licensed LGPL-3.0-only. Exploration Reloaded's first elytra rework was a port of their design and, in places, their code, and Cloudskipper still comes from it. Exploration Reloaded is LGPL-3.0-only specifically so it can carry that. Both are excellent on their own and worth installing outside this pack.

**[Fixed Minecraft](https://github.com/GreenJAB/fixed-minecraft)** by green_jab is the MIT-licensed project several exploration systems were originally derived from, used with permission.

## Resource packs and shaders

**Resource packs.** Bare Bones x Enchantment Overhaul, Bare Bones X PvP Pack, Fresh Animations, New Glowing Ores [Border], OreUI Recreation, Translations for Sodium, Vocal Villagers, and a bundled Low Fire pack that lowers the first-person fire overlay.

**Shaders.** Complementary Reimagined and Complementary Unbound. Unbound is preselected but shaders are **off by default**, so a fresh install is not GPU-bound.

## What the pack configures

Beyond bundling, the pack ships configuration that changes how things feel.

**Horses** get step-up, smoother ledges, hitching, a summoning horn, full mining speed while mounted and a mounted HUD, through Horseman.

**Information** is exposed through Jade in toggle mode, covering harvest tools, crop progress, mob breeding, horse stats, storage previews and enchantment power, with text displays, interaction entities and barriers hidden so builds stay clean.

**Audio** uses full occlusion and reverb, with proximity voice chat at 48 blocks and a raised simultaneous-sound cap so dense bases do not drop audio.

**Input** allows walking with any GUI open, including the Catalogue and the Map Book.

The pack ships localised to French with English fallback.
