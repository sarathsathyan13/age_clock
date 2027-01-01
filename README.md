# AGE Clock

A live, single-file life stopwatch that turns your date and time of birth into a real-time chronograph, total life statistics, custom milestone timeline, and birthday history dashboard.

**[Live Demo](https://sarathsathyan13.github.io/age_clock/)**

---

## Features

### Live Age Chronograph
- Real-time readout of **years, months, days, hours, minutes, seconds, and milliseconds** powered by `requestAnimationFrame`.
- Automatically pauses ticking when the browser tab is hidden (`visibilitychange`) and resumes when active.
- Switch between **Exact calendar** math (accounting for varying month lengths and leap years) and average-length calculations (`365.2422` days/year, `30.44` days/month).
- Quick header telemetry showing your **next birthday** and **next milestone** countdowns.

### Total Life Statistics
- Live cumulative totals for **months, weeks, days, hours, minutes, and seconds** lived.
- Estimated total **heartbeats** based on a customizable resting BPM (`30`–`220`, default `72`).
- **Birth weekday** readout.

### Custom Milestones Timeline
- Add, edit, and delete milestones using **seconds, minutes, hours, days, weeks, months, or years**.
- Includes built-in defaults: **1,000th Week**, **10,000th Day**, **250,000th Hour**, and **1 Billion Seconds**.
- Live summary counters for **upcoming**, **completed**, and **closest** milestones, plus one-click reset to defaults or clear all (with a native `<dialog>` confirmation modal).

### On This Day (Birthday History)
- Fetches historical **important events, general events, notable births, and observances/holidays** sharing your birthday.
- Multi-source fallback chain with automatic timeouts:
  1. Wikimedia On This Day API (`api.wikimedia.org`)
  2. Wikipedia REST API (`en.wikipedia.org/api/rest_v1`)
  3. Wikipedia Page Parse API with CORS (`en.wikipedia.org/w/api.php`)
  4. MuffinLabs History API (`history.muffinlabs.com`)
  5. Built-in offline fallback snapshot for the default date (November 13)
- Highlights events that **also happened in your birth year**.
- Category filter pills (`All`, `Important`, `Events`, `Births`, `Holidays`), live search by keyword or year, manual refresh, lazy-loaded thumbnails, and direct Wikipedia links.

### Themes & Personalization
- Three built-in themes:
  - **Dark** — *Obsidian* (warm vermilion & teal accents on charcoal)
  - **Light** — *Swiss Ceramic* (high-contrast daylight palette)
  - **Neon** — *Phosphor* (cyan & amber on deep dark)
- Configure your **display name**, **birth date & time**, **theme**, **heartbeat BPM**, and **exact calendar** toggle in the **Settings** tab.
- Hash-based routing (`#clock`, `#milestones`, `#history`, `#settings`) for direct links to any view.

---

## Getting Started

No build tools, package managers, or backend required — the entire app lives in [`index.html`](index.html).

### Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/sarathsathyan13/age_clock.git
   cd age_clock
   ```
2. Open `index.html` directly in any modern browser, or serve it locally:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

### Customize Defaults
To change the initial profile or preset milestones in [`index.html`](index.html), edit `CONFIG` and `DEFAULT_MILESTONES` inside the `<script>` block:

```js
const CONFIG = {
  DEFAULT_BIRTH: '2000-11-13T07:09:00',
  DEFAULT_NAME: 'SARATH P S - AGE Clock',
  PROFILE_KEY: 'ageClockProfile',
  LEGACY_BIRTH_KEY: 'birth',
  LEGACY_NAME_KEY: 'name',
  MILESTONES_KEY: 'lifeMilestones',
  AVG_DAYS_PER_YEAR: 365.2422,
  AVG_DAYS_PER_MONTH: 30.44,
  DEFAULT_HEARTBEAT_BPM: 72
};
```

---

## Data & Privacy

All personalization stays strictly in your browser:
- **Profile settings** (`name`, `birthIso`, `theme`, `exactCalendar`, `heartbeatBpm`) are stored in `localStorage` under `ageClockProfile` (plus legacy keys `name` and `birth`).
- **Custom milestones** are stored in `sessionStorage` under `lifeMilestones`, so they persist across refreshes within the same browser tab and reset when a new tab is opened.
- **External requests** are only made for Google Fonts (`Plus Jakarta Sans` and `JetBrains Mono`) and public historical event feeds when visiting the **On This Day** tab.

---

## Project Structure

```text
age_clock/
├── index.html   # Complete self-contained application (HTML, CSS, JavaScript)
└── README.md    # Project documentation
```

> **Note:** `index.html` includes optional progressive web app references for `manifest.json` and `service-worker.js` when served over HTTP(S). Those files are not currently included in this repository; the app works normally without them.

---

## Deployment

This repository is deployed via **GitHub Pages** from the `main` branch at [sarathsathyan13.github.io/age_clock](https://sarathsathyan13.github.io/age_clock/).
