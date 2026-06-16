# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the app

No build step. Open `habit-tracker.html` directly in any browser. There are no dependencies, no package manager, and no server required.

## Architecture

The entire app is a single file (`habit-tracker.html`) with inline CSS, HTML, and vanilla JS. There is no framework, no bundler, and no external dependencies.

**State management** — all persistence goes through two `localStorage` keys:
- `hb2` — JSON object containing `{ habits: Habit[] }`
- `hb2_theme` — `"dark"` or `"light"`

Every state change calls `save(data)`, then `render()` (or `setTimeout(render, 20)` for animated transitions).

**Habit data model:**
```js
{
  id: string,          // Date.now().toString(36) + random
  name: string,
  cat: 'health' | 'fitness' | 'learning' | 'work',
  createdAt: string,   // YYYY-MM-DD
  checked: { [dateStr: string]: true },
  bestStreak: number
}
```

**Render pattern** — `render()` calls four sub-renderers independently: `renderStats()`, `renderWeek()`, `renderCats()`, `renderHabits()`. Each reads fresh from `getData()` every time; there is no in-memory state besides `activeFilter` (the current category filter pill).

**Date handling** — `TODAY` is set once at load as `new Date().toISOString().slice(0,10)` (YYYY-MM-DD UTC). Streak calculation in `getStreak()` walks backwards from today through `habit.checked`. The weekly calendar in `renderWeek()` anchors to Sunday of the current week using `now.getDay()`.

**CSS theming** — all colors are CSS custom properties on `:root` (dark) and `[data-theme="light"]`. Category colors (`--health`, `--fitness`, `--learning`, `--work`) and their background variants are also custom properties, making it straightforward to add new categories.
