# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A clone of the classic arcade game Asteroids, built with plain HTML5 Canvas and vanilla JavaScript (ES6+). No frameworks, no bundler, no dependencies, no package.json. The entire game logic lives in a single file: `game.js`.

## Running the game

Open `index.html` directly in a browser, or serve it locally:

```bash
npx serve .
```

There is no build step, no test suite, and no linter script — `.hintrc` configures webhint (`extends: development`) for editor/IDE diagnostics only, it is not run via a CLI command in this repo.

## Architecture

Everything is in `game.js`, organized top-to-bottom into clear sections (marked with `── Section ──` comments):

- **Input** — `keys` tracks currently-held keys; `justPressed`/`pressed()` implements single-frame "just pressed" detection (used for shooting and restart) separate from held-key state (used for rotation/thrust).
- **Utils** — `wrap(v, max)` implements toroidal wrap-around (space wraps at canvas edges), used by every moving entity's position update.
- **Entity classes** — `Bullet`, `Asteroid`, `Ship`, `Particle`. Each has its own `update(dt)` and `draw()` method; there is no shared base class or entity-component system. All are plain classes constructed directly and stored in arrays.
- **Game state** — module-level `let` variables (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state`, `deadTimer`) hold all mutable game state. `state` is a simple string machine: `'playing' | 'dead' | 'gameover'`.
- **Update loop** (`update(dt)`) — branches on `state` first, then: processes shooting input, updates all entities, does bullet-vs-asteroid collision (splits asteroids via `Asteroid.split()`, awards points from `POINTS[size]`, spawns explosion particles), does ship-vs-asteroid collision (triggers `killShip()`), and advances to `nextLevel()` when `asteroids` is empty.
- **Draw loop** (`draw()`) — clears canvas, draws particles → asteroids → bullets → ship → HUD, then an overlay for game-over state.
- **Main loop** (`loop(ts)`) — a single `requestAnimationFrame` loop computing delta time (`dt`, clamped to 50ms max to avoid spiral-of-death on tab-switch), calling `update(dt)` then `draw()`.

Asteroids come in 3 sizes (indexed 1–3, small to large) with per-size tables for radius (`RADII`), speed (`SPEEDS`), and score value (`POINTS`); splitting an asteroid produces two of the next size down until size 1, which yields nothing.

Canvas dimensions are fixed constants `W = 800`, `H = 600` (also set as the `<canvas>` width/height attributes in `index.html`) — there is no responsive resizing.

## Language note

UI text, comments, and README are in Spanish (e.g. `NIVEL`, `PUNTAJE`, `ESPACIO PARA REINICIAR`). Keep new in-game text and code comments consistent with this when extending player-facing strings or existing comment blocks.
