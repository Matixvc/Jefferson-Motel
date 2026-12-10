# Jefferson Motel

**Recreación académica de entorno · Environment Art y Technical Art**

[English](README.md) · [Desglose técnico](docs/technical-breakdown.md) · [Créditos](docs/credits-and-provenance.md)

Proyecto universitario sobre un entorno interior y su pipeline Blender → Unity. La referencia es el interior de Jefferson Motel asociado a GTA: San Andreas. Recreación académica independiente, sin afiliación oficial con Rockstar Games.

El caso de estudio documenta montaje de escena, UVs, baking de materiales, exportación de LOD, datos de iluminación y oclusión. Hay materiales y recursos auxiliares de terceros. Falta confirmar la autoría individual de modelado, texturas y scripts; no se afirma que todos los recursos se crearon desde cero.

## Video

[Demostración técnica en YouTube](https://youtu.be/HfhlXWeZFMM).

Enlace proporcionado por el responsable del proyecto. No se verificaron independientemente reproducción online, inserción ni correspondencia exacta con el master local. El master dura 5:00,4 y es 1920×1080 a 30 FPS. No se distribuye el video binario.

## Evidencia verificada

| Exportación / datos guardados | Resultado |
|---|---:|
| Mallas del FBX del motel | 68 |
| Triángulos sumando todos los LOD exportados | 4.471 |
| Grupos LOD guardados en Unity | 18 |
| Mapas de textura exportados | 77 PNG de 2048×2048 |
| Materiales del motel en el paquete Unity | 30 |
| Lightmaps horneados | 2, con mapas de dirección |
| Datos de oclusión | Presentes y referenciados |

Son inspecciones de archivos, no benchmarks. Normalmente no se muestran todos los LOD simultáneamente. No se afirma ningún resultado de FPS, memoria GPU, draw calls u oclusión en ejecución. Consulta [validación](docs/validation.md).

## Herramientas y recuperación

El archivo actual abre con Blender 5.2.2 LTS instalado. Un asset de iluminación Unity registra `6000.6.0f1`; faltan ajustes y versiones de paquetes. El unitypackage preservado es una fuente de recuperación, no un proyecto completo y reproducible.

## Estado de la galería

Las capturas reales y la vista previa están preparadas para revisión privada. Las 11 imágenes son JPEG de 960×540, no WebP. Permanecen fuera de esta carpeta publicable hasta documentar el permiso de mostrar los recursos de terceros incorporados. Vistas propuestas: habitación principal, secundaria, baño, distribución, kit y topología.

## Contenido y derechos

Solo documentación original del caso de estudio y configuración. No se redistribuyen Blender, paquete Unity, FBX, texturas, videos ni imágenes de referencia. Dar créditos no reemplaza los permisos. No se aplica una licencia abierta global a recursos de terceros.

Este repositorio público presenta el proyecto académico como un caso de estudio documentado. Los archivos originales del proyecto se conservan de forma privada.
