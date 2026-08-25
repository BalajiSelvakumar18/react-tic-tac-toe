# React Tic-Tac-Toe

**▶ Play it live: [react-tic-tac-toe-two-steel.vercel.app](https://react-tic-tac-toe-two-steel.vercel.app/)**

A two-player tic-tac-toe game built with React 19 and Vite.

The interesting part isn't the game — it's the state design. Rather than tracking
the board, the active player, and the winner as separate pieces of state (which
drift out of sync), the app holds exactly **one** source of truth: an array of
turns, newest first.

Everything else is *derived* from it on each render:

- `deriveActivePlayer(gameTurns)` — whose move it is
- `deriveGameBoard(gameTurns)` — replays turns onto a fresh 3×3 grid
- `deriveWinner(gameBoard, playerName)` — checks the 8 winning combinations
- a draw is simply `gameTurns.length === 9 && !winner`

Because the board is rebuilt from the turn log every time, "restart" is a
one-liner (`setGameTurns([])`) and the move history renders for free.

## Features

- **Editable player names** — click *Edit* to rename, *Save* to commit; the name
  lifts up to `App` and the win message uses it
- **Active-player highlighting** — driven by derived state, not a manual toggle
- **Live move log** — every turn, newest first
- **Win/draw detection** with a game-over overlay and *Rematch*
- **Squares lock once played** — `disabled` when already filled

## React concepts practised

Lifting state up · derived vs. redundant state · immutable state updates (deep-copying
nested arrays before mutating) · updater functions for dependent updates · controlled
inputs and two-way binding · conditional rendering · rendering lists with stable keys ·
component composition with props

## Getting started

```bash
npm install
npm run dev
```

## Build

```bash
npm run build     # outputs to dist/
npm run preview   # preview the production build locally
```

## Project structure

```
src/
  App.jsx                          # state owner: turn history + player names
  components/
    GameBoard.jsx                  # renders the derived 3×3 board
    Player.jsx                     # editable name, controlled input
    Log.jsx                        # move history
    GameOver.jsx                   # winner/draw overlay + rematch
    winning-combinations.js        # the 8 winning lines
```

## Tech stack

React 19 · Vite 4 · plain CSS

## Deployment

Deployed on [Vercel](https://vercel.com), auto-deploying from `main`.
