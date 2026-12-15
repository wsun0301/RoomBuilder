# RoomBuilder

RoomBuilder is a 3D room-decoration game built with Unity and the Universal Render Pipeline (URP). Players will be able to arrange furniture and decorations in a room and rotate the room view in 90-degree increments.

## Project setup

- **Unity Editor:** 6000.6.4f1 (use the version recorded in `ProjectSettings/ProjectVersion.txt`)
- **Render pipeline:** Universal Render Pipeline (URP)
- **Current starter scene:** `Assets/Scenes/SampleScene.unity`

Open the repository folder through Unity Hub. Let Unity resolve packages and finish importing assets before editing the scene.

## Repository layout

- `Assets/Art/Models/` 鈥?FBX models exported from Cinema 4D.
- `Assets/Art/Materials/` 鈥?Unity materials, using URP-compatible shaders.
- `Assets/Art/Textures/` 鈥?Texture maps used by imported models.
- `Assets/Art/Prefabs/` 鈥?Reusable art prefabs.
- `Assets/Audio/` 鈥?Music and sound effects.
- `Assets/Lighting/` 鈥?Lighting assets and profiles.
- `Assets/Scripts/Runtime/` 鈥?Gameplay scripts.
- `Assets/Scripts/Editor/` 鈥?Editor-only tools.
- `Assets/Scenes/` 鈥?Unity scenes.
- `Assets/Settings/` 鈥?Unity and URP settings.
- `Assets/Tests/` 鈥?Automated tests.
- `Assets/UI/` 鈥?UI assets.
- `ArtSource/Cinema4D/` 鈥?Editable Cinema 4D source files, kept separate from Unity imports.
- `Documentation/` 鈥?Project and production documentation.

## Art workflow

The 3D assets are authored in Cinema 4D and exported to Unity as FBX files. Keep source files editable, use consistent real-world scale, and check pivots and orientation on a test import before exporting a large batch.

See:
- [Cinema 4D to Unity art pipeline](Documentation/ArtPipeline.md)
- [Project structure and naming](Documentation/ProjectStructure.md)

## Version control

- Commit Unity `.meta` files alongside their corresponding assets.
- Do not commit generated folders such as `Library/`, `Temp/`, `Obj/`, `Build/`, `Builds/`, `Logs/`, or `UserSettings/`.
- Never commit passwords, API keys, or private environment files.
- Only add third-party models, textures, fonts, and audio when their licenses allow redistribution in this public repository.
- For large binary source files, consider Git LFS and check repository size limits.

## Current development scope

The initial target is one customizable room with a low-poly/isometric visual style, a 90-degree rotatable room view, and movable furniture. The initial room blockout and interaction systems will be developed in Unity using placeholder geometry until the Cinema 4D assets are ready.
