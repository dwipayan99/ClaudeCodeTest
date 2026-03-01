# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Games

Open any game directly in the browser — no build step, no server required:

```
start shooter.html
start tictactoe.html
```

After making changes, just refresh the browser tab (F5). There is no compilation, bundling, or hot-reload.

## Git Workflow (required)

Commit and push to GitHub after every meaningful unit of work — a feature added, a bug fixed, a system changed. Never leave work uncommitted at the end of a session. The goal is that the remote always reflects a working, recoverable state.

**Commit message format:**

```
Short imperative subject (under 72 chars)

- Bullet describing what changed and why
- Additional bullet if needed

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
```

**After every commit, push immediately:**

```
git add <specific files>
git commit -m "..."
git push origin master
```

Never use `git add -A` or `git add .` — stage only the files that belong to the change. Do not batch unrelated changes into one commit.

## Repository Conventions

- **One file per game.** All HTML, CSS, and JavaScript live in a single `.html` file. No external JS or CSS files.
- **No dependencies.** The only allowed external resource is Google Fonts via CDN link in `<head>`. Everything else is self-contained.
- **localStorage key:** `tds_hs` stores the shooter high score. Clear it in DevTools → Application → Local Storage to reset.

## shooter.html Architecture

The entire game runs inside an IIFE (`(function(){ ... })()`). All state is module-level — there are no classes. The execution order matters: functions and objects are defined top-to-bottom and referenced later.

**Game loop:** `requestAnimationFrame` → `input.flush()` → `game.update(dt)` → `game.render(ctx)`. Delta time is capped at 50 ms to prevent spiral-of-death on tab resume. The loop only starts after `document.fonts.ready` resolves so `Press Start 2P` is available on first frame.

**State machine** (`game.state`): `'MENU'` → `'PLAYING'` → `'LEVEL_COMPLETE'` → `'PLAYING'` → ... → `'GAME_OVER'` → `'MENU'`. Transitions are driven by `input.clicked` (Enter key or mouse release) and timers.

**Input system** (`input` object): Tracks keyboard via a `Set` — `justPressed(code)` diffs against `_prevKeys` snapshot taken in `flush()`. Mouse coordinates are scaled from CSS pixels to canvas pixels using `getBoundingClientRect`. `input.clicked` is a one-frame pulse (true for exactly one tick per click/Enter).

**Shared mutable arrays:** `bullets[]`, `enemies[]`, `particles[]` are module-level. All systems mutate them directly. When iterating and splicing, loops always run backwards (`for (let i = arr.length - 1; i >= 0; i--)`) to avoid index shifting.

**Enemy types** are defined in `ENEMY_DEFS` (`grunt`, `fast`, `tank`). Each spawned enemy object copies its `def` reference and computes `speed = def.baseSpeed * speedMult` at spawn time. Drift uses a per-enemy `driftPhase` offset into `Math.sin(phase + game.time * 1.5)` so enemies don't all oscillate in sync.

**Collision** uses squared distance (`dist2`) for all checks — no `Math.sqrt` until needed. Bullets are removed by setting `active = false`; the `updateBullets` loop then splices them on the next tick.

**Drawing:** All draw functions receive `ctx` as a parameter. The render order is: grid → bullets → enemies → player → particles → HUD → overlay (pause/level-complete/game-over). Screen shake is applied as a `ctx.translate` inside a `ctx.save/restore` wrapping the entire render.

**Level scaling** (`getLevelConfig`): Levels 1–5 use a hardcoded table; level 6+ extrapolates (+5 enemies, +0.05× speed per level beyond 5).
