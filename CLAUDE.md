# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the app

Open `tictactoe.html` directly in a browser — no build step or server needed:

```
start tictactoe.html
```

## Architecture

The entire project is a single self-contained file (`tictactoe.html`) with no dependencies, bundler, or framework.

- **State**: `board` (9-element array), `current` (active player `'X'`/`'O'`), `over` (boolean), `scores` object — all module-level variables.
- **Win detection**: `checkWin()` iterates the `WINS` constant (8 winning index combos) against `board`.
- **Rendering**: Direct DOM manipulation — `cell.textContent`, `classList` additions (`x`, `o`, `taken`, `win`). No virtual DOM or reactivity layer.
- **Styling**: Inline `<style>` block; dark theme using CSS variables-free palette (`#1a1a2e`, `#e94560`, `#a8dadc`).

## Git & GitHub

- Remote: `https://github.com/Josepa15-pixel/tictactoe`
- After every change, commit and push so GitHub stays in sync.
