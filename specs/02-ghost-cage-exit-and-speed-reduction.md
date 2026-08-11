# SPEC 02 — Salida de fantasmas del cage y reducción de velocidad

> **Status:** Implemented
> **Depends on:** SPEC 01
> **Date:** 2026-08-11
> **Objective:** Solucionar el problema de fantasmas atrapados en el cage implementando liberación escalonada con movimiento sesgado hacia arriba, y reducir la velocidad del juego un 30%.

## Scope

**In:**

- Implementar mecanismo de liberación escalonada para los 4 fantasmas con delays específicos
- Agregar movimiento aleatorio sesgado hacia arriba mientras los fantasmas están dentro del cage
- Hacer a los fantasmas invulnerables a colisiones mientras están dentro del cage
- Reducir la velocidad de Pac-Man y todos los fantasmas en un 30%

**Out of scope (for future specs):**

- Cambios al layout del laberinto
- Modificación del comportamiento de IA de los fantasmas fuera del cage
- Lógica de colisión más compleja (solo invulnerabilidad durante la salida)
- Power pellets, fantasmas asustadizos, o modos especiales

## Data model

```js
// game.js - Ghost objects incluyen propiedades de salida del cage
ghosts: GHOST_STARTS.map( ( g, index ) => ( {
  x: g.x,
  y: g.y,
  dir: 'up',
  speed: g.speed,
  kind: g.kind,
  color: g.color,
  inPen: true,                    // Nuevo: flag de invulnerabilidad
  releaseTimer: RELEASE_DELAYS[ g.kind ]  // Nuevo: countdown para liberación
} ) )

// game.js - Nuevas constantes
const SPEED_FACTOR = 0.7;         // Reducción de velocidad del 30%
const RELEASE_DELAYS = {
  hunter: 0,                      // Rojo: salida inmediata
  ambusher: 300,                  // Rosa: 5 segundos a 60fps
  flanker: 600,                   // Cyan: 10 segundos a 60fps
  random: 900                     // Naranja: 15 segundos a 60fps
};
```

Convenciones:

- `inPen: true` indica que el fantasma está dentro del cage y es invulnerable
- `releaseTimer` cuenta regresivamente desde el delay inicial hasta 0
- Velocidades ajustadas: `PACMAN_SPEED = 0.0875` (0.125 * 0.7), `GHOST_SPEED = 0.07` (0.1 * 0.7)

## Implementation plan

1. **Agregar constantes de velocidad y delays en game.js.** Añadir `SPEED_FACTOR`, `RELEASE_DELAYS`, y ajustar `PACMAN_SPEED` y `GHOST_SPEED`. Verificación manual: las constantes deben estar definidas y accesibles.

2. **Inicializar propiedades de salida del cage en createGame.** Modificar la creación de fantasmas para incluir `inPen: true` y `releaseTimer` basado en el tipo de fantasma. Verificación manual: inspeccionar el objeto `game.ghosts` en consola, todos deben tener `inPen: true`.

3. **Implementar lógica de liberación escalonada en update.** Antes de mover cada fantasma, verificar si `releaseTimer > 0`. Si es así, decrementar el timer y saltar el movimiento. Verificación manual: los fantasmas deben empezar a moverse en orden (rojo inmediatamente, rosa después de 5s, cyan después de 10s, naranja después de 15s).

4. **Implementar movimiento sesgado hacia arriba en decideGhost.** Cuando un fantasma está en el cage (`inPen: true`), modificar la selección de dirección: si 'up' es una opción válida, elegirla con 60% de probabilidad; si no, elegir aleatoriamente entre las opciones disponibles. Verificación manual: los fantasmas dentro del cage deben tender a moverse hacia arriba y eventualmente salir por la puerta.

5. **Implementar detección de salida del cage.** Después de mover cada fantasma, verificar si salió del cage (y < 13). Si es así, establecer `inPen: false`. Verificación manual: cuando un fantasma cruza la puerta, su propiedad `inPen` debe cambiar a `false`.

