# Productivity Cube

A browser-based companion dashboard for a 6-sided physical Productivity Cube. Turning the cube updates the active face in real time, switches the tracked task and timer, shifts the interface color theme, and records daily and weekly activity data locally in the browser.

---

## How It Works

### 1. Hardware Communication (Web Serial API)
The dashboard connects directly to the cube over USB/Serial at **`115200` baud** using `navigator.serial`, `TextDecoderStream`, and `TextEncoderStream`.

| Direction | Format | Behavior |
| :--- | :--- | :--- |
| Cube → Browser | `Side <1-6> \| Time: <seconds>s\n` | Updates the active face, syncs its accumulated time, applies the face theme, and starts the live timer. |
| Browser → Cube | `RESET\n` | Sends a command to wipe the cube's flash memory after user confirmation. |
| Cube → Browser | `SYSTEM RESET\n` | Confirms the flash reset and displays a status toast. |

Incoming serial chunks are buffered until a newline character (`\n`) is received, then parsed into face and time values.

### 2. Orientation, Themes & Dark Mode
- Each of the 6 cube faces maps to a customizable task and its own color palette updated via CSS custom properties (`--bg-color`, `--text-color`, `--border-color`, `--dot-color`, `--hover-color`, `--disabled-bg`).
- **Face Color Themes:** Face 1 (Green), Face 2 (Blue), Face 3 (Purple), Face 4 (Orange), Face 5 (Red), Face 6 (Teal).
- **Dark Mode:** Toggles a neon-accented dark theme (`body.dark`) that adapts all 6 face palettes and persists across reloads.
- **Manual Face Selector:** A `1–6` numeric input allows switching the displayed face and theme directly in the dashboard.

### 3. Live Activity Timer & Time Limits
- Tracks elapsed time per face in `MM:SS` (or `HH:MM:SS` for sessions over an hour) using a 1-second interval timer.
- Updates the total daily productive time and top task live on the main dashboard.
- Optional per-face time limits (in minutes, `0` = no limit) display a blinking warning banner inside the timer card when reached.

### 4. Settings Sidebar
- Slide-out panel to edit the task name and optional time limit for each of the 6 faces.
- Requires all 6 task inputs to be non-empty before saving.

### 5. Analytics & Insights Views
- **Daily Breakdown (Donut Chart):** Renders today's per-task time distribution using a CSS `conic-gradient` with a matching color legend and total duration.
- **Weekly Overview (7-Day Bar Chart):** Displays total productive time for each of the last 7 days, highlights the current day, and shows per-task hover tooltips.
- **Key Insights:** Rule-based analysis (`if`/`else`) over the last 7 days that summarizes active days, today's total vs. daily average, best day, most-worked task percentage, progress toward a 14-hour weekly target, and improvement suggestions.

### 6. Local Data Persistence (`localStorage`)
All data is stored in the browser under four keys (keeping browser history intact even if the cube's flash memory is reset):

| Key | Stored Data |
| :--- | :--- |
| `pc_weekly` | Map of `YYYY-MM-DD` to `{ face_seconds: number[6], tasks: string[6] }` |
| `pc_tasks` | Array of the 6 custom task names |
| `pc_limits` | Array of the 6 per-face time limits (in minutes) |
| `pc_dark` | Dark mode preference (`'1'` or `'0'`) |

### 7. Application Flow

```mermaid
flowchart LR
    Cube["Productivity Cube (6 Faces)"]
    Serial["Web Serial API (115200 baud)"]
    Parser["Line Buffer & Regex Parser"]
    State["Face State, Timer & Theme"]
    Storage["localStorage"]
    Views["Dashboard / Daily Donut / Weekly Bars / Insights"]

    Cube -- "Side N | Time: Xs" --> Serial
    Serial -- "RESET\\n" --> Cube
    Serial --> Parser --> State
    State <--> Storage
    State --> Views
```

---

## Languages & Technologies Used

- **HTML5** — Semantic page structure, dashboard views, settings sidebar, and form inputs.
- **CSS3** — CSS Custom Properties for dynamic per-face theming, neon dark mode, CSS Grid and Flexbox layouts, `conic-gradient` donut chart, `color-mix` glow effects, keyframe animations, and responsive media queries (`<= 800px`).
- **JavaScript (ES6+)** — Serial stream I/O, line buffering and regex parsing, live interval timer, dynamic chart rendering, rule-based insights engine, toast notifications, and UI state management.
- **Web Serial API** — Direct browser-to-hardware serial communication.
- **Web Storage API (`localStorage`)** — Client-side persistence for activity logs, task labels, limits, and theme preference.

---

## Files

- `index.html` — Layout, styling, dark mode, responsive rules, and settings sidebar markup.
- `script.js` — Hardware communication, timer logic, theme switching, charts, insights generation, and `localStorage` handling.
- `README.md` — Project documentation.
