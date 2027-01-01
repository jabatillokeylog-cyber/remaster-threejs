---
name: remaster-threejs
description: Mejora al máximo la imagen y el audio de un juego Three.js ya existente sin cambiar su lógica, físicas, colisiones, controles ni puntuación. Úsala siempre que el usuario pida remasterizar, remaster, mejorar gráficos, mejorar sonido, subir la calidad visual, aplicar PBR/IBL/sombras/bloom/shaders/audio espacial o dar un lavado de cara de alta calidad a un juego 3D web con Three.js; también cuando pida «mejorar al máximo» un juego que ya usa Three.js. Aplica el flujo de pasos 0 a 16 uno a uno, con auditoría previa, clasificación mantener/ajustar/aplicar/omitir, verificación de consola/FPS/capturas y reversión si algo se rompe. Responde y entrega los informes en español.
license: MIT
---

# Remaster Three.js

Guía para elevar la presentación (imagen y audio) de un juego Three.js existente al máximo nivel que permita su presupuesto de rendimiento, **sin alterar el juego en sí**.

## Cuándo usarla

- El usuario pide remasterizar, mejorar gráficos o sonido, o «subir la calidad» de un juego 3D web con Three.js.
- Hay que decidir qué mejoras de un juego 3D ya están bien, cuáles conviene ajustar y cuáles faltan.
- Se quiere un flujo medible y reversible, con capturas y métricas antes/después.

## Cuándo NO usarla

- Si el juego no usa Three.js o la petición es de lógica, físicas, colisiones, controles, puntuación o mecánicas nuevas (esta skill solo toca presentación).
- Si el usuario pide crear un juego desde cero: usa primero el flujo de creación y aplica esta skill después.
- Si tras la auditoría del paso 0 todas las mejoras ya están aplicadas y equilibradas: limitarse a informar y verificar, sin rehacer nada.

## Reglas globales

1. **Solo presentación.** No cambies lógica, físicas, colisiones, controles ni puntuación. Si una mejora obliga a tocarlos, descártala y explícalo.
2. **Respeta la versión.** Detecta la versión de Three.js del proyecto (`THREE.REVISION` / importmap / script) y usa únicamente APIs válidas para ella (p. ej. `outputColorSpace` + `OutputPass` en r152+, `outputEncoding = sRGBEncoding` en r128; `GTAOPass` no existe en r128).
3. **Un paso cada vez.** Tras cada paso comprueba consola, jugabilidad, FPS y capturas **desde la misma cámara y el mismo punto de partida**. Si algo se rompe o supera el presupuesto, revierte el paso e informa con la evidencia.
4. **Omite lo que no encaje.** Cada paso se aplica solo si va con el estilo artístico del juego y aporta algo visible o medible.
5. **Antes de cada paso, inventaría.** Clasifica cada mejora como **mantener** (ya está bien), **ajustar** (existe pero se puede pulir), **aplicar** (falta) u **omitir** (no encaja), con el motivo. Nunca rehagas lo que ya funciona.
6. **Cero duplicados.** No dupliques efectos: tone mapping, bloom, AO, antialiasing, sombras, niebla ni audio. Un solo `renderer.toneMapping`, un solo composer, un solo bus maestro.
7. **Presupuesto primero.** Por defecto: ≥60 FPS en escritorio y ≥30–45 FPS en móvil; DPR ≤ 2; mapas de sombra 2048 (4096 solo en calidad alta); normal maps ≤ 1024; sin subida de draw calls > 15 % respecto a la línea base. Ajusta el presupuesto al proyecto en el paso 0 y respétalo.
8. **Evidencia o nada.** Cambia algo solo si la mejora se nota en captura o se puede medir (FPS, draw calls, pico de audio, memoria).

## Flujo (pasos 0–16)

El detalle técnico, los fragmentos de código y las comprobaciones están en `references/`. No saltes el paso 0 ni la verificación final.