6. **Implementar invulnerabilidad en detección de colisiones.** Modificar el loop de colisiones en `update` para ignorar fantasmas con `inPen: true`. Verificación manual: Pac-Man no debe perder vidas al colisionar con fantasmas que aún están en el cage.

7. **Ajustar velocidades de Pac-Man y fantasmas.** Multiplicar `PACMAN_SPEED` y `GHOST_SPEED` por `SPEED_FACTOR` (0.7). Verificación manual: el juego debe sentirse notablemente más lento pero jugable.

8. **Prueba de integración completa.** Jugar varias partidas para verificar que: los fantasmas salen del cage en orden, no se quedan atrapados dando vueltas, son invulnerables mientras salen, y la velocidad general es un 30% más lenta. Verificación: todos los criterios de aceptación se cumplen.

## Acceptance criteria

- [ ] Los 4 fantasmas son liberados del cage en orden escalonado (rojo inmediatamente, rosa a los 5s, cyan a los 10s, naranja a los 15s)
- [ ] Los fantasmas dentro del cage se mueven con sesgo hacia arriba (60% probabilidad de elegir 'up' cuando es válido)
- [ ] Los fantasmas eventualmente salen del cage sin quedarse atrapados dando vueltas
- [ ] Los fantasmas son invulnerables a colisiones mientras `inPen: true`
- [ ] La propiedad `inPen` cambia a `false` cuando el fantasma sale del cage (y < 13)
- [ ] La velocidad de Pac-Man es exactamente 0.0875 celdas/frame (30% menos que 0.125)
- [ ] La velocidad de los fantasmas es exactamente 0.07 celdas/frame (30% menos que 0.1)
- [ ] El juego se siente notablemente más lento pero sigue siendo jugable y fluido
- [ ] El juego carga sin errores en la consola del navegador
- [ ] Los fantasmas que ya salieron del cage usan su comportamiento normal (hunter, ambusher, flanker, random)

## Decisions

- **Sí:** Movimiento aleatorio sesgado hacia arriba (60% probabilidad de 'up'). Balance entre comportamiento orgánico y eficiencia para encontrar la salida.
- **No:** Movimiento directo a la puerta. Demasiado robótico y predecible.
- **Sí:** Liberación escalonada con delays fijos (0s, 5s, 10s, 15s). Da tiempo al jugador para comer dots y es similar al Pac-Man clásico.
- **No:** Liberación simultánea de todos los fantasmas. Demasiado caótico y difícil desde el inicio.
- **No:** Liberación basada en puntos o tiempo de juego. Añade complejidad innecesaria para esta versión.
- **Sí:** Invulnerabilidad completa mientras `inPen: true`. Más justo para el jugador.
- **No:** Colisiones habilitadas durante la salida. Castiga al jugador por algo que no puede controlar.
- **Sí:** Reducción de velocidad del 30% aplicada por igual a Pac-Man y fantasmas. Mantiene las proporciones relativas de velocidad.
- **No:** Reducción diferenciada (ej: Pac-Man 30%, fantasmas 20%). Cambiaría el balance de dificultad.
- **Sí:** Usar multiplicador constante `SPEED_FACTOR = 0.7`. Simple y fácil de ajustar.
- **No:** Usar valores hardcoded (0.0875, 0.07). Menos flexible para ajustes futuros.
- **Sí:** Detectar salida del cage por coordenada y < 13. Simple y efectivo.
- **No:** Usar una lista de celdas del cage. Más complejo y propenso a errores.

## What is **not** in this spec

- Modificación del comportamiento de IA de los fantasmas fuera del cage. Cada comportamiento (hunter, ambusher, flanker, random) ya está implementado en SPEC 01 y no se toca.
- Power pellets, fantasmas asustadizos, o modos especiales. Cada uno de esos, si llega, va en su propio spec.
- Cambios al layout del laberinto o la posición del cage.
- Lógica de colisión más compleja (ej: colisiones parciales, zonas seguras).

Cada uno de esos, si se implementa, va en su propio spec.
