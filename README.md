# remaster-threejs

Skill de remasterización de juegos Three.js: mejora al máximo **imagen y audio** de un juego 3D ya existente, sin tocar lógica, físicas, colisiones, controles ni puntuación.

Repositorio público: <https://github.com/jabatillokeylog-cyber/remaster-threejs>

## Estructura

```text
remaster-threejs/
├── SKILL.md                 # flujo, reglas globales, pasos 0–16 y casos de prueba
├── references/
│   ├── preparacion.md       # pasos 0–1: auditoría, línea base, color y tone mapping
│   ├── imagen.md            # pasos 2–12: modelos, PBR, luz, sombras, shaders, postproceso
│   ├── audio.md             # pasos 13–15: buses, eventos, espacialidad HRTF
│   ├── verificacion.md      # paso 16: protocolo por paso, calidad adaptable, informe
│   └── catalogo.md          # inventario de objetos, búsquedas y fuentes CC0
├── README.md
└── LICENSE                  # MIT
```

## Instalación

Copia esta carpeta en el directorio de skills de tu agente:

- Claude Code: `.claude/skills/remaster-threejs/` (proyecto) o `~/.claude/skills/remaster-threejs/` (global).
- OpenCode: `.opencode/skills/remaster-threejs/` o `~/.config/opencode/skills/remaster-threejs/`.
- Perchance / todoIAS: `src/skills/remaster-threejs/` (se incluye en el generador y en la copia de seguridad; también se puede descargar desde Find Skill).

## Uso

Actívala con frases como «remasteriza este juego Three.js», «mejora los gráficos y el sonido al máximo» o «sube la calidad visual de este 3D». El flujo empieza **siempre** por el paso 0: auditoría sin modificar archivos, copia de respaldo, métricas y clasificación de cada paso como *mantener / ajustar / aplicar / omitir*. Después se aplica **un paso cada vez** con comprobación de consola, jugabilidad, FPS y capturas desde la misma cámara, y se revierte cualquier paso que rompa el juego o exceda el presupuesto.

## Límites conocidos

- Solo presentación: no reescribe mecánicas ni cambia el comportamiento del juego.
- Requiere acceso al código fuente del juego y poder ejecutarlo para medir y capturar.
- La versión de Three.js manda: muchas APIs (color space, `OutputPass`, `GTAOPass`) no existen en versiones antiguas como r128; la skill exige detectarla antes de aplicar cada paso.
- El rendimiento depende del dispositivo: los niveles de calidad y el presupuesto acordado en el paso 0 son los que deciden si un paso se aplica o se omite.
- Si el entorno no permite escuchar audio, el informe debe decirlo en vez de dar el apartado de sonido por validado.

## Versiones probadas

Probada como guía de auditoría sobre juegos Three.js **0.128.0** y **0.152.2** (proyecto todoIAS: `jurassic.html`, `demolition.html`, `shooter.html`, `racing.html`, `escape.html`, `escape2.html`, `shadow.html`, `pipes.html`, `match3.html`, `letras.html`). En la mayoría de esos juegos los pasos 1 y 4 ya están aplicados, por lo que el paso 0 los clasifica como *mantener* para evitar duplicar tone mapping o materiales PBR.

## Licencia

MIT. Ver `LICENSE`.
