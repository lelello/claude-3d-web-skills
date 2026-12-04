---
name: blender-3d-assets
description: Use when making 3D models, scenes, dioramas or renders in Blender (via mcp-for-blender or headless bpy) for websites, games or selling — workflow, photo-matching, GPU batch rendering and web export rules.
---

# Blender 3D assets

## Where Blender runs

- **Your own Blender via mcp-for-blender** (`uvx mcp-for-blender` + the add-on): best for interactive modelling. Check `get_addon_status` first; if it can't connect, open Blender → N panel → MCP for Blender → Connect. In safe mode scripts can't use numpy, `open()` or load external .blend files — build procedurally with bpy/bmesh.
- **Headless bpy** (`pip install bpy==5.3.0`, Python 3.13): for scripted builds and drafts without a GPU. Cycles on CPU is slow — keep drafts ≤ 480 px and ≤ 16 spp + denoise; do final renders on a GPU.
- **GPU batch rendering on a real machine:** build each scene as its own `.blend` (camera, final resolution, Cycles GPU, ~256 adaptive spp, OpenImageDenoise with albedo+normal, images packed), then run one script: `blender -b -P render_all.py -- <scenes_dir> <out_dir> [--skip-existing] [--only a,b] [--samples N]`. Enable OptiX programmatically (fallback CUDA). First frame is slower — kernels compile once.
- If Blender renders suspiciously slowly, check *Preferences → System → Cycles Render Devices* — it may be rendering on the CPU.

## Rules

- Each task in a **new scene**; never overwrite the user's files — `save_as_mainfile(..., copy=True)` into the project folder.
- Small steps, print results, look at the viewport/render often.
- Quality: applied bevels on hard edges, clean topology, origin at the base centre, **real-world dimensions in metres**. Buildings sit on levelled ground with a foundation. Nothing floating, no intersections, no z-fighting — check from every camera.
- Materials for the web: Principled BSDF only (base/metal/rough/emission/alpha) — complex node trees don't export. Use vertex colours (COLOR_0) for terrain tints.
- Glass looks dark in Eevee previews — in three.js use `MeshPhysicalMaterial` (transmission/ior/thickness). Smoke/translucent parts: `transparent`, `depthWrite:false`.

## Matching a photo or drawing ("rebuild this in Blender")

Never block it out in cubes and compare once at the end.
1. **Analyse in writing first:** silhouette, proportions, camera angle, materials (metal/plastic/rubber, roughness), a 5–8 colour palette, unique details.
2. **Set the camera like the reference** before adding details.
3. **Three layers:** silhouette → panels/recesses/ribs → small details (screws, cables, decals). Name every part.
4. **Compare loop:** after each layer render from the same camera → list up to 5 differences → fix → repeat (up to 3 rounds). Make a side-by-side "reference | render" image.
5. When the reference is an SVG/illustration, parse it (colours, pattern tiles, proportions) and drive the generator from it so the 3D version stays faithful.

**Tracing a side photo:** threshold the silhouette (OpenCV), split into part zones, `findContours` + `approxPolyDP`, scale to millimetres from a known length, extrude each zone as a curve, and project the photo back as UVs so the sides carry the real texture.

## Web export

```python
bpy.ops.export_scene.gltf(filepath="x.glb", export_format='GLB', use_selection=True,
                          export_apply=True, export_yup=True)
```
Then: `gltf-transform optimize in.glb out.glb --compress meshopt --texture-compress webp --join false --instance false --flatten false --simplify false`. Budgets: prop ≤ 40k tris, diorama ≤ 80k, whole site scene ≤ 300k / ≤ 10 MB before compression. Bake a studio environment (equirect camera, softboxes, Cycles ~48 spp, 2048×1024 `.hdr` + small `.jpg`) for reflections.

## Useful repos

| Repo | Licence | Use |
|---|---|---|
| `KhronosGroup/glTF-Blender-IO` | Apache-2.0 | glTF exporter docs |
| `donmccurdy/glTF-Transform` | MIT | compress GLB |
| `domlysz/BlenderGIS` | GPL | real terrain + satellite imagery |
| `s-leger/archipack` | GPL | parametric walls, windows, roofs, stairs |
| `nortikin/sverchok` | GPL | node-based parametric modelling |
| `alicevision/Meshroom` | MPL-2.0 | photogrammetry from photo series |
| `VAST-AI-Research/TripoSR`, `microsoft/TRELLIS` | MIT | AI image → 3D (check output quality) |
| `arjun988/blender-skills` | MIT | 94 agent skills for Blender work |

GPL add-ons don't make the models you create GPL. AI generators have their own output licences — read them before commercial use. Don't use real brands or logos in models you sell.
