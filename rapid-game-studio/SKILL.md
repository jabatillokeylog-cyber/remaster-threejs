---
name: rapid-game-studio
description: Orquesta la creacion rapida y completa de videojuegos 2D y 3D en 4 fases encadenadas (nucleo ultra-optimizado, poblamiento de personajes/paisajes/objetos, auditoria e inyeccion fisica con game-physics-architect y acabado visual/audio con remaster-threejs o pulido 2D). Usala siempre que el usuario pida crear, generar, prototipar o construir un videojuego, o use comandos como /base, /populate, /physics, /remaster, /3d, /2d, /arcade, /sim o /mobile.
---
# Rapid Game Studio

Esta skill actua como **directora de produccion y orquestadora** para crear videojuegos completos a partir de ordenes cortas o comandos rapidos. Construye primero una base ultra-optimizada y ligera, la puebla con todos los personajes, paisajes y objetos necesarios, y delega despues el rigor fisico/logico a `game-physics-architect` y el acabado visual/sonoro a `remaster-threejs` (o su equivalente 2D).

## When to Use

- Cuando el usuario pida crear, programar, generar o prototipar un videojuego nuevo (de cualquier genero: accion, carreras, disparos, match-3, cartas, estrategia, sigilo, arcade o escape room).
- Cuando el usuario utilice comandos de produccion rapida (`/base`, `/populate`, `/physics`, `/remaster`, `/3d`, `/2d`, `/arcade`, `/sim`, `/mobile`, `/sandbox`).
- Cuando se necesite transformar una idea breve en un juego autocontenido, jugable de principio a fin y sin elementos incompletos.

---

## Sistema de Comandos Rapidos (DSL)

Interpreta estas etiquetas opcionales dentro de la peticion del usuario (si no se especifican, aplica los valores por defecto inteligentes):

- **Sin comandos (por defecto):** Ejecuta automaticamente el pipeline completo **Fase 1 -> Fase 2 -> Fase 3 -> Fase 4** y entrega el juego terminado.
- `/base [idea]`: Ejecuta solo **Fase 1 + Fase 2** (nucleo ultra-optimizado + escenario y actores en primitivas limpias, 100% jugable).
- `/populate [detalles]`: Amplia la **Fase 2** sobre un juego existente añadiendo nuevos enemigos, zonas de mapa, puzles u objetos interactivos antes de aplicar fisicas.
- `/physics`: Ejecuta la **Fase 3** llamando a `game-physics-architect` para auditar e inyectar todas las fisicas y reglas logicas que falten.
- `/remaster`: Ejecuta la **Fase 4** llamando a `remaster-threejs` (si es Three.js) o aplicando pulido visual/sonoro 2D.
- `/3d` | `/2d`: Fuerza motor Three.js o Canvas 2D/DOM. (Por defecto: Three.js para mundos 3D, accion, disparos, carreras y escape room 3D; Canvas 2D/DOM para match-3, cartas y arcade 2D puro).
- `/arcade` | `/sim`: Ajusta la calibracion fisica de `game-physics-architect` (respuesta rapida y asistida vs. inercia realista y penalizaciones estrictas).
- `/mobile`: Inyecta controles tactiles adaptativos (joystick flotante, botones contextuales o gestos *tap/swipe/drag*) listos para movil y APK.
- `/sandbox`: Añade un panel plegable minimo para modificar parametros en vivo (gravedad, viento, velocidad, reiniciar oleadas o generar objetos).

---

## Pipeline Obligatorio en 4 Fases

### Fase 1: Nucleo Ultra-Optimizado (Arquitectura Base)
Construye el esqueleto tecnico mas ligero, limpio y rapido posible en un unico archivo autocontenido:
1. **Motor y version explicita:** Si usa Three.js, declara claramente la version (`importmap` / CDN y `THREE.REVISION`) para que `remaster-threejs` pueda auditarla sin conflictos.
2. **Separacion modular limpia:** Estructura el codigo en bloques desacoplados:
   - `CONFIG`: Escala (`1 unidad = 1 metro`), constantes del genero y presupuesto de rendimiento.
   - `WORLD_STATE`: Entidades, inventario/mazo/tablero, estado de partida (`START`, `PLAYING`, `PAUSED`, `WIN`, `GAMEOVER`).
   - `PHYSICS_STEP(fixedDt)`: Bucle determinista independiente de FPS (`Math.min(dt, 0.05)`) o cola de estados por turno/cascada.
   - `GAME_EVENTS`: Emisor centralizado de eventos semanticos (`onJump`, `onLand`, `onShoot`, `onHit`, `onExplosion`, `onDrift`, `onCardPlay`, `onMatch`, `onUnlock`, `onCollapse`) para que la Fase 4 conecte el audio sin tocar la logica.
   - `RENDER_PIPELINE`: Escena base limpia sin postprocesado, sombras pesadas ni luces duplicadas para dejar el terreno virgen a `remaster-threejs`.
