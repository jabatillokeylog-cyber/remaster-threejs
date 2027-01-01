---
name: game-physics-architect
description: Audita, detecta fisicas ausentes o rotas y programa e implementa activamente las reglas minimas obligatorias de fisica realista, logica interna, colisiones, biomecanica, saltos y parkour, vuelo y aerodinamica, balistica, destruccion estructural, vehiculos, fluidos, termodinamica, electricidad, cuerdas, sigilo e IA en videojuegos 2D y 3D. Usala siempre que el usuario pida crear, mejorar, revisar, completar o programar mecanicas, fisicas o reglas del mundo en un juego.
---
# Game Physics Architect

Esta skill establece el **contrato fisico y logico completo** que todo videojuego, prototipo o entorno interactivo (2D o 3D) debe cumplir, y obliga al asistente a **buscar activamente que fisicas o reglas faltan en el proyecto, corregir las que esten rotas e implementarlas directamente en el codigo del juego**.

## When to Use

- Al crear desde cero o ampliar un videojuego o simulacion interactiva (2D, 3D, HTML5 Canvas, Three.js, Perchance, motores web o nativos).
- Cuando el usuario entregue codigo de un juego existente y pida mejorarlo, revisarlo, darle realismo o añadirle mecanicas.
- Cuando se implementen o depuren colisiones, movimiento, saltos, parkour, vuelo, viento, combate, balistica, explosiones, destruccion, vehiculos, fluidos, fuego, electricidad, cuerdas, sigilo o IA.

---

## Protocolo Obligatorio: Deteccion, Resolucion e Implementacion Activa

Cada vez que trabajes sobre un juego (nuevo o existente), ejecuta este ciclo completo sin limitarte a dar consejos teoricos:

1. **Escaneo de Fisicas Ausentes o Rotas:** Analiza los elementos presentes en el juego (personajes, proyectiles, edificios, vehiculos, agua, viento, enemigos, terrenos) y cruzalos con los **15 Dominios Obligatorios** de abajo. Identifica tanto:
   - *Fisicas rotas:* Comportamientos inconsistentes (atravesar muros sin estado fantasma, bloques flotando, coches sobre railes, saltar en el aire sin apoyo).
   - *Fisicas ausentes pero necesarias:* Mecanicas que el escenario pide a gritos pero aun no existen (ej. hay explosivos pero no onda expansiva ni reaccion en cadena; hay muros altos pero no agarre de salientes; hay fuera de pista pero no cambio de adherencia ni derrape; hay agua pero no flotabilidad ni frenado).
2. **Investigacion y Contraste de Parametros:** Si existe cualquier duda sobre como debe comportarse una interaccion, material o convencion del genero:
   - Contrasta las leyes fisicas reales (balistica, sustentacion, friccion, Arquimedes, conduccion electrica) o los estandares probados del genero (*coyote time*, *jump buffering*, *mantling*, *hitstop*, *downforce*, conos de vision) antes de fijar constantes.
   - Vincula cualquier excepcion deliberada (atravesar paredes, doble salto, gravedad cero) a una propiedad explicita (`isGhost = true`, `canDoubleJump = true`), nunca a una omision.
3. **Implementacion Directa en el Codigo:** No dejes las correcciones en una lista de sugerencias. Escribe, integra y entrega el codigo funcional con todas las fisicas ausentes y corregidas ya programadas, listas para ejecutarse, resumiendo brevemente que fisicas faltaban y como quedaron integradas.

---

## Reglas Minimas Obligatorias del Mundo (15 Dominios)

