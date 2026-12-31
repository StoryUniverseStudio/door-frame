# Door frame: notes for AI agents

One adjustable pressed steel door frame for Blender, that wraps round a wall. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Door frame.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Door frame.blend", link=False) as (src, dst):
    dst.objects = ["Door frame"]
frame = dst.objects[0]
bpy.context.scene.collection.objects.link(frame)

modifier = frame.modifiers["Door frame"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Door width"]).value = 0.813
frame.update_tag()
```

## What to rely on

- **Origin:** the middle of the opening, on the floor, level with the front of the wall. The front faces -Y.
- **The hole in the wall** should be about 32 mm wider than the door.
- **Material slots:** `Paint`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **No hinges or strike plate yet.**

## Change it

The script is `door-frame/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render both sides, and look at the gap round a door, at all three detail levels.