3. **Bucle de juego cerrado:** Pantalla de inicio superpuesta, HUD minimo y legible, controles PC + tactil (`/mobile`), condicion real de victoria/derrota y boton de reinicio instantaneo sin recargar la pagina.

### Fase 2: Poblamiento de Escenario, Personajes y Entidades
Introduce todos los actores, paisajes y elementos interactivos necesarios para que el juego tenga sentido y sea jugable de principio a fin, utilizando **geometrias primitivas ligeras y colores planos identificables** (sin texturas pesadas ni shaders aun):
- **Elenco de personajes/actores:** Protagonista articulado por bloques basicos, enemigos diferenciados por rol (patrulla, tirador, perseguidor, jefe), NPCs o rivales con logica basica.
- **Paisaje y arquitectura del nivel:** Terreno completo con desniveles, rampas, edificios o salas conectadas, zonas de superficie diferenciada (asfalto, tierra, hierba, hielo, agua), limites claros del mundo y puntos de referencia visuales.
- **Elementos interactivos y objetivos:** Obstaculos de parkour, coberturas de distintos materiales, barriles explosivos, interruptores, puertas/cerraduras, cartas/mazos, tableros validados, metas, *checkpoints* o recolectables.

### Fase 3: Auditoria e Inyeccion Fisica y Logica (`game-physics-architect`)
Activa e integra las reglas de la skill **`game-physics-architect`**:
1. Escanea todos los personajes, paisajes y objetos creados en la Fase 2 contra los **15 Dominios Obligatorios** y la familia del juego.
2. Detecta tanto fisicas rotas como fisicas ausentes que el escenario exige (ej. coche + hierba -> derrape por friccion lateral; edificios + explosivos -> onda expansiva, reaccion en cadena y derrumbe estructural; muros altos -> *mantling* y *wall-jump*; agua -> flotabilidad; cartas/match-3 -> gravedad de fichas, *deadlock* y pila de resolucion).
3. Programa e integra directamente todas estas fisicas dentro de `PHYSICS_STEP` antes de pasar a la fase visual.

### Fase 4: Remaster Visual y Audio Espacial (`remaster-threejs` o Pulido 2D)
Activa la mejora de presentacion **sin alterar ni una sola linea de logica, fisicas, colisiones ni controles**:
- **Si el juego usa Three.js:** Aplica el flujo de **pasos 0 a 16 de `remaster-threejs`**:
  - Sustituye materiales planos por PBR (`MeshStandardMaterial` / `MeshPhysicalMaterial`) y mejora geometrias clave respetando el presupuesto de FPS.
  - Configura sRGB + ACESFilmic una sola vez, cielo/IBL (`PMREMGenerator`), sombras suaves ajustadas, niebla atmosferica, particulas/estelas y cadena de postproceso (`Render -> AO -> Bloom -> OutputPass -> SMAA`).
  - Construye el motor Web Audio API con buses, compresor, desbloqueo al primer gesto, espacialidad `PannerNode` HRTF ligada a la camara y sonidos enganchados a `GAME_EVENTS`.
- **Si el juego es 2D (Canvas/DOM):** Aplica el pulido equivalente: texturas/degradados procedurales, iluminacion 2D/sombras de contacto, particulas de impacto/combo, sacudida de camara proporcional y audio procedural Web Audio API conectado a `GAME_EVENTS`.

---

## Matriz de Casuisticas por Familia de Juego (9 Arquetipos)

Antes de ejecutar la Fase 1, clasifica la peticion en una o varias de estas 9 familias (si es un hibrido, combina ambas):

1. **Accion, Aventura, Plataformas y Parkour:**
   - *Fases 1-2:* Control en tiempo real, `isGrounded`, plataformas estaticas/moviles, muros escalables, salientes, trampas, enemigos y *checkpoints*.
   - *Fase 3:* Inercia, *coyote time*, *jump buffering*, agarre de salientes (*mantling*), *wall-jump*, daño por caida, *hitbox/hurtbox*, *knockback* y *hitstop*.
2. **Conduccion, Carreras, Vuelo y Vehiculos:**
   - *Fases 1-2:* Vector de movimiento independiente del angulo del morro, circuito o espacio aereo, terrenos distintos (asfalto, tierra, hierba, hielo, agua), rampas, rivales con *waypoints* y zonas de viento/termicas.
   - *Fase 3:* Adherencia lateral por rueda y superficie (derrape real fuera de pista), suspension, sustentacion y entrada en perdida (*stall*) en vuelo, desvio por viento y choques con transferencia de energia.