### 1. Solidez, Colisiones y Permisos de Paso
- **Solidez por defecto:** Ningun actor, vehiculo, objeto dinamico ni proyectil atraviesa paredes, suelos, techos ni elementos solidos.
- **Prevencion de efecto tunel (*tunneling*):** Para cuerpos rapidos (proyectiles, vehiculos a alta velocidad, caidas libres), implementa deteccion continua (*raycast*, *swept AABB/OBB* o sub-pasos fisicos) antes de confirmar el desplazamiento.
- **Resolucion limpia de penetracion:** Si dos cuerpos solidos llegan a solaparse, separalos por el vector minimo de penetracion (MTV) antes del siguiente fotograma y transfiere o conserva su momento lineal segun masa y coeficiente de restitucion.
- **Jerarquia de capas de colision:** Separa capas logicas (terreno estatico, actores, proyectiles, desencadenadores/*triggers*, objetos recolectables) para evitar colisiones absurdas.
- **Excepciones explicitas:** Un cuerpo solo atraviesa a otro si existe una regla declarada para ambos (modo fantasma `isGhost`, modo espectador, plataformas atravesables unicamente desde abajo hacia arriba, proyectiles etereos).

### 2. Masa, Inercia, Gravedad y Locomocion Terrestre
- **Inercia y rozamiento real:** Ningun cuerpo pasa de velocidad cero a maxima (ni se detiene en seco) en un solo fotograma salvo proyectiles impulsados; implementa aceleracion progresiva, rozamiento contra el suelo y resistencia aerodinamica.
- **Pendientes y escalones:** Define un angulo maximo de pendiente caminable (ej. 40-45 grados) a partir del cual el personaje desliza hacia abajo, y gestiona escalones bajos sin atascos.
- **Conservacion del momento en plataformas moviles:** Si el personaje camina o salta sobre un vehiculo, ascensor o plataforma en movimiento, hereda la velocidad de esa superficie al despegar.

### 3. Saltos, Escalada y Parkour
- **Fisica fundamental del salto:** Impulso vertical inicial, aceleracion gravitatoria constante hacia abajo y deteccion fiable de contacto con el suelo (`isGrounded`) antes de permitir otro salto (salvo doble salto o vuelo declarado).
- **Calibracion segun la naturaleza del personaje:**
  - *Humano o criatura pesada / realista:* Salto contenido, inercia marcada, escaso control en el aire y daño por caida proporcional a la velocidad vertical de impacto.
  - *Personaje agil o plataformero arcade:* Altura de salto variable segun duracion de pulsacion, gravedad aumentada en descenso, *coyote time* (80-120 ms) y *jump buffering* (100-150 ms).
  - *Criatura ligera o baja gravedad:* Impulso prolongado, caida lenta y mayor desplazamiento horizontal.
- **Mecanicas de Parkour y Agilidad Vertical:**
  - *Agarre de salientes (Ledge Grab / Mantling):* Al alcanzar el borde superior de un muro dentro de un margen vertical valido, transiciona a agarre, frena la caida y permite trepar sin atravesar geometria.
  - *Salto de obstaculos (Vaulting):* Al correr hacia un obstaculo bajo, lo sortea conservando la inercia horizontal.
  - *Carrera y salto en pared (Wall Run / Wall Jump):* Correr en angulo contra una pared lisa permite desplazarse brevemente por friccion dinamica; al saltar desde la pared, impulsa en direccion opuesta a la normal del muro mas componente vertical, con enfriamiento para evitar escalada infinita en el mismo muro.
  - *Amortiguacion y rodamiento (Landing Roll):* Caer desde altura intermedia permite rodar si hay velocidad horizontal, mitigando daño por caida y conservando inercia.
  - *Deslizamiento (Slide):* Agacharse corriendo convierte el impulso en deslizamiento con friccion reducida y reduce la *hitbox* superior.

### 4. Vuelo, Aerodinamica, Viento y Caida Libre
- **Sustentacion y propulsion (prohibido flotar sin motivo):**
  - *Aves, criaturas aladas o aviones:* Requieren velocidad minima de avance para generar sustentacion; si pierden velocidad o suben demasiado en vertical, entran en perdida (*stall*) y caen hasta recuperar velocidad aerodinamica.
  - *Drones, helicopteros o propulsores:* Mantienen altura mediante empuje vertical continuo con inercia al frenar; al inclinar el cuerpo (*pitch* / *roll*), parte del empuje se convierte en avance horizontal.
  - *Planeadores, paracaidas y caida libre:* La resistencia del aire (*drag*) limita la velocidad terminal; abrir paracaidas o planeador multiplica la superficie aerodinamica, frenando el descenso y generando planeo controlado.
- **Viento, corrientes y turbulencias:**
  - *Vector de viento ambiental:* Aplica fuerza continua proporcional a la superficie expuesta e inversa a la masa (desvia hojas, humo, flechas, paracaidas y planeadores; afecta poco a rocas o vehiculos).
  - *Corrientes ascendentes y termicas:* Columnas de aire caliente o ventiladores impulsan hacia arriba a entidades en planeo o particulas ligeras.
  - *Oclusion del viento:* Muros y edificios actuan como cortavientos creando zonas de calma a sotavento.

### 5. Proyectiles, Balistica e Impactos por Material
- **Trayectoria y vida util:** Velocidad finita, dispersion segun precision/movimiento/retroceso, caida progresiva por gravedad (salvo haces de energia pura), desvio por viento lateral y alcance o tiempo de vida maximo.
- **Respuesta al impacto segun material:**
  - *Angulo rasante o superficie muy dura:* Rebote (*ricochet*) con perdida de energia y cambio de trayectoria.
  - *Material blando o delgado (madera fina, tela, cristal):* Penetracion con reduccion de velocidad y daño residual.
  - *Impacto directo:* Particulas acordes al material (chispas, polvo, astillas, salpicadura), marcas (*decals*), sonido de impacto y transferencia de impulso fisico.

### 6. Combate Cuerpo a Cuerpo, Cajas de Daño y Retroceso
- **Separacion entre Hurtbox y Hitbox:** Diferencia el volumen vulnerable (*hurtbox*) del volumen activo del golpe (*hitbox*), activando la *hitbox* solo durante los fotogramas reales del impacto.
- **Feedback fisico del golpe:** Aplica retroceso (*knockback*) proporcional a fuerza y masa, breve congelacion de impacto (*hitstop* de 30-70 ms) y ventanas de invulnerabilidad para evitar daño duplicado en un mismo fotograma.

### 7. Explosiones y Onda Expansiva
- **Anatomia fisica de una detonacion:** Calcula un volumen de efecto dividido en zonas:
  - *Nucleo o epicentro:* Daño maximo, fractura inmediata de materiales fragiles e ignicion de inflamables.
  - *Radio medio:* Atenuacion del daño segun distancia (inversa o lineal) e impulso fisico radial que lanza objetos dinamicos, escombros y personajes hacia afuera y ligeramente hacia arriba.
  - *Onda sensorial y retardo:* Particulas, destello, humo persistente, sacudida de camara proporcional a cercania y retardo sonoro a larga distancia.
- **Oclusion y cobertura:** Una pared gruesa o cobertura solida entre el epicentro y un actor atenua o bloquea daño y empuje.
- **Reacciones en cadena:** Si la onda alcanza barriles explosivos, combustible, municion o estructuras inestables, detonalos con desfase (50-150 ms).

### 8. Integridad Estructural, Peso y Derrumbes
- **Prohibido flotar en el aire:** Ningun bloque, muro, puente, techo o edificio queda suspendido tras destruir su base o puntos de anclaje.
- **Propagacion de colapso:** Al destruir un soporte, verifica conectividad estructural hasta el terreno firme. Toda pieza sin sustento pasa a cuerpo dinamico (`isStatic = false`) con gravedad, rotacion y colision.
- **Comportamiento diferenciado de materiales:** Cristal (fragil, estalla), madera (astilla y arde), piedra/hormigon (alta resistencia, agrieta y colapsa sin base), metal (deforma, desvia disparos ligeros y conduce calor/electricidad).

### 9. Vehiculos, Traccion y Superficies de Terreno
- **Separacion entre orientacion y velocidad:** El vector de movimiento es independiente del angulo del morro para permitir derrapes reales e inercia en curva.
- **Adherencia y friccion por rueda y superficie:** Cambia en tiempo real segun el terreno pisado:
  - *Asfalto / pista seca:* Agarre alto, respuesta directa y frenada corta.
  - *Tierra / grava / arena:* Menor traccion, frenada larga, estela de polvo y deslizamiento en curva.
  - *Hierba / barro / hielo / agua:* Perdida brusca de friccion lateral; al salir del circuito o girar/acelerar brusco fuera de pista, entra en derrape (subviraje o sobreviraje) hasta recuperar superficie firme.
- **Suspension, centro de gravedad y choques:** Centro de gravedad bajo, compresion de suspension en saltos/baches y deformacion o frenado proporcional al angulo de choque.

### 10. Fluidos, Agua y Corrientes
- **Flotabilidad por densidad (Arquimedes):** Calcula volumen sumergido y aplica empuje ascendente (objetos ligeros flotan y oscilan; pesados se hunden frenados por viscosidad).
- **Resistencia del medio y corrientes:** Reduce velocidad de movimiento, apaga fuego, frena proyectiles, amortigua sonido, genera salpicaduras/burbujas y aplica arrastre en rios o cascadas.

### 11. Fuego, Temperatura y Propagacion Elemental
- **Combustibilidad por material:** Prende y propaga solo en materiales inflamables (madera seca, vegetacion, tela, aceite, gas), nunca en piedra desnuda o metal limpio.
- **Ciclo del fuego:** Consume combustible en tiempo finito, emite luz, humo y calor (corrientes ascendentes) y se extingue con agua, falta de oxigeno o agotamiento.

### 12. Electricidad y Conductividad
- **Circuito y conductores:** Requiere fuente de energia y medio conductor (agua, metal, cables intactos); los aislantes (goma, madera seca, piedra) bloquean el paso y transmiten descarga continua en volumenes electrificados hasta cortar la fuente.

### 13. Cuerdas, Cadenas, Poleas y Restricciones
- **Tension, longitud maxima y rotura:** Limita la distancia maxima entre puntos redirigiendo velocidad hacia movimiento pendular o arrastre, y rompe la union si supera su carga maxima o sufre corte/fuego.

### 14. Iluminacion, Visibilidad y Propagacion del Sonido
- **Lineas de vision y acustica real:** Bloquea vision ante muros, humo denso u oscuridad; genera radios de alerta sonora segun intensidad del ruido, atenuados por paredes y amplificados en metal o cristal.

### 15. Inteligencia Artificial, Limites del Mundo y Causalidad
- **Simetria de reglas y percepcion sin omnisciencia:** Enemigos y NPCs obedecen las mismas leyes fisicas que el jugador y solo reaccionan a lo que ven, oyen o les alertan.
- **Contencion y causalidad del mundo:** Escenario con limites coherentes (nunca vacio infinito sin respuesta), mecanismos logicos (llaves, interruptores, placas de peso real, cerraduras destructibles) e inventario/recursos coherentes.

---

## Implementation Workflow

1. **Auditar e inventariar el juego:** Revisa el codigo o diseño actual, lista que fisicas estan rotas y detecta cuales de los 15 dominios aplican al escenario pero aun no existen.
2. **Establecer el contrato fisico:** Fija escala (`1 unidad = 1 metro`), gravedad base, viento, capas de colision y excepciones explicitas.
3. **Simulacion determinista independiente de FPS:** Ejecuta toda la fisica en paso fijo (`fixedDeltaTime`, ej. `1/60 s`) con tope de `dt` (`Math.min(dt, 0.05)`).
4. **Programar e integrar las fisicas:** Implementa directamente en el codigo tanto las correcciones como las fisicas ausentes detectadas y valida casos limite (esquinas en diagonal, bordes de salto, parkour, viento en vuelo, explosiones tras cobertura, derrumbes y derrapes fuera de pista).

## Gotchas

- **Limitarse a diagnosticar sin programar:** Nunca entregues solo una lista teorica de fallos si hay codigo o prototipo sobre el que actuar; implementa directamente las fisicas faltantes y corregidas.
- **Dependencia del framerate:** Nunca multipliques velocidades por un `deltaTime` sin tope; un cambio de pestaña hara que los actores atraviesen paredes.
- **Salto infinito en paredes o parkour:** Limpia la velocidad vertical previa antes del impulso de *wall-jump* o *mantling* y añade enfriamiento (150-200 ms) para evitar escalar infinito el mismo muro.
- **Vuelo sin sustentacion ni drag:** No muevas entidades voladoras sumando coordenadas sin gravedad ni resistencia del aire.
- **Elementos destructibles congelados:** Cambia los bloques a dinamicos (`isStatic = false`) en cuanto pierdan su punto de apoyo o reciban daño estructural.
