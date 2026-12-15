# Cinema 4D to Unity Art Pipeline

This document defines the handoff between Cinema 4D asset creation and the Unity project. The goal is to make models predictable to import, place, rotate, and reuse.

## 1. Source and export locations

Keep editable Cinema 4D project files outside Unity's `Assets/` directory:

```text
ArtSource/
鈹斺攢鈹€ Cinema4D/
    鈹溾攢鈹€ Environment/
    鈹溾攢鈹€ Furniture/
    鈹斺攢鈹€ Props/

Assets/
鈹斺攢鈹€ Art/
    鈹溾攢鈹€ Models/
    鈹?  鈹溾攢鈹€ Environment/
    鈹?  鈹溾攢鈹€ Furniture/
    鈹?  鈹斺攢鈹€ Props/
    鈹溾攢鈹€ Materials/
    鈹溾攢鈹€ Textures/
    鈹斺攢鈹€ Prefabs/
        鈹溾攢鈹€ Environment/
        鈹溾攢鈹€ Furniture/
        鈹斺攢鈹€ Props/
```

For each asset, hand off:
- Editable `.c4d` source.
- Exported `.fbx`.
- Texture files used by the model.
- A preview image when useful.
- Notes about intended dimensions, pivot, material slots, and special setup.

Only commit source files and assets to this public repository when the creator has the rights to redistribute them. Keep purchased or restricted assets out unless their license explicitly permits public redistribution.

## 2. Shared modeling conventions

Use these conventions as the initial target. Verify them with one test asset before producing a full asset pack.

| Property | Convention |
|---|---|
| Modeling unit | Meters |
| Unity scale | 1 Unity unit = 1 meter |
| Up direction | Y-up |
| Room floor surface | Y = 0 |
| Furniture pivot | At the logical placement point; usually bottom-center |
| Export format | FBX |
| Textures | PNG or another agreed image format |
| Style | Stylized, low-poly, reference-inspired |

Cinema 4D and Unity axis conventions can differ depending on export settings. Do not assume an axis preset is correct: export one simple test model, import it into Unity, and confirm its orientation and dimensions before standardizing the export preset.

## 3. Model preparation

Before exporting an asset:

1. Give the asset and its parts clear names.
2. Set its dimensions to the intended real-world size.
3. Put the pivot at the point around which Unity should place or rotate the asset.
4. Keep independently movable pieces separate.
5. Check normals, smoothing, and shading.
6. Remove hidden construction objects and unrelated cameras or lights.
7. Save the editable `.c4d` source.
8. Record any special requirements, such as transparent materials or animation.

For furniture, a bottom-center pivot is a useful starting convention. For wall-mounted objects, use a pivot that makes placement against the wall predictable.

## 4. Naming conventions

Use consistent, descriptive names. Suggested examples:

| Asset type | Example |
|---|---|
| Furniture model | `SM_Sofa_01.fbx` |
| Environment model | `SM_Wall_North_01.fbx` |
| Prop model | `SM_TableLamp_01.fbx` |
| Base-color texture | `T_Sofa_01_BaseColor.png` |
| Normal texture | `T_Sofa_01_Normal.png` |
| Unity material | `MAT_Sofa_Fabric_Beige` |
| Unity prefab | `PF_Sofa_01` |

Keep the names of the source file, FBX, textures, material, and prefab related so the handoff is easy to understand.

## 5. FBX export

Use FBX as the default model interchange format.

- Export only the intended objects.
- Export geometry and normals.
- Preserve useful material assignments or material slots.
- Keep texture files organized separately.
- Do not rely on Cinema 4D-only procedural shaders reproducing exactly in Unity.
- Use the same tested export preset for later assets.
- Verify scale and axis conversion in Unity.

The exact FBX export options can vary by Cinema 4D version and project setup. Treat the first test import as the source of truth.

## 6. Unity import

1. Place the FBX in the matching `Assets/Art/Models/` category.
2. Place its textures in `Assets/Art/Textures/`.
3. Select the FBX and inspect its Model import settings.
4. Check scale, orientation, normals, mesh settings, and material slots.
5. Create Unity materials using URP-compatible shaders, such as `Universal Render Pipeline/Lit`.
6. Assign textures and tune material properties in Unity.
7. Drag the model into a test scene and verify its dimensions, pivot, shading, and appearance.
8. Create a reusable prefab in the matching `Assets/Art/Prefabs/` category.

Do not compensate for an incorrect export with unexplained per-instance rotations or scales. Correct the source or export preset where possible.

## 7. Material and texture notes

Common maps include:

| Map | Purpose | Import guidance |
|---|---|---|
| Base Color / Albedo | Surface color | Usually sRGB |
| Normal | Surface detail | Set texture type to Normal Map |
| Metallic | Metallic response | Linear data |
| Roughness | Surface roughness | Convert or map to the shader's smoothness workflow |
| Ambient Occlusion | Crevice shading | Linear data |

Check the target Unity shader's expected channels and smoothness convention. Do not assume every pipeline packs maps identically.

## 8. Furniture placement requirements

Furniture will be moved and rotated by the game. For placement-ready furniture:

- Keep each furniture item as a separate model/prefab.
- Use a stable, intentional pivot.
- Keep the mesh dimensions close to the intended footprint.
- Avoid including floor or room geometry in a furniture model.
- Provide approximate width, depth, and height in meters.
- Note whether the item is allowed to rotate freely or should snap to 90-degree increments.
- Note whether the object can be placed against a wall or on top of another object.

The Unity placement system will own grid snapping, collision checks, and runtime rotation. Those behaviors should not be baked into the model.

## 9. Asset handoff checklist

- [ ] Editable `.c4d` source saved.
- [ ] FBX exported.
- [ ] Textures included and named.
- [ ] Intended dimensions documented.
- [ ] Pivot placement checked.
- [ ] Orientation checked in Unity.
- [ ] Normals and shading checked.
- [ ] URP material created and tested.
- [ ] Reusable prefab created when appropriate.
- [ ] Unity `.meta` files retained in version control.
- [ ] Redistribution rights confirmed for every included asset.
