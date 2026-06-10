# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository contains a single self-contained browser game: **Snakes & Ladders** for two
players, with a twist — after rolling, a player must correctly answer a randomly generated
arithmetic question (a "maths gate") before their token is allowed to move.

Everything lives in `snakes-and-ladders.html`: HTML markup, CSS (in a `<style>` block), and the
game logic (a single IIFE in a `<script>` block). There is no build system, no package manager,
no dependencies, and no test suite.

## Running

Open `snakes-and-ladders.html` directly in any modern browser — e.g. double-click it, or
`open snakes-and-ladders.html` (macOS) / `xdg-open snakes-and-ladders.html` (Linux). No server,
install, or build step is required. There are no lint or test commands; verify changes by
reloading the file in the browser and playing through a turn.

## Architecture

The whole game is one IIFE in the `<script>` tag of `snakes-and-ladders.html`. Key concepts:

- **Board model**: A 10×10 grid of 100 squares. `SNAKES` and `LADDERS` are plain objects mapping
  source square → destination square (snake head→tail, ladder bottom→top). Change these objects to
  reconfigure the board; everything else (cell highlighting, connector lines, movement) is derived
  from them.

- **Coordinate system** (`squareToRowCol` / `squareCenterPct`): Squares are numbered 1–100 in a
  boustrophedon ("snaking") pattern from the bottom-left, with odd rows-from-bottom running
  right-to-left. Display row 0 is the TOP row, so there is a vertical flip. Any code touching board
  geometry, token placement, or the SVG overlay must go through these two functions — do not
  reimplement the indexing inline.

- **Rendering**: `buildBoard()` creates the cell `<div>`s and marks snake/ladder cells;
  `drawConnectors()` draws the SVG `<line>`s in `#overlay` (a `viewBox="0 0 100 100"` overlay so all
  positions are percentages). Player tokens are absolutely-positioned `<div>`s moved by setting
  `left`/`top` as percentages, animated via CSS transitions.

- **State**: Four module-level variables — `positions` (each player's square, `0` = off-board start),
  `current` (whose turn), `busy` (input lock during animation), and `gameOver`. `reset()` restores
  all of them and is the single source of truth for a fresh game.

- **Turn flow** (`roll`, async): animate die → log roll → `askMathQuestion()` → if wrong, forfeit
  move and `endTurn()`; if right, step the token square-by-square (`await sleep` between steps for
  the walking effect), then apply any ladder/snake at the landing square. A player must land
  **exactly** on 100 to win; overshooting forfeits the move.

- **Maths gate** (`generateQuestion` / `askMathQuestion`): `generateQuestion()` builds a `+`/`-`/`×`
  problem with a whole-number, non-negative answer. `askMathQuestion()` returns a Promise that
  resolves `true`/`false`; `roll()` awaits it before moving. Listeners are attached per-prompt and
  removed in `cleanup()` to avoid duplicate handlers across turns.

## Conventions

- Keep the game a single self-contained HTML file — no external scripts, stylesheets, or assets.
  Colors are CSS custom properties (`--p1`, `--p2`) in `:root` and are read back into JS for token
  and swatch styling.
- The `busy` flag and `rollBtn.disabled` together gate input during animations; preserve this
  locking when adding any new asynchronous interaction so turns can't overlap.
