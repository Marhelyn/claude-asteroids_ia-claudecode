# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

An Asteroids clone in plain HTML5 Canvas and JavaScript: no dependencies, bundler or `package.json`. All game logic lives in `game.js`, loaded by `index.html`.

## Commands

```bash
npx serve .            # serve at http://localhost:3000 (opening index.html directly also works)
node --check game.js   # syntax check
```

There is no build step, linter or test suite. Verify changes by playing in the browser.

## Architecture

`game.js` is a classic script (not an ES module, so that `index.html` works from `file://`), organized in sections: input, utils, entity classes (`Bullet`, `Asteroid`, `Ship`, `Particle`, `PowerUp`), game state, update, draw, loop.

- **Loop:** `requestAnimationFrame` → `update(dt)` → `draw()`. `dt` is in seconds, capped at 0.05. Speeds and timers are per second, except the ship's `DRAG`, which is applied once per frame and so depends on frame rate.
- **State:** module-level globals (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`), reset by `initGame()`. `state` is `'playing' | 'dead' | 'gameover'`, and `update()` returns early for the last two, so each branch must update whatever should keep moving in that state.
- **Entities:** each has `update(dt)` and `draw()`. Removal is by setting `dead = true` and filtering the array afterwards. Asteroid fragments are collected in `newAsteroids` and appended after the collision loop.
- **Asteroid sizes:** `size` 1–3 (small to large) indexes the `RADII`, `SPEEDS` and `POINTS` tables; index 0 is unused.
- **Space:** positions use `wrap()` against the fixed 800×600 `W`/`H` (also set on the `<canvas>` in `index.html`). `Particle` does not wrap, and collision distance ignores wrapping.
- **Input:** `keys[code]` is for held keys; `pressed(code)` is edge-triggered and consumes the press.

## Conventions

- Code comments and in-game text are in Spanish.
- `README.md` mentions special asteroid types (shooting star) that are not implemented in the code. The only power-up is the triple shot (`PowerUp` class, `ship.tripleShot`).
