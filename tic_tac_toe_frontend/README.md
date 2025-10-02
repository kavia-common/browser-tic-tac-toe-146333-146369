# Ocean Tic Tac Toe (Astro)

A minimalist, modern Tic Tac Toe game built with Astro. It follows the "Ocean Professional" theme: blue primary accents, amber highlights, subtle shadows, rounded corners, smooth transitions, and gentle gradients.

## Features
- Local, two-player turn-based Tic Tac Toe
- Clean, responsive layout with centered board and control panel
- Turn indicator, scoreboard (wins for X/O and draws), and win highlighting
- New Game, Reset Board, and Clear Scores controls
- Persistent scoreboard via localStorage
- Light/Dark theme toggle with Ocean palette

## Getting Started

Install dependencies:
```bash
npm install
```

Start the dev server:
```bash
npm run dev
```

Build for production:
```bash
npm run build
```

Preview the production build:
```bash
npm run preview
```

## Project Structure

```
src/
  components/
    ThemeToggle.astro
    TicTacToe.astro
  layouts/
    Layout.astro
  pages/
    index.astro
  styles/
    global.css
```

- Layout.astro wires global theme and base styles.
- TicTacToe.astro contains all game logic (no backend required).
- ThemeToggle.astro toggles light/dark modes.

## Design Tokens (Ocean Professional)
- Primary: #2563EB (Blue)
- Secondary/Success: #F59E0B (Amber)
- Error: #EF4444
- Background: #f9fafb (light) / #0f172a (dark)
- Surface: #ffffff (light) / #0b1220 (dark)

These are applied through CSS variables in `src/styles/global.css`.

## Accessibility
- Keyboard and pointer accessible cells
- aria-live regions for status updates
- Visible focus states with focus ring

Enjoy the game!