| Paso | Qué hace | Aplicar si… | Omitir / mantener si… | Detalle |
| --- | --- | --- | --- | --- |
| 0 | Auditoría, copia de seguridad, línea base, presupuesto e inventario | Siempre | Nunca | [preparacion.md](references/preparacion.md) |
| 1 | Salida sRGB, `colorSpace` de texturas y ACESFilmic una sola vez | Falta o está mal configurado | Ya hay sRGB + ACES con exposición equilibrada | [preparacion.md](references/preparacion.md) |
| 2 | Modelos HD `.glb` o geometrías detalladas en vez de primitivas | Hay primitivas visibles y se dispone de modelos con licencia | Estilo low-poly deliberado o ya hay modelos acordes | [imagen.md](references/imagen.md) |
| 3 | UVs y normal maps compartidos por tipo de material | Faltan UVs o el relieve es plano | Ya hay mapas y UVs correctos | [imagen.md](references/imagen.md) |
| 4 | Materiales PBR (`MeshStandardMaterial` / `MeshPhysicalMaterial`) | Hay `MeshLambert`/`Phong`/`Basic` en superficies principales | Ya son PBR con roughness/metalness realistas | [imagen.md](references/imagen.md) |
| 5 | Cielo físico / HDRI + IBL con `PMREMGenerator` | No hay `scene.environment` o la luz es plana | Ya hay IBL alineada con la ambientación | [imagen.md](references/imagen.md) |
| 6 | Sombras suaves, cámara de sombra ajustada y AO de contacto | Sombras ausentes, con acné o flotantes | Ya hay sombras suaves y AO sin artefactos | [imagen.md](references/imagen.md) |
| 7 | Shaders animados y reflejos (agua, vegetación, fuego) | Hay superficies que lo pidan y el estilo lo admita | Juego abstracto o sin esas superficies | [imagen.md](references/imagen.md) |
| 8 | Niebla exponencial y luz volumétrica barata | La atmósfera lo pide y no tapa información de juego | Ya hay niebla coherente o hay que ver enemigos a distancia | [imagen.md](references/imagen.md) |
| 9 | Movimiento secundario visual (ruedas, estelas, polvo) | Hay elementos móviles que lo agradezcan | Ya existe o el presupuesto está apurado | [imagen.md](references/imagen.md) |
| 10 | `InstancedMesh`, LOD y compresión (Draco/Meshopt/KTX2) | Muchas mallas repetidas o carga pesada | Pocas mallas o el juego manipula cada instancia | [imagen.md](references/imagen.md) |
| 11 | Cadena de postproceso: Render → AO → Bloom → OutputPass → SMAA | Hay emisores reales o aliasing visible | Ya hay cadena equivalente, o móvil con presupuesto justo | [imagen.md](references/imagen.md) |
| 12 | Etalonaje final (exposición, contraste, saturación) | El paso anterior cambió la respuesta de color | El estilo original ya está calibrado | [imagen.md](references/imagen.md) |
| 13 | Motor Web Audio con buses, compresor, desbloqueo y pausa | No hay mezcla ordenada o se saturan los sonidos | Ya hay buses maestros, mute y desbloqueo | [audio.md](references/audio.md) |
| 14 | Sonidos ligados a eventos, variación y límite de voces | Faltan o se repiten efectos al lanzar eventos | Ya hay inventario de eventos y voces limitadas | [audio.md](references/audio.md) |
| 15 | Espacialidad `PannerNode` HRTF, listener con cámara, reverb y Doppler | Juego 3D con fuentes situadas en el espacio | Juego 2D / sin posición espacial relevante | [audio.md](references/audio.md) |
| 16 | Calidad adaptable (bajo/medio/alto) y verificación completa | Siempre, al cerrar | Nunca | [verificacion.md](references/verificacion.md) |

Para sustituir modelos, usa el inventario y los términos de búsqueda de [catalogo.md](references/catalogo.md) y registra autor, licencia y URL en `CREDITS.md`. Antes de dar nada por terminado sigue [verificacion.md](references/verificacion.md).

## Casos de prueba

1. **Juego con primitivas y sin iluminación IBL.** Tras el paso 0 se clasifican los pasos 2, 4 y 5 como «aplicar» y los 1 y 6 como «ajustar»; se aplica un paso por vez, se comprueba consola/FPS y capturas desde la misma cámara, y el informe incluye antes/después y pasos omitidos con motivo.
2. **Juego ya remasterizado (sRGB + ACES + PBR + sombras + bloom).** El paso 0 detecta todo como «mantener» o «ajustar»; **no** se duplica tone mapping, bloom, AO ni niebla; solo se corrigen huecos reales (p. ej. IBL o audio espacial) y se respeta el presupuesto.
3. **Juego 3D con audio secuencial sin espacializar.** Se inventarían eventos, se montan buses con desbloqueo al primer gesto, se conecta el `PannerNode` con el listener a la cámara y se verifica sin alterar la lógica ni provocar avalanchas de voces.

## Publicación

Antes de distribuir la skill: prueba con 2 o 3 juegos (uno con mejoras ya aplicadas), elimina datos personales y archivos sin permiso de redistribución, completa el nombre del titular en `LICENSE` y actualiza `README.md` con las versiones probadas y los límites.
