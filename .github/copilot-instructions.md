# Copilot Instructions for Soc Ops

## Before Committing

- [ ] `npm run lint` — ESLint passes on all .ts/.tsx files
- [ ] `npm run build` — TypeScript compilation and Vite build succeed
- [ ] `npm test` — All Vitest tests pass in jsdom environment

## Project Overview

**Soc Ops** is a React-based social bingo game using React 19, Tailwind CSS 4, TypeScript, and Vite. Users tap squares to find people matching prompts, achieving 5-in-a-row for "BINGO".

## Architecture

**Components**: App.tsx (state flow) → StartScreen/GameScreen → BingoBoard (5×5 grid) → BingoSquare

**State**: Centralized in `useBingoGame` hook (`src/hooks/useBingoGame.ts`). States: `'start'` | `'playing'` | `'bingo'`. Persists to localStorage with version validation.

**Logic**: All game logic in `src/utils/bingoLogic.ts`: `generateBoard()`, `toggleSquare()`, `checkBingo()` (12 winning lines), `getWinningSquareIds()`. Uses Fisher-Yates shuffle.

**Data**: `src/data/questions.ts` (24 prompts + FREE_SPACE), `src/types/index.ts` (BingoSquareData, BingoLine, GameState)

## Development & Styling

**Start dev**: `npm run dev` (Vite with HMR on port 5173). **Build**: `npm run build` (tsc + vite build, auto-deploys to GitHub Pages on main).

**Styling**: Tailwind CSS 4.1 only. Color palette: grays (50-900), amber (100, 800 for alerts). No custom CSS in `src/index.css`.

## Patterns

- **TypeScript**: Domain types in `src/types/index.ts`. Pure utilities in `bingoLogic.ts` (testable, no React).
- **Components**: Props interfaces at top. Functional with hooks. One-way data flow (parent → child).
- **React**: `useBingoGame` hook encapsulates all state/actions. Immutable updates (`board.map()`). localStorage validation.
- **Testing**: Unit tests in `bingoLogic.test.ts`. Component tests with React Testing Library. Mock `useBingoGame` for component isolation.
