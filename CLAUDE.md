# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Tonk ships two clients: the web game (vanilla JS + Vite, repo root) and a Flutter mobile app in `app/`. Mobile-specific guidance lives in `app/CLAUDE.md` (loads when working under `app/`). The Dart engine in `app/lib/engine/` is a port of `src/game/`: keep rules in sync between them; event names, phase strings, and win-condition strings match.

CI (GitHub Actions) runs two jobs on every push and PR to main: web (lint, test, build) and flutter (analyze, test).

## Web Patterns

**Event-Driven Architecture**: Game.js is a custom event emitter. GameUI subscribes via `game.on(event, callback)` and updates the DOM reactively.

**Game Phases** (defined in `rules.js`): `PRE_GAME` → `INITIAL_TONK_CHECK` → `START_OF_TURN` → `DRAW` → `ACTION` → `GAME_OVER`. Actions must check `game.phase` before executing.

**Turn Flow**: At `START_OF_TURN`, player can knock or lay spreads. Call `game.proceedToDraw()` to enter `DRAW` phase. After drawing, phase becomes `ACTION` where player can lay spreads, hit spreads, then must discard.

**Debugging**: In dev mode (`npm run dev`), `window.game` and `window.ui` are available for console inspection. `tonk_game_state` is reserved in storage.js but not currently used.

## Game Rules Quick Reference

- **Spreads**: Books (3-4 same rank) or Runs (3+ sequential same suit)
- **Card Points**: A=1, 2-10=face value, J/Q/K=10
- **Initial Tonk**: 49-50 points at deal = automatic win (if multiple players have it, redeal)
- **Knock/Drop**: At start of turn, claim lowest points. If wrong, opponent with lowest wins ("caught")
- **Win Conditions**: TONK (empty hand), INITIAL_TONK, KNOCK, CAUGHT, STOCK_EMPTY
- **Match**: First to 100 points loses
- **Fold (mobile app)**: Passing on a raise means folding: out for the round, can't win the pot, hand points still count. If everyone else folds, the last player in wins (ALL_FOLDED)
