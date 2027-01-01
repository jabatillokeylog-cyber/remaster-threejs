# Preparación (pasos 0 y 1)

## Paso 0 — Auditoría y línea base

No modifiques nada en este paso. Entrega un diagnóstico antes de tocar el proyecto.

1. **Lee el proyecto:** motor y versión (`THREE.REVISION`, importmap o `<script src>`), estructura de escena, bucle de render, carga de assets, sistema de audio y estilo artístico (realista, estilizado, retro, low-poly…).
2. **Guarda una copia o rama** y anota la ruta exacta de respaldo para poder revertir cada paso.
3. **Mide la línea base** en las mismas condiciones en que se comparará después:
   - FPS medio y peor percentil (1 % / 5 %) durante al menos 10 s de juego real.
   - `renderer.info.render.calls` (draw calls), `triangles`, `geometries`, `textures` y `programs`.
   - Memoria JS (`performance.memory.usedJSHeapSize` si está disponible) y tamaño de assets descargados.
   - Capturas de **3 escenas representativas** desde la misma cámara y el mismo estado (guarda también la pose de cámara y el estado del juego para repetirlas).
4. **Propón un presupuesto de rendimiento** concreto para escritorio y móvil (por defecto ≥60 / ≥30–45 FPS, DPR ≤ 2, sombras 2048, normal maps ≤ 1024, ≤ +15 % draw calls) y hazlo explícito antes del paso 1.
5. **Inventario de mejoras existentes:** para cada uno de los pasos 1–16 clasifica **mantener / ajustar / aplicar / omitir** con el motivo, citando el archivo y la línea o el símbolo donde ya está (o de dónde falta). Este inventario manda: impide rehacer efectos y duplicados.

Plantilla de salida del paso 0:

```markdown
Motor: Three.js <rev> · arquetipo: <...> · respaldo: <...>
Línea base: <FPS> fps · <draw calls> calls · <triángulos> tris · <texturas>
Presupuesto: <...>
| Paso | Estado | Motivo / ubicación |
| --- | --- | --- |
| 1 Color/tone mapping | mantener/ajustar/aplicar/omitir | ... |
```

## Paso 1 — Gestión de color y tone mapping

- `renderer.outputColorSpace = THREE.SRGBColorSpace` en r152+; `renderer.outputEncoding = THREE.sRGBEncoding` en r128–r151.
- Texturas de **color** (`map`, `emissiveMap`, `lightMap`) → `SRGBColorSpace` / `sRGBEncoding`.
- Texturas de **datos** (`normalMap`, `roughnessMap`, `metalnessMap`, `aoMap`, `displacementMap`) → lineales (`NoColorSpace` / `LinearEncoding`). Nunca marques un normal map como sRGB.
- `renderer.toneMapping = THREE.ACESFilmicToneMapping` con `toneMappingExposure` neutro (empieza por 1.0–1.15 y ajusta sin quemar blancos). **Una sola vez** en toda la cadena: si usas `EffectComposer` con `OutputPass`, el tone mapping y la conversión a sRGB los aplica `OutputPass`; no apliques además un `ShaderPass` de gamma ni un tone mapping doble.
- En r152+, con composer: `RenderPass` → pases de efecto → `OutputPass` al final. En r128 no existe `OutputPass`: usa `GammaCorrectionShader` al final y comprueba que no se duplique con `renderer.outputEncoding`.
- Verificación: captura la misma escena antes/después; los blancos no deben estar recortados ni los negros aplastados, y el HUD debe seguir legible.
