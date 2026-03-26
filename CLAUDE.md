# CLAUDE.md — Roulette

This file provides context for AI assistants working in this repository.

## Project Overview

A French-language interactive roulette wheel game. Single self-contained static HTML file with no build system or dependencies.

**Language**: French (UI labels, `lang="fr"`)
**Stack**: Vanilla HTML + CSS + JavaScript — no frameworks, no package manager, no build step

## Repository Structure

```
Roulette/
├── index.html   # Entire application (HTML + embedded CSS + embedded JS)
└── README.md    # Minimal project description
```

## Architecture

Everything lives in `index.html`:

| Section | Lines | Description |
|---------|-------|-------------|
| HTML structure | 101–113 | Container, wheel div, pointer triangle, audio elements |
| CSS styles | 8–99 | Dark theme, 3D perspective, slice colors, spin animation |
| JavaScript | 114–184 | Wheel data, build logic, weighted pick, click handler |

### Wheel Slices (`index.html:115–123`)

Slices are defined as an array of objects with `label`, `chance` (weight), and `type`:

```js
const slices = [
  { label: "-20 %",      chance: 3,  type: "win"     },
  { label: "Boisson",    chance: 3,  type: "win"     },
  { label: "Coke Cup",   chance: 5,  type: "win"     },
  { label: "Retente",    chance: 20, type: "neutral"  },
  { label: "Pas de chance", chance: 23, type: "lose" },
  { label: "Raté",       chance: 23, type: "lose"    },
  { label: "Perdu",      chance: 23, type: "lose"    }
];
```

Total weight = 100. Effective probabilities: win ~11%, neutral ~20%, lose ~69%.

### Key Functions

- **`buildWheel()`** (`index.html:132`) — Creates slice `<div>` elements, positions them by equal angle (360° / slice count), appends to `#wheel`.
- **`weightedPick()`** (`index.html:143`) — Weighted random index selection based on `chance` values.
- **Click handler** (`index.html:152`) — Guards against double-spin, plays click sound, computes rotation to land on the picked slice (5 full rotations + target offset), starts CSS transition, then at 5.2 s adds a zoom animation to the winning slice and plays win/lose sound. Reloads page after 5 s.

### CSS Conventions

- Slice types map to CSS classes: `.win` → `#e63946` (red), `.neutral` → `#457b9d` (blue), `.lose` → `#6c757d` (gray)
- Spin animation: CSS `transition: transform 5s cubic-bezier(0.1, 0.8, 0.2, 1)` on `.wheel`
- Win zoom: `@keyframes zoomWin` applied via `.zoom` class, 3D scale + Z-axis push

### Audio (CDN)

All audio is loaded from Mixkit CDN — requires internet access:
- Click: `mixkit-arcade-button-285.mp3`
- Win: `mixkit-winning-chimes-2015.mp3`
- Lose: `mixkit-losing-bleeps-2026.mp3`

## Development Workflow

No build step needed. Edit `index.html` directly and open it in a browser.

```bash
# Open locally
open index.html          # macOS
xdg-open index.html      # Linux
```

For live reload during development, any static file server works:

```bash
python3 -m http.server 8080
# or
npx serve .
```

## Conventions to Follow

- **No dependencies**: Keep the project dependency-free. Do not introduce npm, bundlers, or frameworks unless explicitly requested.
- **Single file**: All code stays in `index.html` unless refactoring is explicitly requested.
- **French labels**: UI-facing text should remain in French to match existing conventions.
- **Weighted chance system**: When adding or modifying slices, update the `chance` values so they reflect the intended probability. The total does not need to equal 100 — `weightedPick()` normalizes automatically.
- **Slice types**: Only three valid types — `win`, `neutral`, `lose`. These drive both CSS class names and sound playback logic.
- **No persistent state**: The app reloads after each spin (`location.reload()`). There is intentionally no session, score, or local storage.

## Deployment

Drop `index.html` on any static file host (GitHub Pages, Netlify, S3, etc.). No server-side processing required.

## Git Branches

- `master` / `main` — stable
- `claude/add-claude-documentation-DJyBo` — active development branch for AI-assisted changes
