# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A single-file browser Pong/tennis game. The entire application — markup, styles, and
game logic — lives in `index.html`. There is no build system, package manager,
bundler, framework, or test suite; it's plain HTML5 Canvas + vanilla JavaScript.

## Running the game

There is nothing to build or install. Open `index.html` directly in a browser,
or serve it locally, e.g.:

```
python3 -m http.server 8000
```

then visit `http://localhost:8000`. There are no lint or test commands configured
in this repo.

## Code structure (all in `index.html`)

- **`<style>`**: layout/theming for the page chrome (title, canvas border, overlay).
- **Game state**: a single `state` object drives a phase machine —
  `idle -> playing -> paused -> playing` / `-> win -> idle`. `player`, `cpu`, and
  `ball` are plain mutable objects holding position/velocity/score.
- **Input**: raw keydown/keyup listeners fill a `keys` map; `Space` toggles phases
  via `onSpace()` (start / pause / resume / restart on win).
- **Update functions**: `updatePlayer()`, `updateCPU()`, `updateBall()` mutate
  state each frame. `collidePaddle()` reflects the ball off a paddle, adding spin
  based on where it hit (`hit` ratio -> angle) and increasing speed slightly per
  bounce (capped). Scoring and win detection (`checkWin`, first to `WIN_SCORE`)
  happen inside `updateBall()`.
- **CPU AI**: `updateCPU()` chases the ball's y-position with a random offset
  (imperfect tracking) and a speed that scales up slightly with rally length.
- **Rendering**: `draw()` clears and redraws the court, score, paddles (with
  gradient glow), and ball (with a fading trail) every frame.
- **Game loop**: `loop()` is a single `requestAnimationFrame` loop that updates
  state only when `phase === 'playing'`, then always redraws.

## Conventions

- Keep everything in `index.html` unless the project's scope changes — this is
  intentionally a single-file, dependency-free game.
- Tunable gameplay constants (`PADDLE_W`, `PADDLE_H`, `BALL_SIZE`, `WIN_SCORE`,
  paddle/ball speeds) are declared as named constants near the top of the script;
  adjust those rather than hardcoding new magic numbers inline.
- UI text is in Japanese (`テニスゲーム`, overlay messages); match that language
  when adding user-facing strings.
