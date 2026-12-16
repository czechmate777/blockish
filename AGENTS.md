# Agent Instructions

## Setup & Development
- **Installation**: 
  `npm install && npx playwright install chromium`
- **Local Development**:
  Serve the project using any static server (e.g., `python3 -m http.server 8080`) and open `index.html`.
- **Testing**:
  - **Headless**: Run `npm test`. This executes `run-tests.js`, which spins up a server on port `8765` and uses Playwright to verify `test.html`.
  - **Manual**: Open `test.html` in a browser directly on the static server.

## Architecture
The project is a vanilla JavaScript web application with a flat file structure:
- **Entry Point**: `index.html` -> `main.js`
- **State Management**: `state.js` (core data structures), `game.js` (primary game loop/logic), `config.js` (constants/config).
- **Rendering**: `render.js` handles UI updates.
- **Data & Interaction**: `shapes.js` (shape definitions), `input.js` (keyboard/touch handling), `storage.js` (persistence).
- **PWA**: `sw.js` handles service worker logic.

## Testing Context
During tests (in-browser or Playwright), the game logic is exposed via a global `window.blockish` object.
- **Key Test Helpers**:
  - `B.clearGridForTest()`: Resets the grid state.
  - `B.saveProgress()` / `B.loadProgress()`: Manages persistent state.
  - `B.setShapeSlotsForTest([indices])`: Sets the available shapes for testing.
  - `B.reset()`: Resets the current game state.
- **Public State**: `B.currentScore`, `B.highScore`, `B.grid`, `B.gridCount` are accessible for assertions.