3. **Disparos (FPS / TPS / Shoot 'em up / Top-Down):**
   - *Fases 1-2:* Apuntado preciso, armas con cadencia/recarga, *object pooling* de proyectiles, coberturas de distintos materiales (cristal, madera, piedra, metal), explosivos y enemigos con conos de vision.
   - *Fase 3:* Deteccion continua anti-*tunneling*, caida balistica, rebote (*ricochet*) o penetracion por material, onda expansiva con oclusion tras muros, reacciones en cadena e IA sin omnisciencia.
4. **Tablero, Match-3 y Puzles de Rejilla:**
   - *Fases 1-2:* Cola de estados por turno/cascada (`IDLE -> INPUT_LOCKED -> RESOLVE -> CASCADE -> CHECK_END`), rejilla parametrizable, piezas normales y especiales (bomba, rayo, arcoiris, hielo, bloqueadores) y tablero inicial validado sin combos previos y con jugada posible garantizada.
   - *Fase 3:* Gravedad por columna con rebote elastico, cascadas encadenadas, devolucion con rebote en movimientos invalidos y deteccion de *deadlock* con rebarajado automatico.
5. **Cartas, Deckbuilders y Combate por Turnos:**
   - *Fases 1-2:* Gestor de zonas (mazo, mano, mesa/slots, descarte), recurso de turno (mana/energia), pila de efectos (*stack*), mazos diferenciados, *drag & drop* y bot rival.
   - *Fase 3:* Inercia e inclinacion fisica al arrastrar cartas, retorno elastico si no hay mana o zona valida, resolucion estricta sin bucles infinitos e IA que juega legalmente solo con su mano y mana.
6. **Estrategia (RTS), Tower Defense y Construccion:**
   - *Fases 1-2:* Camara tactica (paneo/zoom), seleccion por caja, reloj con pausa/velocidad, mapa navegable, recursos, torres/edificios con rango, oleadas enemigas y cuadricula de construccion.
   - *Fase 3:* *Pathfinding* sin solapamiento entre unidades, integridad estructural (si cae el soporte cae la estructura), balistica de defensas y economia sin valores negativos.
7. **Sigilo, Terror y Supervivencia:**
   - *Fases 1-2:* Iluminacion/oscuridad, medidor de ruido/visibilidad, estados de IA (`PATRULLA -> SOSPECHA -> COMBATE -> BUSQUEDA`), zonas de luz/sombra, puertas con llaves y superficies ruidosas vs. silenciosas.
   - *Fase 3:* Conos de vision bloqueados por muros/humo, propagacion acustica atenuada por paredes, objetos arrojadizos para distraer e IA que investiga la ultima posicion vista sin hacer trampa.
8. **Arcade Clasico, Deportes y Fisica Pura (Pinball, Billar, Golf, Pong, Tetris):**
   - *Fases 1-2:* Sub-pasos fisicos de alta frecuencia (120-240 Hz internos), mesa/campo/matriz, reglas de falta o linea, marcadores y progresion de dificultad.
   - *Fase 3:* Conservacion exacta de momento lineal y angular, efecto (*spin*), coeficiente de restitucion por superficie y limites estrictos de campo.
9. **Escape Room, Puzles Ambientales e Investigacion:**
   - *Fases 1-2:* Modo exploracion + modo inspeccion en primer plano (*zoom* y rotacion de objetos/candados), grafo aciclico de dependencias (DAG) anti-*softlock*, inventario con combinacion de objetos, habitaciones conectadas, cerraduras, paneles electricos, placas de peso, espejos y pistas ambientales.
   - *Fase 3:* Fisica real de bisagras y cajones con topes de angulo, placas de presion que exigen masa real encima, reflexion optica real en espejos/linternas UV, continuidad de circuitos y prevencion de objetos clave fuera de alcance.

---

## Gotchas

- **Nunca saltar directo al remaster sobre un escenario vacio:** Asegurate de que la Fase 2 haya poblado todos los personajes, terrenos y objetos antes de lanzar la Fase 3 (`game-physics-architect`) y la Fase 4 (`remaster-threejs`), o quedaran entidades sin fisicas o sin materiales PBR.
- **Respetar la frontera de `remaster-threejs`:** En la Fase 4 esta estrictamente prohibido modificar fisicas, colisiones, velocidades, puntuacion o controles; todo ajuste mecanico debe quedar cerrado al terminar la Fase 3.
- **Cero duplicados visuales:** Como la Fase 1 y la Fase 2 usan materiales basicos sin tone mapping, bloom ni sombras complejas, la Fase 4 puede aplicar su cadena completa sin duplicar efectos ni perder FPS.
- **Cero codigo truncado:** Entrega siempre el codigo funcional completo y listo para ejecutar; nunca dejes comentarios tipo `// añadir aqui el resto de enemigos o niveles`.
