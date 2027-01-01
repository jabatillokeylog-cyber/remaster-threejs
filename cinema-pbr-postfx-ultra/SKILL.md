---
name: cinema-pbr-postfx-ultra
description: Motor avanzado de texturizado procedural PBR, iluminación cinematográfica HDR, postproducción óptica en tiempo real y captura de vídeo sin UI superpuesta. Úsala siempre que el usuario pida mejorar al máximo el acabado visual, texturas, materiales PBR, iluminación de cine, shaders, filtros ópticos, postproducción o generar vídeos/cinemáticas de alta calidad en un juego o escena web 2D/3D, o cuando quiera elevar la calidad gráfica a nivel AAA por encima de remasterthreejs.
---

# Cinema PBR & PostFX Ultra

Skill especializada en elevar cualquier juego, animación o escena web (Three.js / WebGL / Canvas 2D) a un acabado visual cinematográfico AAA en tiempo real, funcionando de forma silenciosa y pura (sin botones ni paneles en pantalla) como capa final de postproducción óptica, texturizado procedural y generación de vídeo/cinemáticas.

## Cuándo usar esta skill

- Como paso final de postproducción óptica y materiales PBR sobre escenas 3D/2D ya construidas.
- Cuando el usuario pida dar un salto visual cinematográfico, iluminación realista o estética de cine sin ensuciar el lienzo con controles ni carteles en pantalla.
- Cuando se necesite coreografiar cámaras cinematográficas o exportar clips de vídeo en tiempo real desde el canvas.

## Principio de Lienzo Limpio (Zero-UI)

- **Nunca inyectes botones flotantes, paneles de configuración, contadores de FPS ni carteles sobre el canvas.** El viewport debe permanecer 100 % limpio y dedicado exclusivamente a la imagen.
- Selecciona automáticamente el perfil estético más adecuado al contexto de la escena (`blockbuster`, `cyberpunk`, `darkfantasy` o `bleach`) o recibe el ajuste por código mediante `window.CinemaFX`.

## Arquitectura Visual en 4 Fases Obligatorias

### Fase 1: Síntesis Procedural de Materiales PBR (Zero-Asset)
Elimina cualquier superficie plástica o plana generando mapas completos en memoria (`CanvasTexture` / `DataTexture`) cacheados por tipo de material:
- **Albedo con desgaste de aristas (Edge Wear):** Combina ruido Fractal Brownian Motion (FBM) y patrones celulares (Voronoi) para aportar variación orgánica y desgaste metálico o mineral sin repeticiones visibles.
- **Normal Map y Bump Map sintéticos:** Calcula gradientes de altura en memoria para generar mapas de normales tangenciales que reaccionen físicamente a cada punto de luz.
- **Roughness y Metalness Maps dinámicos:** Modula la rugosidad por zonas (ej. bordes pulidos o superficies húmedas con roughness `0.15` frente a zonas mate con `0.85`).
- **Inyección de Shader (`onBeforeCompile`) con Fresnel Rim:** Añade iluminación de borde sutil (efecto Fresnel) para recortar las siluetas sobre el fondo y deposición procedural por normal del mundo (polvo, nieve o desgaste superior).

### Fase 2: Estudio de Iluminación Cinematográfica y Entorno HDR
Construye profundidad física real manteniendo un alto contraste entre luces y sombras:
- **Entorno HDR Sintético (`PMREMGenerator`):** Genera una escena de estudio virtual (cúpula oscura con horizonte cálido y paneles de luz direccionales) y procésala con `THREE.PMREMGenerator` asignándola a `scene.environment` para reflejos metálicos realistas sin archivos externos.
- **Esquema de 3 Puntos + Sombras Suaves:** Luz principal direccional cálida (`#fff0dd`) con `PCFSoftShadowMap` (mínimo `2048x2048` y `shadow.bias` ajustado), luz de relleno hemisférica fría de baja intensidad y contraluz de recorte (*Rim Light*) complementario.
- **Volumetría Atmosférica Calibrada:** Niebla exponencial oscura (`FogExp2`) armonizada con el fondo (nunca sobreexpuesta) y partículas flotantes en suspensión con blending aditivo sutil.

### Fase 3: Postproducción Óptica Unificada (Uber-Shader de Cine)
Configura `EffectComposer` sobre Three.js moderno (ES Modules `r160+`) asegurando la gestión lineal/sRGB correcta y compatibilidad total con WebGL móvil:
- **ACES Filmic Tone Mapping:** Activa `renderer.toneMapping = THREE.ACESFilmicToneMapping` con `toneMappingExposure` calibrado (`1.0` - `1.15`) para evitar quemar las altas luces.
- **Bloom Selectivo (`UnrealBloomPass`):** Umbral alto (`threshold: 0.88`, `strength: 0.42`, `radius: 0.60`) para que destellen únicamente las fuentes emisivas y reflejos especulares intensos sin lavar la escena.
- **Uber-Shader GLSL en un solo pase (`ShaderPass`):**
  1. **Aberración Cromática Radial:** Desplazamiento sutil de canales R y B proporcional al cuadrado de la distancia al centro de la lente.
  2. **Color Grading Cinematográfico:** Curva de contraste en S y balance cromático de sombras/altas luces.
  3. **Viñeteado Óptico Natural:** Oscurecimiento suave en los bordes de pantalla para centrar la composición.
  4. **Nitidez Adaptativa (CAS)** y **Grano de Película Dinámico (Film Grain)** animado por `uTime`.

### Fase 4: Coreografía de Cámara y Exportación de Vídeo (`window.CinemaFX`)
Expon una API programática limpia (`window.CinemaFX`) para controlar la postproducción y la generación de vídeo desde el código del proyecto sin añadir elementos visuales en pantalla:
- `CinemaFX.setPreset(name)`: Cambia en caliente la paleta, iluminación, niebla y LUT del Uber-Shader (`blockbuster`, `cyberpunk`, `darkfantasy`, `bleach`).
- `CinemaFX.impact(intensity)`: Dispara un pulso óptico reactivo (pico de aberración cromática, micro-shake de cámara y contraste) sincronizado con golpes, explosiones o beats musicales.
- `CinemaFX.setSpeedFactor(0..1)`: Amplía dinámicamente el FOV y estira los bordes ópticos en escenas de velocidad.
- `CinemaFX.playCinematic(durationSec, keyframes)`: Ejecuta movimientos de cámara cinematográficos suaves (travelling orbital, dolly zoom, cambios de plano y rampas de velocidad / slow-motion) interpolados por curvas suaves.
- `CinemaFX.recordVideo(durationSec, filename)`: Inicializa el renderer con `preserveDrawingBuffer: true`, captura el flujo WebGL a 60 FPS mediante `canvas.captureStream(60)` y `MediaRecorder` (`video/webm;codecs=vp9` o `video/mp4` según soporte del navegador) y descarga automáticamente el vídeo final sin mostrar ningún overlay durante la grabación.

## Reglas Técnicas y de Rendimiento

- **Estabilidad de Framebuffer:** Configura siempre `preserveDrawingBuffer: true` en el `WebGLRenderer` para permitir la captura limpia de vídeo y fotogramas en cualquier navegador.
- **Adaptación de DPR:** Limita `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))` para garantizar 60 FPS estables en móvil y escritorio.
- **Compatibilidad 2D:** Si la escena es Canvas 2D puro, aplica el equivalente óptico mediante capas de iluminación radial con `globalCompositeOperation = 'screen' / 'overlay'`, viñeteado y captura directa con `canvas.captureStream(60)`.
