# SPEC 03 — Power Pellets y modo asustado

> **Status:** Implemented
> **Depends on:** SPEC 01, SPEC 02
> **Date:** 2026-08-11
> **Objective:** Implementar Power Pellets en las esquinas del laberinto que permiten a Pac-Man comer fantasmas, activando modo asustado con cambio visual, aumento de velocidad del 15% para Pac-Man, y comportamiento de huida para los fantasmas.

## Scope

**In:**

- Agregar 4 Power Pellets en las esquinas del laberinto, sin regeneración
- Implementar modo asustado para fantasmas con duración de 10 segundos (acumulativo si se comen múltiples Power Pellets)
- Cambiar apariencia de fantasmas a color azul con parpadeo blanco en los últimos 2 segundos del efecto
- Implementar comportamiento de huida para fantasmas asustados usando distancia Manhattan (dirección opuesta a Pac-Man)
- Aumentar velocidad de Pac-Man un 15% durante el power-up (calculado sobre la velocidad actual: 0.0875 * 1.15 = 0.100625)
- Permitir a Pac-Man comer fantasmas asustados, enviándolos al cage con salida escalonada del SPEC 02
- Otorgar 50 puntos por comer Power Pellet
- Otorgar 200 puntos por comer cada fantasma asustado
- Renderizar Power Pellets como dots más grandes (4x el tamaño normal) con animación de parpadeo
- Fantasmas dentro del cage (`inPen: true`) no se vuelven asustados hasta salir del cage

**Out of scope (for future specs):**

- Efectos de sonido al comer Power Pellets o fantasmas
- Regeneración de Power Pellets después de ser comidos
- Niveles adicionales o dificultad progresiva basada en Power Pellets
- Multiplicador de puntos creciente por fantasmas comidos consecutivamente (200, 400, 800, 1600)
- Power-ups adicionales (frutas, otros items)

## Data model

```js
// maze.js - MAZE incluye Power Pellets en las esquinas
// Representados con valor 3 en el array (1 = pared, 0 = dot, 3 = power pellet)
// Posiciones en las 4 esquinas del laberinto

// game.js - Nuevas constantes
const POWER_PELLET_DURATION = 600;  // 10 segundos a 60fps
const POWER_PELLET_POINTS = 50;
const GHOST_EAT_POINTS = 200;
const PACMAN_POWERED_SPEED = PACMAN_SPEED * 1.15;  // 0.0875 * 1.15 = 0.100625
const SCARED_BLINK_START = 480;  // Últimos 2 segundos (10s - 2s = 8s = 480 frames)

// game.js - Ghost objects incluyen propiedades de modo asustado
ghosts: GHOST_STARTS.map( ( g, index ) => ( {
  x: g.x,
  y: g.y,
  dir: 'up',
  speed: g.speed,
  kind: g.kind,
  color: g.color,
  inPen: true,
  releaseTimer: RELEASE_DELAYS[ g.kind ],
  scared: false,              // Nuevo: flag de modo asustado
  originalColor: g.color      // Nuevo: guardar color original para restaurar
} ) )

// game.js - Game state incluye timer de power-up
game.powerTimer = 0;          // Countdown del efecto power-up
game.powerActive = false;     // Flag de si el power-up está activo
```

Convenciones:

- Power Pellets representados con valor 3 en el array MAZE (diferente de dots normales con valor 0)
- `scared: true` indica que el fantasma está en modo asustado
- `originalColor` preserva el color del fantasma para restaurarlo al terminar el efecto
- `powerTimer` cuenta regresivamente desde `POWER_PELLET_DURATION` hasta 0
- Velocidad aumentada: `PACMAN_POWERED_SPEED = 0.100625` celdas/frame

## Implementation plan

1. **Agregar Power Pellets al MAZE en maze.js.** Colocar 4 Power Pellets (valor 3) en las esquinas del laberinto. Verificación manual: el mapa debe cargar mostrando 4 dots más grandes en las esquinas.

