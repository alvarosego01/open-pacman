# SPEC 01 — Cuatro fantasmas con comportamientos únicos

> **Status:** Approved
> **Depends on:** Ninguna
> **Date:** 2026-08-11
> **Objective:** Implementar 4 fantasmas con comportamientos clásicos de Pac-Man (persecutor, emboscador, flanqueador, aleatorio) y colores distintivos.

## Scope

**In:**

- Agregar 2 fantasmas adicionales al juego (actualmente hay 2, serán 4)
- Implementar 4 comportamientos únicos: persecutor (hunter), emboscador (ambusher), flanqueador (flanker), aleatorio (random)
- Asignar colores clásicos a cada fantasma: rojo, rosa, cyan, naranja
- Todos los fantasmas inician activos en la pen al comenzar el juego
- Renderizar cada fantasma con su color correspondiente

**Out of scope (for future specs):**

- Nombres individuales para los fantasmas (Blinky, Pinky, etc.)
- Modos de poder (power pellets, fantasmas asustadizos)
- Aparición gradual de fantasmas basada en puntos o tiempo
- Inteligencia artificial avanzada o machine learning

## Data model

```js
// maze.js - GHOST_STARTS expandido a 4 posiciones
const GHOST_STARTS = [
  { x: 13, y: 14, kind: 'hunter', color: '#FF0000' },   // Rojo - Persecutor
  { x: 14, y: 14, kind: 'ambusher', color: '#FFB8FF' }, // Rosa - Emboscador
  { x: 12, y: 14, kind: 'flanker', color: '#00FFFF' },  // Cyan - Flanqueador
  { x: 15, y: 14, kind: 'random', color: '#FFB852' },   // Naranja - Aleatorio
];

// game.js - Ghost objects incluyen color
ghosts: GHOST_STARTS.map( ( g ) => ( {
  x: g.x,
  y: g.y,
  dir: 'up',
  speed: GHOST_SPEED,
  kind: g.kind,
  color: g.color,
} ) )
```

Convenciones:

- Coordenadas: origen arriba-izquierda, celda (x,y)
- Colores en formato hexadecimal RGB
- `kind` identifica el comportamiento: 'hunter', 'ambusher', 'flanker', 'random'

## Implementation plan

1. **Expandir GHOST_STARTS en maze.js.** Agregar 2 nuevas posiciones (12,14) y (15,14) con sus colores y tipos. Verificación manual: el juego debe cargar sin errores en consola.

2. **Implementar comportamiento emboscador en game.js.** Modificar `decideGhost` para calcular objetivo 4 celdas adelante de Pac-Man según su dirección actual. Usar distancia Manhattan para elegir la dirección óptima. Verificación manual: el fantasma rosa debe intentar posicionarse delante de Pac-Man.

3. **Implementar comportamiento flanqueador en game.js.** Calcular posición objetivo usando la posición del fantasma hunter y reflejándola respecto a Pac-Man (vector: pacman + (pacman - hunter)). Verificación manual: el fantasma cyan debe aparecer en el lado opuesto al hunter respecto a Pac-Man.

4. **Implementar comportamiento aleatorio inteligente en game.js.** Si distancia Manhattan > 8 celdas de Pac-Man, perseguir; si < 8 celdas, huir; si está en medio, movimiento aleatorio. Verificación manual: el fantasma naranja debe alternar entre perseguir y huir.

5. **Agregar renderizado de colores en render.js.** Modificar la función que dibuja fantasmas para usar el color del ghost object en lugar de un color fijo. Verificación manual: cada fantasma debe tener su color distintivo en el canvas.

6. **Prueba de integración.** Jugar varias partidas para verificar que los 4 comportamientos funcionan correctamente y son distinguibles. Verificación: los 4 fantasmas tienen comportamientos únicos y colores correctos.

## Acceptance criteria

- [ ] Hay exactamente 4 fantasmas en el juego al iniciar
- [ ] Cada fantasma tiene un comportamiento único (hunter, ambusher, flanker, random)
- [ ] El fantasma rojo (hunter) persigue directamente a Pac-Man usando distancia Manhattan
- [ ] El fantasma rosa (ambusher) apunta a 4 celdas delante de la dirección actual de Pac-Man
- [ ] El fantasma cyan (flanker) calcula posición simétrica respecto a Pac-Man usando la posición del hunter
- [ ] El fantasma naranja (random) persigue cuando está lejos (>8 celdas), huye cuando está cerca (<8 celdas), y se mueve aleatoriamente en medio
- [ ] Cada fantasma se renderiza con su color distintivo (rojo, rosa, cyan, naranja)
- [ ] Todos los fantasmas inician en la pen al comenzar el juego
- [ ] El juego carga sin errores en la consola del navegador
- [ ] Los fantasmas son jugables y funcionalmente diferentes durante el gameplay

## Decisions

- **Sí:** Mantener el hunter actual y agregar 3 nuevos comportamientos. El hunter ya funciona correctamente y no necesita reescritura.
- **No:** Reimplementar los 4 fantasmas desde cero. Desperdiciaría código funcional.
- **Sí:** Usar colores clásicos de Pac-Man (rojo, rosa, cyan, naranja). Son icónicos y reconocibles.
- **No:** Usar colores personalizados. Los clásicos son la opción estándar y esperada.
- **Sí:** Identificar fantasmas por comportamiento y color, sin nombres. Simplifica la implementación y mantiene el foco en el comportamiento.
- **No:** Asignar nombres como Blinky, Pinky, Inky, Clyde. Añade complejidad innecesaria para esta versión.
- **Sí:** Todos los fantasmas activos desde el inicio. Simplifica la lógica del juego.
- **No:** Aparición gradual basada en puntos o tiempo. Añade complejidad que puede ir en un spec futuro.
- **Sí:** Usar distancia Manhattan de 8 celdas como umbral para el comportamiento aleatorio. Balance razonable entre persecución y huida.
- **No:** Usar distancia euclidiana. Manhattan es más consistente con el movimiento en grid del juego.

## What is **not** in this spec

- Modos de poder (power pellets, fantasmas asustadizos, puntos extra por comer fantasmas). Cada uno de esos, si llega, va en su propio spec.
- Nombres individuales para los fantasmas.
- Aparición gradual de fantasmas.
- Inteligencia artificial avanzada o patrones de comportamiento dinámicos.

Cada uno de esos, si se implementa, va en su propio spec.
