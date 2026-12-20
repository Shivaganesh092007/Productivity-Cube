# 🧊 Productivity Cube

> A zero-dependency, **Web Serial** companion dashboard for a 6-sided physical Productivity Cube — flip the cube to switch tasks, auto-track focus time, visualize daily & weekly habits, and get instant productivity insights right in the browser.

[![Built with Vanilla JS](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)](#tech-stack)
[![Web Serial API](https://img.shields.io/badge/API-Web%20Serial-4285F4?logo=googlechrome&logoColor=white)](#serial-communication-protocol)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-None-2E7D32)](#project-structure)
[![License: Unspecified](https://img.shields.io/badge/Project-Design%20Thinking-6A1B9A)](#overview)

---

## Overview

Context switching kills deep work, and manual time trackers often get forgotten mid-session. **Productivity Cube** bridges physical interaction and browser analytics: each of the cube's 6 faces maps to a user-defined task. Turning a face upward switches the active timer, shifts the entire dashboard's color palette to give instant ambient feedback, and logs time both on the hardware and in browser `localStorage`.

Built as a **Design Thinking Project** with a strict **no-build, zero-dependency** frontend architecture so anyone can run it locally in seconds.

---

## Demo

[![Watch Demo Video](https://img.shields.io/badge/▶%20Watch%20Demo%20Video-Google%20Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1F1_R6FDFNuscUE66fjh_tlLr8lqdrS9M/view?usp=sharing)

- **Full Demo Walkthrough:** [Productivity Cube Demo Video (Google Drive)](https://drive.google.com/file/d/1F1_R6FDFNuscUE66fjh_tlLr8lqdrS9M/view?usp=sharing)

---

## Key Features

- **Real-Time Hardware Sync (Web Serial API):** Bidirectional serial communication at `115200` baud using `TextDecoderStream` and `TextEncoderStream` for live face detection and remote flash-reset commands.
- **6 Dynamic Per-Face Themes + Neon Dark Mode:** Every face switches the full UI palette (`--bg-color`, `--text-color`, `--border-color`, `--dot-color`, `--hover-color`, `--disabled-bg`) via CSS custom properties, with an optional glowing neon dark mode persisted across reloads.
- **Live Activity Timer & Soft Time Limits:** Tracks elapsed session time per face (`MM:SS` / `HH:MM:SS`) and triggers an animated warning banner when a configurable per-face limit (in minutes, `0` = unlimited) is reached.
- **Daily Breakdown (Donut Chart):** Pure-CSS `conic-gradient` donut chart with a dynamic task legend and formatted totals — no charting library required.
- **Weekly Overview (7-Day Bar Chart):** Interactive 7-day bar chart with hover tooltips breaking down every tracked task per day and highlighting today's bar.
- **Rule-Based Key Insights Engine:** Analyzes the last 7 days locally to generate readable summaries (active days, today vs. daily average, peak day, top task share, progress toward a 14-hour weekly target) and actionable suggestions (consistency, focus balance, burnout alerts beyond 4h/day).
- **Custom Task & Limit Configuration:** Slide-out settings sidebar to rename all 6 faces (defaults: `DSA`, `PHYSICS`, `DESIGN THINKING`, `MATHEMATICS`, `CHEMISTRY`, `Break`) and set time limits with inline input validation.
- **Safe Hardware Flash Reset:** Confirmation-guarded `RESET` command wipes the cube's flash memory while preserving historical data stored in the browser.
- **Responsive, Accessible Feedback:** Mobile-friendly CSS Grid layout (`<= 800px`), status dot indicator, and toast notifications for connection state, unsupported browsers, and hardware acknowledgements.

---

## Architecture

```mermaid
flowchart LR
    Cube["Physical Productivity Cube<br/>(6-Face Orientation + Flash)"]
    Serial["Web Serial API<br/>(115200 baud Streams)"]
    Parser["Line Buffer & Parser<br/>Side N | Time: Xs"]
    State["App State & Timer<br/>(active_face, face_seconds)"]
    Storage["Browser localStorage<br/>(pc_weekly, pc_tasks, pc_limits, pc_dark)"]
    UI["Dashboard Views<br/>(Timer, Donut Chart, Weekly Bars, Insights)"]

    Cube -- "Side N | Time: Ss" --> Serial
    Serial -- "RESET\\n" --> Cube
    Serial --> Parser --> State
    State <--> Storage
    State --> UI
```

---

## Serial Communication Protocol

Connects directly from the browser over USB/Serial at **`115200` baud** (no backend or bridge server needed).

| Direction | Message Format | Description |
| :--- | :--- | :--- |
| Cube → Browser | `Side <1-6> \| Time: <seconds>s\n` | Reports the upward face and its accumulated time on hardware |
| Browser → Cube | `RESET\n` | Requests a full wipe of the cube's flash memory |
| Cube → Browser | `SYSTEM RESET\n` | Confirms flash memory has been wiped; triggers a toast notification |

> **Compatibility Note:** The Web Serial API is supported in Chromium-based desktop browsers (**Google Chrome**, **Microsoft Edge**). Unsupported browsers display a friendly toast notification.

---

## Getting Started

Because the project has **no build step or external dependencies**, setup takes under a minute:

```bash
git clone https://github.com/Shivaganesh092007/Productivity-Cube.git
cd Productivity-Cube
```

Open `index.html` in **Chrome** or **Edge** — or serve it over `localhost` (recommended for Web Serial permissions):

```bash
# Option 1: Python
python -m http.server 8000

# Option 2: VS Code
# Right-click index.html -> "Open with Live Server"
```

Then visit `http://localhost:8000`, click **Connect Cube**, and select your cube's serial port.

### Trying Without Hardware

No physical cube connected? You can still explore the entire interface:
1. Use the **Face pointing up (`1–6`)** input on the dashboard to switch faces and preview all 6 color themes (both light and neon dark mode).
2. Open **Settings** to customize task names and per-face time limits.
3. Click **View Stats** and **View Detailed Analytics** to inspect the Daily Donut Chart, Weekly Bar Chart, and Key Insights views.

---

## Data Persistence (`localStorage`)

All user preferences and historical logs stay 100% client-side under four keys:

| Key | Purpose |
| :--- | :--- |
| `pc_weekly` | Map of `YYYY-MM-DD` → `{ face_seconds: number[6], tasks: string[6] }` |
| `pc_tasks` | Array of 6 custom task labels mapped to Faces 1–6 |
| `pc_limits` | Array of 6 optional per-face time limits (minutes; `0` or empty = none) |
| `pc_dark` | Dark mode preference (`'1'` or `'0'`) |

---

## Tech Stack

- **Frontend:** Semantic HTML5, CSS3 (Custom Properties, Grid, Flexbox, `conic-gradient`, `color-mix`, Keyframe Animations)
- **Logic:** Vanilla JavaScript (ES6+)
- **Hardware Bridge:** [Web Serial API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API) (`TextDecoderStream` / `TextEncoderStream`)
- **Storage:** Web `localStorage` API

---

## Project Structure

```text
Productivity-Cube/
├── index.html   # Layout, responsive & neon dark-mode styles, settings sidebar
├── script.js    # Web Serial I/O, timer, charts, insights engine, localStorage state
└── README.md    # Project documentation
```

---

## Per-Face Color System

| Face | Default Task | Light Accent | Dark Mode Accent |
| :---: | :--- | :---: | :---: |
| 1 | DSA | `#2e7d32` (Green) | `#66bb6a` |
| 2 | PHYSICS | `#1565c0` (Blue) | `#42a5f5` |
| 3 | DESIGN THINKING | `#6a1b9a` (Purple) | `#ab47bc` |
| 4 | MATHEMATICS | `#e65100` (Orange) | `#ffa726` |
| 5 | CHEMISTRY | `#c62828` (Red) | `#ef5350` |
| 6 | Break | `#00695c` (Teal) | `#26a69a` |

---

## Roadmap

- Export/import weekly productivity logs as JSON or CSV
- Optional browser notifications and audio chimes when a face limit is reached
- Local-timezone rollover support for midnight sessions
- Dark-mode contrast refinements for donut chart legends
- Escape custom task labels when rendering HTML templates

---

## Contributors

- [@chinreddyhiteswarreddy](https://github.com/chinreddyhiteswarreddy)
- [@guruaryakrishna](https://github.com/guruaryakrishna)
- [@ishan5971](https://github.com/ishan5971)
- [@Shivaganesh092007](https://github.com/Shivaganesh092007)
