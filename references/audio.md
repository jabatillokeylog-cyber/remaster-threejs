# Audio (pasos 13–15)

El audio se conecta **leyendo eventos del juego**, sin alterar la lógica que los dispara. No dupliques un motor de audio que ya exista: ampílalo.

## Paso 13 — Motor de audio y mezcla
- Monta o amplía un grafo Web Audio con buses: `music`, `sfx`, `ambient`, `ui` → `master` → `DynamicsCompressorNode` → `destination`.
- Volumen independiente por bus y mute global que corte al instante (baja el gain del master con `setTargetAtTime` a ~0,01 s y detiene ambiente/bucles en curso).
- Arranca el `AudioContext` **tras un gesto del usuario** (`pointerdown`/`touchstart`/`keydown`) y pausa/reanuda al ocultar o mostrar la pestaña (`visibilitychange`).
- Evita duplicar sonidos existentes: si el juego ya tiene `SoundFX`, `GfxSfx` o samples CC0, reutilízalos y corrige solo mezcla, desbloqueo o mute.

## Paso 14 — Sonidos ligados a eventos
- Haz un inventario de eventos: motor, pasos, impactos, interfaz, ambiente, recogida, victoria/derrota.
- Usa samples con licencia válida (CC0) y síntesis Web Audio donde encaje; varía ligeramente tono (`playbackRate` ±5 %) y volumen para evitar fatiga.
- Limita voces simultáneas por nombre (p. ej. ≤4) y aplica cooldown (≥30–70 ms) para evitar avalanchas al pulsar o chocar repetido.
- Bucles sin cortes: cruza los extremos o usa `loopStart`/`loopEnd` sobre un fragmento con fase continua.

## Paso 15 — Espacialidad y entorno
- Usa `PannerNode` con `panningModel = 'HRTF'` para fuentes situadas en el mundo y sincroniza `AudioListener` con la cámara en cada frame (`positionX/Y/Z`, `forwardX/Y/Z`, `upX/Y/Z` o `setPosition`/`setOrientation`).
- Ajusta `distanceModel`, `refDistance`, `maxDistance` y `rolloffFactor` a la escala del juego.
- Añade reverberación según el entorno (`ConvolverNode` con respuesta breve o send auxiliar) y filtrado por obstáculos donde importe (`BiquadFilterNode` de paso bajo tras una oclusión).
- Doppler calculado variando `playbackRate` según la velocidad relativa fuente/oyente cuando el juego lo pida.
- Prueba con auriculares y con altavoces: la HRTF debe ayudar a localizar sin hacer los efectos confusos ni excesivamente secos.

## Verificación de audio
- Sin izquierda/derecha invertida, sin recortes (pico ≤ −1 dBFS en el master), sin clics al iniciar/parar y sin voces colgadas tras pausar o cambiar de pantalla.
- Mide con `OfflineAudioContext` si necesitas números de duración, pico y RMS; si no puedes oír el resultado en el entorno, dilo explícitamente en el informe.
