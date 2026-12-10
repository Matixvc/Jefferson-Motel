# Jefferson Motel

Academic environment recreation · Environment Art & Technical Art

[Español](README.es.md) · [Technical breakdown](docs/technical-breakdown.md) · [Credits](docs/credits-and-provenance.md)

Jefferson Motel is a university project exploring an interior environment and its Blender-to-Unity asset pipeline. Its reference context is the Jefferson Motel interior associated with GTA: San Andreas. This is an independent academic recreation, not an official Rockstar Games project.

Project Status: Completed Academic Project — 2026

This project has been completed as a university assignment in 2026. It documents environment assembly, UV mapping, material baking, LOD exports, lighting data, and occlusion data. Individual modeling, scripting, and texture authorship still require confirmation; this project does not claim every asset was created from scratch.

## Contributions personales

- Modelado de escenario, mobiliario y objetos con asistencia de IA (herramientas: ChatGPT, Gemini, Claude para investigación, planificación técnica y depuración).
- UV Mapping y Texture Baking realizados personalmente por el autor.
- Implementación personal en Unity URP: pipeline Blender → Unity URP con modelado, UVs, baking, LOD, iluminación horneada y oclusión.
- Publicación del showcase en MV Spatial y ArtStation.

## Video oficial

[Technical demonstration on YouTube](https://youtu.be/HfhlXWeZFMM).

URL supplied by the project owner. Online playback, embedding and exact correspondence to the local master have not been independently verified. The local master is 5:00.4, 1920x1080 at 30 FPS. No video binary is distributed here.

## Galería y capturas

The 11 real captures and final video remain in private (D:\Proyectos\Jefferson-Motel\private\) until permission to show incorporated third-party resources is documented. They are outside this publication candidate. The 6 WebP images published in the MV Spatial portfolio were derived from original captures without modifying the source files.

## Verified evidence

| Export / saved data | Result |
|---|---|
| Motel FBX meshes | 68 |
| Triangles across all exported LOD levels | 4,471 |
| Saved Unity LOD groups | 18 |
| Exported texture maps | 77 PNG, 2048x2048 |
| Motel materials in Unity package | 30 |
| Baked lightmaps | 2, with directional maps |
| Occlusion data | Present and referenced |

These are file inspections, not performance benchmarks. All LODs are not normally rendered simultaneously. No FPS, GPU memory, draw-call or runtime occlusion result is claimed. See [validation](docs/validation.md).

## Tools and recovery

The current source opens in installed Blender 5.2.2 LTS without saving. A serialized Unity lighting asset records 6000.6.0f1, but editor/package configuration is missing. The preserved unitypackage is recovery input, not a complete reproducible Unity project.

Gallery status: Real project captures and a local case-study preview are prepared privately. The 11 stills are JPEG at 960x540, not WebP. They remain outside this publication candidate until permission to show incorporated third-party resources is documented. Planned views: main room, secondary room, bathroom, layout, prop kit and topology.

## Contents and rights

Original case-study documentation and configuration only. No Blender scene, Unity package, FBX, textures, footage or reference imagery is distributed here. Credits do not replace permission. No blanket open-source license is applied to third-party content.

This public repository presents the academic project as a documented case study. Original project files remain privately preserved.

GitHub: https://github.com/Matixvc/Jefferson-Motel

---

ArtStation: https://www.artstation.com/artwork/dLQmQX

MV Spatial: https://matixvc.github.io/portafolio-web/
