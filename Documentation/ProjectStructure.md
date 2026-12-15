# Project Structure and Conventions

This is the planned organization for RoomBuilder. Existing Unity project files and settings should be preserved. Git does not track empty folders, so `.gitkeep` placeholders are used until real content is added.

## Planned layout

```text
RoomBuilder/
鈹溾攢鈹€ ArtSource/
鈹?  鈹斺攢鈹€ Cinema4D/
鈹?      鈹溾攢鈹€ Environment/
鈹?      鈹溾攢鈹€ Furniture/
鈹?      鈹斺攢鈹€ Props/
鈹溾攢鈹€ Assets/
鈹?  鈹溾攢鈹€ Art/
鈹?  鈹?  鈹溾攢鈹€ Models/
鈹?  鈹?  鈹?  鈹溾攢鈹€ Environment/
鈹?  鈹?  鈹?  鈹溾攢鈹€ Furniture/
鈹?  鈹?  鈹?  鈹斺攢鈹€ Props/
鈹?  鈹?  鈹溾攢鈹€ Materials/
鈹?  鈹?  鈹溾攢鈹€ Textures/
鈹?  鈹?  鈹斺攢鈹€ Prefabs/
鈹?  鈹?      鈹溾攢鈹€ Environment/
鈹?  鈹?      鈹溾攢鈹€ Furniture/
鈹?  鈹?      鈹斺攢鈹€ Props/
鈹?  鈹溾攢鈹€ Audio/
鈹?  鈹溾攢鈹€ Lighting/
鈹?  鈹溾攢鈹€ Scenes/
鈹?  鈹溾攢鈹€ Scripts/
鈹?  鈹?  鈹溾攢鈹€ Runtime/
鈹?  鈹?  鈹?  鈹溾攢鈹€ Camera/
鈹?  鈹?  鈹?  鈹溾攢鈹€ Placement/
鈹?  鈹?  鈹?  鈹溾攢鈹€ Furniture/
鈹?  鈹?  鈹?  鈹溾攢鈹€ UI/
鈹?  鈹?  鈹?  鈹斺攢鈹€ Save/
鈹?  鈹?  鈹斺攢鈹€ Editor/
鈹?  鈹溾攢鈹€ Settings/
鈹?  鈹溾攢鈹€ Tests/
鈹?  鈹斺攢鈹€ UI/
鈹溾攢鈹€ Documentation/
鈹溾攢鈹€ Packages/
鈹斺攢鈹€ ProjectSettings/
```

## Folder responsibilities

- `ArtSource/Cinema4D/` 鈥?Editable Cinema 4D source projects. These are kept outside `Assets/` so Unity does not import working files.
- `Assets/Art/Models/` 鈥?FBX models exported from Cinema 4D.
- `Assets/Art/Materials/` 鈥?Unity materials, preferably using URP-compatible shaders.
- `Assets/Art/Textures/` 鈥?Texture maps.
- `Assets/Art/Prefabs/` 鈥?Reusable art prefabs.
- `Assets/Audio/` 鈥?Sound effects and music.
- `Assets/Lighting/` 鈥?Lighting profiles and project-authored lighting assets.
- `Assets/Scenes/` 鈥?Unity scenes. Preserve the existing starter scene until a replacement scene is ready.
- `Assets/Scripts/Runtime/Camera/` 鈥?Camera orbit, 90-degree rotation, and zoom behavior.
- `Assets/Scripts/Runtime/Placement/` 鈥?Placement preview, grid snapping, and validation.
- `Assets/Scripts/Runtime/Furniture/` 鈥?Furniture data and interaction behavior.
- `Assets/Scripts/Runtime/UI/` 鈥?Runtime UI behavior.
- `Assets/Scripts/Runtime/Save/` 鈥?Room save/load behavior.
- `Assets/Scripts/Editor/` 鈥?Editor-only tools and inspectors.
- `Assets/Settings/` 鈥?Existing Unity and URP settings.
- `Assets/Tests/` 鈥?Automated tests and test support.
- `Assets/UI/` 鈥?UI sprites, fonts, and related assets.
- `Documentation/` 鈥?Design and production documentation.

## Naming conventions

| Prefix | Meaning | Example |
|---|---|---|
| `SM_` | Static model | `SM_CoffeeTable_01` |
| `MAT_` | Unity material | `MAT_Wood_Walnut` |
| `T_` | Texture | `T_Wood_BaseColor` |
| `PF_` | Prefab | `PF_CoffeeTable_01` |
| `SCN_` | Scene (optional prefix) | `SCN_MainRoom` |

Use descriptive names, avoid spaces, and keep related source, export, texture, material, and prefab names consistent.

## Unity version control rules

- Keep `.meta` files committed alongside their assets.
- Do not manually delete or regenerate `.meta` files to fix references.
- Prefer moving or renaming assets through the Unity Editor so references can be updated.
- Keep `Packages/manifest.json`, `Packages/packages-lock.json`, and `ProjectSettings/` under version control.
- Keep generated caches and local editor state out of Git.
- Do not add folders or scripts to the project until there is a clear use for them; this structure is a starting convention, not a requirement to create every planned system immediately.
