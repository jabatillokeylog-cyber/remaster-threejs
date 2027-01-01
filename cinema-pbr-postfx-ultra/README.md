# cinema-pbr-postfx-ultra

Motor de postproducción cinematográfica AAA en tiempo real: texturizado procedural PBR sin assets externos (albedo FBM + Voronoi, normales sintéticas, roughness/metalness dinámicos, Fresnel Rim por `onBeforeCompile`), estudio HDR sintético con `PMREMGenerator`, iluminación de 3 puntos con sombras suaves, `FogExp2` y partículas volumétricas, `EffectComposer` con ACES Filmic, bloom selectivo y Uber-Shader GLSL de un solo pase (aberración cromática radial, color grading, viñeteado, CAS y grano), más una API limpia `window.CinemaFX` para presets, impactos, velocidad, coreografía de cámara y captura de vídeo sin UI sobre el canvas (Zero-UI).

Repositorio público: <https://github.com/jabatillokeylog-cyber/remaster-threejs/tree/main/cinema-pbr-postfx-ultra>

## Instalación

Copia esta carpeta en el directorio de skills de tu agente:

- Claude Code: `.claude/skills/cinema-pbr-postfx-ultra/` (proyecto) o `~/.claude/skills/cinema-pbr-postfx-ultra/` (global).
- OpenCode: `.opencode/skills/cinema-pbr-postfx-ultra/` o `~/.config/opencode/skills/cinema-pbr-postfx-ultra/`.
- Perchance / todoIAS: `src/skills/cinema-pbr-postfx-ultra/` (se incluye en el generador y en la copia de seguridad; también se puede descargar desde Find Skill).

## Uso

Actívala como capa final sobre escenas 3D/2D ya construidas, o al pedir vídeos/cinemáticas de alta calidad. Respeta el Principio de Lienzo Limpio: nunca añadas controles, paneles ni contadores sobre el canvas. Conduce todo por código mediante `window.CinemaFX` (`setPreset`, `impact`, `setSpeedFactor`, `playCinematic`, `recordVideo`). En todoIAS está aplicada en la ficha «🎬 Cinema PBR · Vídeo» de 🛠️ Avanzado (`src/cinema-fx.js`).

## Licencia

MIT. Ver `LICENSE`.
