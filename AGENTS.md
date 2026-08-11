# AGENTS.md

## Project

Vanilla JS Pac-Man game. No build tools, no package manager, no tests.

## Serve locally

No build step. Open `src/index.html` directly, or serve with any static server:

```
npx serve src
```

## Architecture

- `src/index.html` — loads scripts in strict order via `<script>` tags (no modules)
- `src/js/maze.js` — maze data & constants (MAZE, PACMAN_START, GHOST_STARTS)
- `src/js/game.js` — game state & rules; depends on globals from maze.js
- `src/js/render.js` — canvas drawing
- `src/js/main.js` — game loop, keyboard input, overlay UI
- `src/css/style.css` — styles

## Conventions

- All JS communicates via globals (no modules/bundler). Script load order in index.html matters.
- UI text is in Spanish.
- Game uses HTML5 Canvas (`<canvas id="game" width="560" height="620">`).

## Workflow

This repo uses **spec-driven development** via `.agents/skills/spec` and `.agents/skills/spec-impl`.