2. **Implementar renderizado de Power Pellets en render.js.** Dibujar Power Pellets como dots 4 veces más grandes que los dots normales, con animación de parpadeo (alternar visibilidad cada 10 frames). Verificación manual: los 4 Power Pellets deben parpadear en las esquinas.

3. **Inicializar propiedades de power-up en createGame.** Agregar `powerTimer`, `powerActive`, y las propiedades `scared` y `originalColor` a cada fantasma. Verificación manual: inspeccionar el objeto `game` en consola, debe tener las nuevas propiedades.

4. **Implementar detección de Power Pellets en update.** Cuando Pac-Man come un Power Pellet (valor 3 en MAZE), establecer el valor a 0 (comido), sumar 50 puntos, establecer `powerActive = true`, y acumular `powerTimer += POWER_PELLET_DURATION`. Marcar todos los fantasmas fuera del cage como asustados (`scared = true`). Verificación manual: al comer un Power Pellet, el contador de puntos debe aumentar en 50 y el timer debe activarse.

5. **Implementar timer de power-up en update.** Decrementar `powerTimer` cada frame. Si llega a 0, establecer `powerActive = false` y restaurar todos los fantasmas a su estado normal (`scared = false`, color original, velocidad normal). Verificación manual: después de 10 segundos, los fantasmas deben volver a su comportamiento y color normales.

6. **Implementar velocidad aumentada de Pac-Man.** Cuando `powerActive === true`, usar `PACMAN_POWERED_SPEED` en lugar de `PACMAN_SPEED`. Al terminar el efecto, restaurar `PACMAN_SPEED`. Verificación manual: Pac-Man debe moverse notablemente más rápido durante el power-up.

7. **Implementar comportamiento de huida en decideGhost.** Cuando un fantasma está en modo asustado (`scared === true`) y no está en el cage (`inPen === false`), calcular la dirección opuesta a Pac-Man usando distancia Manhattan (elegir la dirección que maximice la distancia). Verificación manual: los fantasmas asustados deben huir de Pac-Man.

8. **Implementar renderizado de fantasmas asustados.** Cuando un fantasma está en modo asustado, dibujarlo en color azul. Si `powerTimer < SCARED_BLINK_START` (últimos 2 segundos), alternar entre azul y blanco cada 10 frames. Verificación manual: los fantasmas asustados deben ser azules, con parpadeo blanco en los últimos 2 segundos.

9. **Implementar colisión con fantasmas asustados.** Cuando Pac-Man colisiona con un fantasma asustado, otorgar 200 puntos, establecer `scared = false`, restaurar color original, mover el fantasma al cage (`inPen = true`), y reiniciar su `releaseTimer` según SPEC 02. Verificación manual: al comer un fantasma asustado, debe desaparecer del mapa y reaparecer en el cage con salida escalonada.

10. **Prueba de integración completa.** Jugar varias partidas para verificar que: los Power Pellets aparecen en las esquinas y parpadean, al comerlos los fantasmas se vuelven azules y huyen, Pac-Man se mueve más rápido, al comer un fantasma regresa al cage, el efecto dura 10 segundos y los fantasmas parpadean en blanco en los últimos 2 segundos. Verificación: todos los criterios de aceptación se cumplen.

## Acceptance criteria

