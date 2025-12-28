# Memory Card Game - Component Documentation

This document provides detailed documentation for all major components in the Memory Card AI Demo codebase.

---

## Table of Contents

1. [Application Entry Point](#application-entry-point)
2. [MemoryGame Component](#memorygame-component)
3. [Configuration Files](#configuration-files)
4. [Styling](#styling)

---

## Application Entry Point

### `src/main.jsx`

The application entry point that bootstraps the React application.

**Purpose:** Initializes the React application and mounts it to the DOM.

**Key Features:**
- Uses React 19's `createRoot` API for concurrent rendering
- Wraps the app in `StrictMode` for development warnings
- Imports global styles from `index.css`

**Code Flow:**
```
index.html → main.jsx → App.jsx (MemoryGame)
```

---

## MemoryGame Component

### `src/App.jsx`

The main game component that contains all game logic and UI.

**Purpose:** Implements the complete memory card matching game with difficulty levels.

### State Variables

| State | Type | Description |
|-------|------|-------------|
| `cards` | `Array` | Array of card objects with id, symbol, isFlipped, isMatched |
| `flippedIndices` | `Array` | Currently flipped card indices (max 2) |
| `matchedPairs` | `Array` | Symbols of successfully matched pairs |
| `moves` | `Number` | Count of player moves |
| `gameStarted` | `Boolean` | Whether a game is in progress |
| `gameWon` | `Boolean` | Whether the player has won |
| `difficulty` | `String\|null` | Current difficulty: 'easy', 'medium', 'hard', or null |

### Difficulty Configuration

```javascript
const difficulties = {
  easy: {
    name: 'Easy',
    cols: 3,
    rows: 2,
    pairs: 3,
    symbols: ['🚀', '🛸', '⭐']
  },
  medium: {
    name: 'Medium',
    cols: 4,
    rows: 4,
    pairs: 8,
    symbols: ['🚀', '🛸', '⭐', '🌙', '🪐', '☄️', '🌟', '🌌']
  },
  hard: {
    name: 'Hard',
    cols: 6,
    rows: 4,
    pairs: 12,
    symbols: ['🚀', '🛸', '⭐', '🌙', '🪐', '☄️', '🌟', '🌌', '🔭', '👽', '🛰️', '🌍']
  }
};
```

### Key Functions

#### `initializeGame(selectedDifficulty)`
Initializes or resets the game with the specified difficulty.

**Parameters:**
- `selectedDifficulty` (string): 'easy', 'medium', or 'hard'

**Behavior:**
1. Gets configuration for selected difficulty
2. Creates pairs of cards from symbols
3. Shuffles cards randomly
4. Resets all game state

#### `handleCardClick(index)`
Handles player clicking on a card.

**Parameters:**
- `index` (number): Index of clicked card in the cards array

**Behavior:**
1. Guards against invalid clicks (game not started, already flipped, already matched)
2. Flips the card
3. If two cards are flipped, checks for a match
4. If match found, adds to matchedPairs and checks for win
5. If no match, flips cards back after 1 second delay

#### `isCardVisible(index, symbol)`
Determines if a card's symbol should be shown.

**Parameters:**
- `index` (number): Card index
- `symbol` (string): Card symbol

**Returns:** `boolean` - true if card is currently flipped or matched

#### `goToMenu()`
Returns to the difficulty selection screen.

**Behavior:**
- Sets `gameStarted` to false
- Clears difficulty selection
- Clears win state

### UI Sections

1. **Header** - Game title and instructions
2. **Stats Bar** - Shows difficulty, moves, and matches (during gameplay)
3. **Difficulty Selection** - Three buttons for Easy/Medium/Hard (before game)
4. **Game Board** - Grid of cards (during gameplay)
5. **Game Controls** - Reset and Change Difficulty buttons (during gameplay)
6. **Win Modal** - Victory screen with stats and replay options

### Card Object Structure

```javascript
{
  id: number,      // Unique identifier
  symbol: string,  // Emoji symbol
  isFlipped: boolean,
  isMatched: boolean
}
```

---

## Configuration Files

### `vite.config.js`

Vite build tool configuration.

**Key Settings:**
- `plugins`: Uses `@vitejs/plugin-react` for React support
- `server.host`: Set to `true` to listen on all network interfaces
- `server.port`: Default port 5173
- `server.strictPort`: Set to `false` to allow fallback ports
- `server.allowedHosts`: Allows localhost and Coder.com subdomains

### `package.json`

Project dependencies and scripts.

**Scripts:**
| Script | Command | Description |
|--------|---------|-------------|
| `dev` | `vite` | Start development server |
| `build` | `vite build` | Build for production |
| `lint` | `eslint .` | Run ESLint |
| `preview` | `vite preview` | Preview production build |

**Dependencies:**
- `react` (^19.1.1) - React library
- `react-dom` (^19.1.1) - React DOM rendering

**Dev Dependencies:**
- `vite` - Build tool (using rolldown-vite)
- `eslint` - Code linting
- `@vitejs/plugin-react` - Vite React plugin

### `index.html`

HTML template for the application.

**Structure:**
- Sets UTF-8 charset and viewport meta tags
- Links favicon
- Contains root div for React mounting
- Loads main.jsx as ES module

---

## Styling

### `src/index.css`

Global base styles for the application.

**Features:**
- CSS custom properties in `:root`
- System font stack with fallbacks
- Light/dark color scheme support via `prefers-color-scheme`
- Base button styles with hover effects
- Link styling

**Color Scheme:**
- Dark mode (default): `#242424` background, light text
- Light mode: `#ffffff` background, `#213547` text

### `src/App.css`

Component-specific styles (currently contains Vite template defaults).

**Classes:**
- `.logo` - Logo image styling with hover effects
- `.card` - Card container padding
- `.read-the-docs` - Documentation link styling
- `@keyframes logo-spin` - Logo rotation animation

**Note:** Most styling in the MemoryGame component uses inline styles for component encapsulation.

---

## Game Flow Diagram

```
┌─────────────────┐
│  App Loads      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Difficulty      │
│ Selection       │
└────────┬────────┘
         │ User clicks difficulty
         ▼
┌─────────────────┐
│ initializeGame()│
│ - Shuffle cards │
│ - Reset state   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Game Board      │◄─────────────┐
│ Displayed       │              │
└────────┬────────┘              │
         │ User clicks card      │
         ▼                       │
┌─────────────────┐              │
│handleCardClick()│              │
└────────┬────────┘              │
         │                       │
    ┌────┴────┐                  │
    ▼         ▼                  │
┌───────┐ ┌───────┐              │
│Match  │ │No     │              │
│Found  │ │Match  │──────────────┘
└───┬───┘ └───────┘
    │
    ▼
┌─────────────────┐
│ All Matched?    │
└────────┬────────┘
    Yes  │  No
    ┌────┴────┐
    ▼         └──────────────────┘
┌─────────────────┐
│ Win Modal       │
│ - Play Again    │
│ - Change Diff   │
└─────────────────┘
```

---

## File Structure

```
memory-card-ai-demo/
├── docs/
│   └── COMPONENTS.md      # This documentation
├── public/
│   └── vite.svg          # Favicon
├── src/
│   ├── App.css           # Component styles (template)
│   ├── App.jsx           # Main MemoryGame component
│   ├── index.css         # Global styles
│   └── main.jsx          # Application entry point
├── index.html            # HTML template
├── package.json          # Dependencies & scripts
├── vite.config.js        # Vite configuration
├── eslint.config.js      # ESLint configuration
├── CLAUDE.md             # AI assistant guidelines
└── README.md             # Project readme
```
