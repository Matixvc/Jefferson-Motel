# Jefferson Motel

Recreación académica de entorno · Environment Art y Technical Art

[English](README.md) · [Desglose técnico](docs/technical-breakdown.md) · [Créditos](docs/credits-and-provenance.md)

Jefferson Motel es un proyecto universitario sobre un entorno interior y su pipeline Blender → Unity. La referencia es el interior de Jefferson Motel asociado a GTA: San Andreas. Recreación académica independiente, sin afiliación oficial con Rockstar Games.

**Estado del proyecto: Proyecto académico completado — 2026**

Este proyecto ha sido completado como asignatura universitaria en 2026. Documenta montaje de escena, UVs, baking de materiales, exportación de LOD, datos de iluminación y oclusión. Falta confirmar la autoría individual de modelado, texturas y scripts; no se afirma que todos los recursos se crearon desde cero.

## Contribuciones personales

- Modelado de escenario, mobiliario y objetos con asistencia de IA (herramientas: ChatGPT, Gemini, Claude para investigación, planificación técnica y depuración).
- UV Mapping y Texture Baking realizados personalmente por el autor.
- Implementación personal en Unity URP: pipeline Blender → Unity URP con modelado, UVs, baking, LOD, iluminación horneada y oclusión.
- Publicación del showcase en MV Spatial y ArtStation.

## Video oficial

[Demostración técnica en YouTube](https://youtu.be/HfhlXWeZFMM).

Enlace proporcionado por el responsable del proyecto. No se verificaron independientemente reproducción online, inserción ni correspondencia exacta con el master local. El master dura 5:00,4 y es 1920x1080 a 30 FPS. No se distribuye el video binario.

## Galería y capturas

Las 11 capturas reales y el video final permanecen en privado (D:\Proyectos\Jefferson-Motel\private\) hasta que se documente el permiso para mostrar recursos de terceros incorporados. Permanecen fuera de esta carpeta publicable. Las 6 imágenes WebP publicadas en el portfolio MV Spatial se derivaron de las capturas originales sin modificar los archivos fuente.

## Evidencia verificada

| Exportación / datos guardados | Resultado |
|---|---|
| Mallas del FBX del motel | 68 |
| Triángulos sumando todos los LOD exportados | 4.471 |
| Grupos LOD guardados en Unity | 18 |
| Mapas de textura exportados | 77 PNG de 2048x2048 |
| Materiales del motel en el paquete Unity | 30 |
| Lightmaps horneadas | 2, con mapas de dirección |
| Datos de oclusión | Presentes y referenciados |

Son inspecciones de archivos, no benchmarks. Normalmente no se muestran todos los LOD simultáneamente. No se afirma ningún resultado de FPS, memoria GPU, draw calls u oclusión en ejecución. Consulta [validación](docs/validation.md).

## Herramientas y recuperación

El archivo actual abre con Blender 5.2.2 LTS instalado. Un asset de iluminación Unity registra 6000.6.0f1; faltan ajustes y versiones de paquetes. El unitypackage preservado es una fuente de recuperación, no un proyecto completo y reproducible.

Estado de la galería: Las capturas reales y la vista previa están preparadas para revisión privada. Las 11 imágenes son JPEG de 960x540, no WebP. Permanecen fuera de esta carpeta publicable hasta documentar el permiso para mostrar recursos de terceros incorporados. Vistas propuestas: habitación principal, secundaria, baño, distribución, kit y topología.

## Contenido y derechos

Solo documentación original del caso de estudio y configuración. No se redistribuyen Blender, paquete Unity, FBX, texturas, videos ni imágenes de referencia. Dar créditos no reemplaza los permisos. No se aplica una licencia abierta global a recursos de terceros.

Este repositorio público presenta el proyecto académico como un caso de estudio documentado. Los archivos originales del proyecto se conservan de forma privada.

GitHub: https://github.com/Matixvc/Jefferson-Motel

---

GitHub: https://github.com/Matixvc/Jefferson-Motel

---

**ArtStation:** https://www.artstation.com/artwork/dLQmQX

**MV Spatial:** https://matixvc.github.io/portafolio-web/
