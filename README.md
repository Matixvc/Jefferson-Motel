# Jefferson Motel

**Academic environment recreation · Environment Art & Technical Art**

[Español](README.es.md) · [Technical breakdown](docs/technical-breakdown.md) · [Credits](docs/credits-and-provenance.md)

Jefferson Motel is a university project exploring an interior environment and its Blender-to-Unity asset pipeline. Its reference context is the Jefferson Motel interior associated with GTA: San Andreas. This is an independent academic recreation, not an official Rockstar Games product.

The case study documents scene assembly, UVs, material baking, LOD exports, lighting data and occlusion data. Materials and supporting assets include third-party contributions. Individual modeling, scripting and texture authorship still require confirmation; this project does not claim every asset was created from scratch.

## Watch

[Technical demonstration on YouTube](https://youtu.be/HfhlXWeZFMM).

URL supplied by the project owner. Online playback, embedding and exact correspondence to the local master have not been independently verified. The local master is 5:00.4, 1920×1080 at 30 FPS. No video binary is distributed here.

## Verified evidence

| Export / saved data | Result |
|---|---:|
| Motel FBX meshes | 68 |
| Triangles across all exported LOD levels | 4,471 |
| Saved Unity LOD groups | 18 |
| Exported texture maps | 77 PNG, 2048×2048 |
| Motel materials in Unity package | 30 |
| Baked lightmaps | 2, with directional maps |
| Occlusion data | Present and referenced |

These are file inspections, not performance benchmarks. All LODs are not normally rendered simultaneously. No FPS, GPU memory, draw-call or runtime occlusion result is claimed. See [validation](docs/validation.md).

## Tools and recovery

The current source opens in installed Blender 5.2.2 LTS. A serialized Unity lighting asset records `6000.6.0f1`, but editor/package configuration is missing. The preserved unitypackage is recovery input, not a complete reproducible Unity project.

## Gallery status

Real project captures and a local case-study preview are prepared privately. The 11 stills are JPEG at 960×540, not WebP. They remain outside this publication candidate until permission to show incorporated third-party resources is documented. Planned views: main room, secondary room, bathroom, layout, prop kit and topology.

## Contents and rights

Original case-study documentation and configuration only. No Blender scene, Unity package, FBX, textures, footage or reference imagery is distributed here. Credits do not replace permission. No blanket open-source license is applied to third-party content.

This public repository presents the academic project as a documented case study. Original project files remain privately preserved.
