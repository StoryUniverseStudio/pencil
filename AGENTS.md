# Pencil: notes for AI agents

One adjustable six-sided wooden pencil for Blender, that gets shorter and blunter with use. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Pencil.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Pencil.blend", link=False) as (src, dst):
    dst.objects = ["Pencil"]
pencil = dst.objects[0]
bpy.context.scene.collection.objects.link(pencil)

modifier = pencil.modifiers["Pencil"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Length"]).value = 0.1
getattr(modifier.properties.inputs, ids["Rubber left"]).value = 0.3
pencil.update_tag()
```

## What to rely on

- **Origin:** under the middle, on the table. The point is towards -X.
- **Material slots:** `Paint`, `Wood`, `Lead`, `Metal`, `Rubber`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **To put one in a pot,** turn it so that +X points up.

## Change it

The script is `pencil/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render both ends close up, at all three detail levels.
