# Verificación y calidad adaptable (paso 16)

## Protocolo obligatorio tras CADA paso

1. **Consola:** cero errores y cero warnings nuevos (salvo avisos ya existentes y documentados).
2. **Jugabilidad:** partida real o recorrido equivalente; comprobar que lógica, físicas, colisiones, controles y puntuación siguen idénticos.
3. **Rendimiento:** FPS (medio y peor 5 %), draw calls, triángulos y memoria comparados con la línea del paso 0.
4. **Capturas:** misma cámara, mismo punto de partida, al menos 3 escenas; compara antes/después.
5. **Presupuesto:** si se supera o algo se rompe → **revierte ese paso**, restaura la copia anterior e informa del motivo con la evidencia. Nunca sigas acumulando pasos sobre uno roto.

## Niveles de calidad

Crea niveles **bajo / medio / alto** con selección manual (y detección inicial razonable según pantalla o `devicePixelRatio`), gobernando:

| Ajuste | Bajo | Medio | Alto |
| --- | --- | --- | --- |
| Pixel ratio | ≤ 1 | ≤ 1,5 | ≤ 2 |
| Sombras | off / 1024 | 2048 | 2048–4096 |
| AO | off | sutil | completo |
| Bloom | off | moderado | completo |
| Reflejos | off | resolución reducida | completos |
| Voces de audio | ≤ 2 | ≤ 4 | ≤ 8 |

## Cierre

- Prueba en **escritorio y móvil**, juega una partida completa, revisa consola y fugas de memoria (geometrías/texturas no liberadas al reiniciar).
- Entrega un informe con: métricas **antes y después**, cambios aplicados (paso a paso), pasos **omitidos o mantenidos** con motivo, capturas comparadas y límites conocidos (por ejemplo, si el audio no se pudo escuchar en el entorno de pruebas).