- [ ] Hay exactamente 4 Power Pellets en las esquinas del laberinto
- [ ] Los Power Pellets se renderizan como dots 4 veces más grandes que los dots normales
- [ ] Los Power Pellets tienen animación de parpadeo (alternan visibilidad)
- [ ] Los Power Pellets no se regeneran después de ser comidos
- [ ] Al comer un Power Pellet, se otorgan exactamente 50 puntos
- [ ] Al comer un Power Pellet, el `powerTimer` se establece o acumula a 600 frames (10 segundos)
- [ ] Los fantasmas fuera del cage se vuelven asustados inmediatamente al activarse el power-up
- [ ] Los fantasmas dentro del cage (`inPen: true`) NO se vuelven asustados hasta salir del cage
- [ ] Los fantasmas asustados se renderizan en color azul
- [ ] En los últimos 2 segundos del efecto, los fantasmas asustados parpadean entre azul y blanco
- [ ] Los fantasmas asustados huyen de Pac-Man calculando la dirección opuesta usando distancia Manhattan
- [ ] La velocidad de Pac-Man durante el power-up es exactamente 0.100625 celdas/frame (15% más que 0.0875)
- [ ] Al terminar el efecto, Pac-Man vuelve a velocidad normal (0.0875 celdas/frame)
- [ ] Al comer un fantasma asustado, se otorgan exactamente 200 puntos
- [ ] Al comer un fantasma asustado, el fantasma regresa al cage (`inPen: true`) y usa la salida escalonada del SPEC 02
- [ ] Comer un segundo Power Pellet mientras el efecto está activo acumula el tiempo (10s + 10s = 20s)
- [ ] Al terminar el efecto, los fantasmas vuelven inmediatamente a su comportamiento normal y color original
- [ ] El juego carga sin errores en la consola del navegador
- [ ] El gameplay es fluido y las mecánicas funcionan correctamente en conjunto

## Decisions

- **Sí:** 4 Power Pellets fijos en las esquinas, sin regeneración. Comportamiento clásico de Pac-Man, simple y predecible.
- **No:** Power Pellets en posiciones aleatorias o con regeneración. Añade complejidad innecesaria y cambia el balance del juego.
- **Sí:** Duración de 10 segundos con acumulación de tiempo. Balance entre oportunidad estratégica y caos controlado.
- **No:** Duración fija sin acumulación. Limita las opciones estratégicas del jugador.
- **Sí:** Fantasmas asustados en azul con parpadeo blanco en los últimos 2 segundos. Feedback visual claro del estado y tiempo restante.
- **No:** Fantasmas asustados en gris o sin parpadeo. Menos feedback visual para el jugador.
- **Sí:** Fantasmas asustados huyen usando distancia Manhattan (dirección opuesta a Pac-Man). Comportamiento clásico y predecible.
- **No:** Huida aleatoria o con otros algoritmos. Menos consistente con el resto del juego que usa Manhattan.
- **Sí:** Aumento de velocidad del 15% calculado sobre la velocidad actual (0.0875 * 1.15). Mantiene las proporciones después de la reducción del SPEC 02.
- **No:** Cálculo sobre velocidad original o valor fijo. Rompería el balance establecido en SPEC 02.
- **Sí:** 50 puntos por Power Pellet, 200 puntos por fantasma comido. Valores clásicos de Pac-Man, simples y efectivos.
- **No:** Multiplicador creciente por fantasmas consecutivos (200, 400, 800, 1600). Añade complejidad y puede desbalancear el scoring.
- **Sí:** Fantasmas comidos regresan al cage con salida escalonada del SPEC 02. Reutiliza lógica existente y mantiene consistencia.
- **No:** Fantasmas desaparecen permanentemente o regresan con comportamiento diferente. Desperdiciaría la lógica del SPEC 02.
- **Sí:** Fantasmas en el cage no se vuelven asustados hasta salir. Más justo para el jugador y evita situaciones confusas.
- **No:** Fantasmas asustados dentro del cage. Crearía situaciones extrañas donde el jugador puede "cazar" fantasmas que aún no han salido.
- **No:** Efectos de sonido. Fuera del scope de este spec, puede añadirse en un spec futuro dedicado a audio.

## What is **not** in this spec

- Efectos de sonido (sonidos al comer Power Pellets o fantasmas). Puede ir en un spec futuro dedicado a audio.
- Regeneración de Power Pellets después de ser comidos. Cambiaría fundamentalmente el balance del juego.
- Multiplicador de puntos creciente por fantasmas comidos consecutivamente. Añade complejidad innecesaria.
- Power-ups adicionales (frutas, otros items). Cada uno de esos, si llega, va en su propio spec.
- Niveles adicionales o dificultad progresiva. Puede abordarse en un spec futuro.
- Modificación del comportamiento de IA de los fantasmas fuera del modo asustado. Los comportamientos de SPEC 01 no se tocan.

Cada uno de esos, si se implementa, va en su propio spec.
