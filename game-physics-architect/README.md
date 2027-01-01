# game-physics-architect

Skill de arquitectura de físicas para videojuegos 2D y 3D: audita el proyecto, detecta físicas ausentes o rotas y **programa e integra directamente** las reglas mínimas obligatorias en el código del juego (15 dominios: colisiones, inercia, saltos y parkour, vuelo y aerodinámica, balística, combate, explosiones, integridad estructural, vehículos, fluidos, fuego, electricidad, cuerdas, visibilidad/sonido e IA).

Repositorio público: <https://github.com/jabatillokeylog-cyber/remaster-threejs/tree/main/game-physics-architect>

## Instalación

Copia esta carpeta en el directorio de skills de tu agente:

- Claude Code: `.claude/skills/game-physics-architect/` (proyecto) o `~/.claude/skills/game-physics-architect/` (global).
- OpenCode: `.opencode/skills/game-physics-architect/` o `~/.config/opencode/skills/game-physics-architect/`.
- Perchance / todoIAS: `src/skills/game-physics-architect/` (se incluye en el generador y en la copia de seguridad; también se puede descargar desde Find Skill).

## Uso

Actívala al crear, mejorar, revisar o programar mecánicas, físicas o reglas del mundo en un juego. Sigue el protocolo obligatorio: **escaneo** de físicas rotas y ausentes contra los 15 dominios → **contraste** de parámetros reales o estándares del género → **implementación directa** en el código, con simulación a paso fijo independiente de FPS y excepciones explícitas (`isGhost`, `canDoubleJump`). Nunca se limita a listar sugerencias.

## Límites conocidos

- Requiere acceso al código del juego para implementar las correcciones; sin código solo puede entregar el contrato físico y el diagnóstico.
- Los 15 dominios son un catálogo de comprobación, no una obligación de implementar todos en cada juego: solo aplican los que el escenario pide.
- Las constantes concretas (gravedad, masas, frenado, conos de visión) se fijan en el paso 2 a partir de la escala y el género del juego.

## Licencia

MIT. Ver `LICENSE`.
