# rapid-game-studio

Skill directora de producción para crear videojuegos 2D y 3D completos a partir de órdenes cortas o comandos rápidos (`/base`, `/populate`, `/physics`, `/remaster`, `/3d`, `/2d`, `/arcade`, `/sim`, `/mobile`, `/sandbox`). Orquesta 4 fases encadenadas: núcleo ultra-optimizado → poblamiento de personajes/paisajes/objetos → auditoría e inyección física con `game-physics-architect` → acabado visual/audio con `remaster-threejs` (o pulido 2D).

Repositorio público: <https://github.com/jabatillokeylog-cyber/remaster-threejs/tree/main/rapid-game-studio>

## Instalación

Copia esta carpeta en el directorio de skills de tu agente:

- Claude Code: `.claude/skills/rapid-game-studio/` (proyecto) o `~/.claude/skills/rapid-game-studio/` (global).
- OpenCode: `.opencode/skills/rapid-game-studio/` o `~/.config/opencode/skills/rapid-game-studio/`.
- Perchance / todoIAS: `src/skills/rapid-game-studio/` (se incluye en el generador y en la copia de seguridad; también se puede descargar desde Find Skill).

## Uso

Actívala al crear, programar o prototipar un videojuego nuevo. Clasifica primero la petición en una de las 9 familias de la matriz y ejecuta las 4 fases en orden, delegando las fases 3 y 4 a `game-physics-architect` y `remaster-threejs` respectivamente. Con comandos DSL se puede ejecutar solo una fase o ajustar el motor y la calibración.

## Límites conocidos

- Las fases 3 y 4 dependen de que `game-physics-architect` y `remaster-threejs` estén disponibles en el entorno; sin ellas, aplica sus reglas directamente y documenta qué paso queda pendiente.
- La matriz de 9 arquetipos es una guía de cobertura, no una obligación de mezclar todas las familias en un mismo juego.
- El presupuesto de rendimiento se fija en `CONFIG` durante la Fase 1 y no debe superarse en la Fase 4.

## Licencia

MIT. Ver `LICENSE`.
