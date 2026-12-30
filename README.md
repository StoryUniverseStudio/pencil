# Pencil

One adjustable six-sided wooden pencil for Blender, that gets shorter and blunter with use.

![A long yellow pencil and a used one](images/preview.jpg)

- **New or used:** set the length, the point and how much rubber is left
- **Real parts:** painted wood, sharpened cone, lead, ribbed metal band and rubber
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Pencil.blend`, or append the **Pencil** object to your scene. Select it and change the settings in its **Pencil** modifier.
2. **For a ready-made one,** append it from the Hero, Standard or Background file.
3. Replace the placeholder materials: **Paint** goes with [Plastic](https://github.com/StoryUniverseStudio/plastic), **Wood** with [Pine wood](https://github.com/StoryUniverseStudio/wood-pine), **Lead** and **Rubber** with [Plastic](https://github.com/StoryUniverseStudio/plastic), and **Metal** with [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

It lies along X. The origin is under its middle. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Length | It gets shorter as it is used |
| Width | Side to side |
| Sharp | Lower for a blunt point |
| Rubber left | How much of it is left |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Paint, Wood, Lead, Metal, Rubber | The materials |
| Detail | Hero, Standard or Background |

## Ready-made

| Object | Size | What it is |
|---|---|---|
| Pencil 190 | 194 mm × 8 mm × 8 mm | New |
| Pencil used | 117 mm × 8 mm × 8 mm | Short, blunt and well rubbed |

Sizes are X × Y × Z.

Names, sizes and origins match in every file, so you can swap one level for another.

## Where the design comes from

It's 7½ inches long, a common size. The details are estimates. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Rebuilding it

From this folder, run:

```
blender -b --factory-startup --python-exit-code 1 -P source/build.py
```

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Plastic](https://github.com/StoryUniverseStudio/plastic), [Pine wood](https://github.com/StoryUniverseStudio/wood-pine) and [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
