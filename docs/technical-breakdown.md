# Technical breakdown / Desglose técnico

## Alcance y método

Pipeline: Blender → FBX y mapas horneados → materiales, prefab, escena, iluminación y oclusión Unity. El Blender de presentación es posterior al export FBX: no regenerar encima sin comparar selección, jerarquía y materiales.

La escena Blender actual contiene 174 objetos, 169 mallas, 105 materiales, una cámara y cuatro luces. Sus 13.049 triángulos evaluados incluyen etapas, niveles y montaje de props. No son el coste visible del juego. La existencia de geometría no acredita autoría de cada recurso.

## FBX y LOD

FBX inspeccionado mediante importación en escena vacía: 68 mallas, 484.972 bytes.

| Selección | Triángulos |
|---|---:|
| Objetos LOD0 | 2.286 |
| Objetos LOD1 | 662 |
| Objetos LOD2 | 189 |
| Objetos sin LOD | 1.334 |
| Todos los niveles sumados | 4.471 |
| Suma teórica con todos los grupos en LOD0 | 3.620 |

La última cifra no incluye otros recursos/efectos Unity ni es un benchmark. Escena/prefab contienen 18 LODGroup y 68 MeshRenderer. Umbrales del prefab: 0,6/0,2/0; dos grupos de escena difieren: 0,76/0,3/0 y 0,7/0,3/0. El informe histórico 8%/2,5% no corresponde al estado serializado final. Transiciones y siluetas pendientes de validar.

## UV y baking

Las 68 mallas importadas tienen UV. Capas: UVMap, BakeUV, UV_BAKE_VELADOR_2K y F13F7_Atlas. El .meta Unity activa generateSecondaryUV=1, isReadable=0 y meshCompression=0. No se verificaron solapamientos, distorsión, densidad ni calidad UV2 en el editor.

77 mapas PNG de 2048×2048, 8 bits (42 RGBA y 35 RGB), suman 243.617.797 bytes. Tipos: BaseMap, Normal, MetallicSmoothness. Hay 30 materiales del motel en el paquete. Los mapas, informes y footage demuestran artefactos de baking, no calidad perfecta ni VRAM medida.

## Iluminación y Occlusion Culling

Main.unity referencia LightingData, dos lightmaps EXR y mapas de dirección, ReflectionProbe y OcclusionCullingData (57.013 bytes). Seis cámaras tienen occlusion activo. Hay cuatro luces y seis AudioListener: revisar activación durante recuperación. Un informe histórico declara 54 light probes, sin recuento actual en Unity.

La presencia de datos no certifica sombras, probes u oclusión correctos en todas las vistas. No se ejecutó Play Mode, build ni benchmark.

## Optimización y recuperación pendiente

Priorizar resolución/compresión de texturas, reutilización de materiales y selección de escena antes de reducir más polígonos. El montaje separado de props no debe entrar accidentalmente en un export runtime. Peso PNG no equivale a memoria GPU.

Faltan ProjectSettings, manifests/lockfile de Packages y ProjectVersion.txt. LightingData contiene 6000.6.0f1, solo una pista. Dos GUID no integrados de la escena no están en el paquete; falta resolver dependencias. No se entrega proyecto Unity reproducible.
