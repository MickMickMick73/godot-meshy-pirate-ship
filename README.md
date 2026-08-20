# Meshy large pirate ship (Godot)

Textured GLB of a large pirate ship, exported from Meshy AI. Drop-in for Godot 4.

**Repo:** https://github.com/MickMickMick73/godot-meshy-pirate-ship  
**Visibility:** public

Meshy-licensed export — not a Mix-owned original mesh. Use under Meshy’s licence for the account that generated it.

## File

| Path | Source |
|------|--------|
| `pirate-ship-textured.glb` | `Meshy_AI_A_large_pirate_ship_w_0820000110_texture.glb` (~81 MB) |

## Clone

```bash
git clone https://github.com/MickMickMick73/godot-meshy-pirate-ship.git
```

## Godot 4

1. Copy `pirate-ship-textured.glb` into the project (e.g. `res://ships/pirate/`).
2. Let Godot import, then open the `.glb` as a scene.
3. If it looks unlit: Import dock → enable materials → Reimport.
4. Scale / collision: add a `StaticBody3D` or `AnimatableBody3D` to the imported root; Meshy meshes rarely ship with gameplay colliders.

GitHub will warn that the GLB is over 50 MB. It is under the 100 MB per-file hard limit, so Git LFS is not required.
