# Cinematic Tooth 🦷

A cinematic studio scene of a human molar, built in Blender 5.1: glossy enamel, a dark obsidian floor, and a five-light setup with a cinematic camera.

![Preview](preview.png)

## What's in the scene

| Part | Details |
|------|---------|
| Subject | `MolarTooth` (mesh `ToothMesh`) with the `ToothEnamelMaterial` enamel shader |
| Floor | `StudioFloor` with the glossy black `ObsidianFloor` material |
| Camera | `CinemaCamera` aimed with the `CameraTarget` / `ToothTarget` empties |
| Lighting | `KeyLight_Softbox`, `FillLight_Soft`, `RimLight_Cool`, `KickerLight_Warm`, `TopAccent_Cusps` |
| Post | Compositing node tree enabled |

## Usage

1. Install [Blender 5.1](https://www.blender.org/download/) or newer.
2. Open `cinematic_tooth.blend`.
3. Press `F12` to render, or `Ctrl+F12` for an animation.

## Files

- `cinematic_tooth.blend` — the scene
- `preview.png` — sample render

## License

Released under the [MIT License](LICENSE).

## Author
Mohanad Zarfat
