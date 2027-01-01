# Imagen (pasos 2–12)

Aplica **un paso cada vez**. Tras cada uno: consola sin errores, jugabilidad intacta, FPS dentro del presupuesto y captura desde la misma cámara que en el paso 0.

## Paso 2 — Sustitución por modelos HD
- Sustituye primitivas visibles por modelos `.glb` con licencia válida (ver [catalogo.md](catalogo.md)) de un mismo estilo, o por geometrías detalladas (`ExtrudeGeometry`, `LatheGeometry`, `TubeGeometry`).
- Comprueba si el `.glb` trae animación; si no, anímala por código.
- Iguala `position`, `rotation`, `scale`, pivote, orientación y tamaño; conserva nombres, referencias del juego y colisionadores originales.
- Libera con `dispose()` **solo** la geometría/material/textura que ya nadie utilice: no liberes recursos compartidos.

## Paso 3 — Relieve: UVs y normal maps
- Clasifica superficies por nombre, material y contexto: asfalto, metal, agua, piedra, vegetación, piel, tela, madera; anota las dudosas.
- Conserva las UVs existentes y genera solo las que falten.
- Crea normal maps compartidos por tipo de material, con resolución acorde al tamaño en pantalla (≤1024 habitual). Textura de datos en espacio lineal.

## Paso 4 — Materiales PBR
- Convierte a `MeshStandardMaterial` con `roughness` y `metalness` realistas y conserva colores, transparencias y cambios de material que haga el juego (p. ej. daño, invulnerabilidad, estados).
- Usa `MeshPhysicalMaterial` solo donde aporte: carrocería, cristal, barniz, tela con `sheen`.
- No sustituyas materiales de HUD, sprites ni emisores que dependan de `MeshBasicMaterial`.

## Paso 5 — Cielo e iluminación IBL
- Crea un cielo físico (`Sky` de addons o `ShaderMaterial` de gradiente/atmósfera) o carga un HDRI acorde a la ambientación.
- Genera el entorno con `PMREMGenerator.fromScene(...)` / `fromEquirectangular(...)` y asígnalo a `scene.environment`; alinea la luz direccional con la posición del sol y ajusta intensidades para no quemar blancos.
- Si el juego ya usa `RoomEnvironment` u otro entorno, clasifícalo como «mantener/ajustar», no añadas otro.

## Paso 6 — Sombras y oclusión de contacto
- Activa `renderer.shadowMap.enabled = true` y `PCFSoftShadowMap` (o `VSMShadowMap` si conviene); ajusta `shadow.camera` a la zona visible y `shadow.bias` / `normalBias` para evitar acné o sombras flotantes.
- Mapas de 2048; 4096 solo en calidad alta y si el presupuesto lo permite.
- Añade oclusión ambiental sutil (`GTAOPass` en addons de r138+; `SSAOPass`/`SAOPass` en versiones anteriores) o `blobShadow` barato en móvil. Nunca actives dos AO a la vez.

## Paso 7 — Shaders animados y reflejos
- Anima agua, vegetación y fuego con `onBeforeCompile` o `ShaderMaterial`, con Fresnel en el agua.
- Reflejos planares (`Reflector`) solo en superficies importantes y a resolución reducida.
- Texturas en movimiento: UV desplazadas en agua, lava y cintas; ruido emisivo en portales y hologramas; atlas animados en pantallas y neón, sin destellos que tapen información.

## Paso 8 — Atmósfera y luz volumétrica
- `THREE.FogExp2` coherente con el color del horizonte y haces de luz baratos (conos aditivos / billboards) solo donde haya una fuente que los justifique.
- Regla de oro: **no ocultes enemigos, obstáculos ni información de juego**. Si la niebla reduce la visibilidad jugable, baja la densidad o omítela.

## Paso 9 — Movimiento secundario
- Animación puramente visual ligada al estado real: ruedas, hélices, suspensión, cabeceo, estelas y polvo.
- Usa `deltaTime`, reutiliza pools de partículas y **no muevas el objeto físico** ni su colisionador.

## Paso 10 — Instanciado y optimización
- Agrupa mallas repetidas que compartan geometría y material en `InstancedMesh` solo si el juego no las manipula una a una, o adapta esas referencias.
- Añade LOD (`THREE.LOD`) en objetos lejanos y compresión (Draco/Meshopt para `.glb`, KTX2 para texturas) si la carga lo justifica.
- Compara draw calls, triángulos y memoria contra la línea base: si empeora, revierte.

## Paso 11 — Bloom y antialiasing
- Cadena en orden, comprobando la versión: `RenderPass` → `GTAOPass`/AO → `UnrealBloomPass` → `OutputPass` (r152+) → `SMAAPass`. En r128 usa `GammaCorrectionShader` en lugar de `OutputPass` y `FXAAShader`/`SMAAPass` según addons disponibles.
- Limita el bloom a emisores reales mediante `emissiveIntensity` y `threshold` alto (p. ej. 0.85–1.0), con fuerza moderada (0.3–0.85). Nunca actives dos blooms.

## Paso 12 — Etalonaje final
- Ajusta exposición, contraste, saturación y color para dar identidad coherente respetando el estilo original (un `ShaderPass` de color antes de `OutputPass` en r152+).
- Muestra antes y después en **tres escenas distintas** y comprueba que el HUD y los textos siguen legibles.
