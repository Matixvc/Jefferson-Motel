# Registro de validación / Validation record

Fecha: 2026-12-10. Inspección de archivos, Blender y FBX sin guardar originales. No se ejecutaron Unity, Play Mode, build ni benchmarks.

| Área | Comprobado | Pendiente |
|---|---|---|
| Modelado | Datos Blender y 68 mallas FBX | Autoría por recurso |
| UVs | Capas presentes | Solapamiento, distorsión, densidad |
| Baking | Mapas guardados y evidencia de proceso | Evaluación visual integral |
| LOD | Geometría y LODGroup serializados | Transición, silueta y popping |
| Iluminación | Lightmaps, LightingData y referencias | Validación visual en Unity |
| Oclusión | Archivo presente y referenciado | Efectividad runtime |
| Rendimiento | Ninguna medición | FPS, draw calls, VRAM, carga |
| Unity reproducible | No disponible | Editor, ajustes y paquetes |
| Video YouTube | URL aportada por propietario | Reproducción, inserción y correspondencia local |
| Licencias | Metadatos locales y términos generales | Evidencia de adquisición y permisos por recurso |

Ninguna reducción de polígonos se presenta como mejora porcentual de FPS. Cualquier medición futura deberá indicar hardware, versión, resolución, build/cámara, procedimiento y resultado reproducible.
