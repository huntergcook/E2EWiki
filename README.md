# Enigmatica 2: Expert Field Wiki

A single-page wiki for the Enigmatica 2: Expert modpack (pack 1.93a, Minecraft 1.12.2): items, recipes, mods, mod guides, progression gates, the field guide and gear references.

Live site: https://huntergcook.github.io/E2EWiki/

## What's in it

- **Items and recipes:** E2E's scripted recipes, plus the standard crafting and furnace recipes as loaded on a real E2E server (read with CraftTweaker's `/ct recipes` dump), so most items show how they're made.
- **How to get it:** every item page starts with a short summary of the ways to get the item: craft, smelt, mine (with Y levels and dimensions), mod machine or ritual, mob drop, loot chest or fishing. It is built from the server's recipes, loot tables, the pack's world-generation data, IC2 and Ender IO recipe files and the pack authors' own notes.
- **Names and icons** taken from the installed mod jars' language files and textures.
- **Ore dictionary groups** checked against the server's `/ct oredict` dump.

Items made only in machines, altars or rituals (Botania, Blood Magic, Astral Sorcery, Thermal and similar) may still show no recipe, because those aren't part of the crafting or furnace dump.

## How it's built

Everything is in `index.html`: the page script, the data (a JSON block with `id="data"`) and the icon atlas (a lossless WebP inlined as a data URI). There is no build step and nothing loads from other hosts.

`.nojekyll` tells GitHub Pages to serve the file as-is.
