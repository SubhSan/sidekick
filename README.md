# Sidekick

This extension was built as learning project in order to get familiar with **Vibe Coding** with the help of **Google Antigravity ADE** (Agentic Development Environment)

A privacy-first **Chrome Manifest V3** extension that replaces the New Tab page with a personal productivity dashboard and adds browser-wide tab management, focus blocking, reading mode, and an optional BYOK (Bring Your Own Key) AI assistant.

Built with **WXT**, **React 19**, **TypeScript**, and **Tailwind CSS v4**.

---

## Features

### New Tab Dashboard (`entrypoints/newtab/`)
- **Greeting & Clock:** Time-aware greeting with inline editable name and live clock.
- **Daily Focus & Tasks:** Set a daily focus intention and manage a persistent task list.
- **Pomodoro Timer:** Work, short break, and long break timer managed via `chrome.alarms`, with desktop notifications and procedural Web Audio ambient soundscapes (Rain, White Noise, Cafe).
- **Command Search:** Omnibox-style bar supporting quick prefixes:
  - `t <task>` / `todo <task>` — add a task
  - `f <focus>` — set daily focus
  - `b <query>` — search bookmarks inline
  - Direct URL navigation (`domain.com`, `https://...`)
  - Web search via **Google**, **DuckDuckGo**, or **Bing**
- **Weather & Dynamic Wallpapers:** Live weather powered by **Open-Meteo** (cached locally with 30-minute TTL) and geocoding via **Open-Meteo** / **BigDataCloud**. Supports animated weather scenes, daily photos, fixed gradient presets, and custom image/video uploads stored locally in IndexedDB.
- **Bookmarks, Recently Closed & Read Later:** Quick-access panels for Chrome bookmarks, recently closed tabs, and saved Read Later articles.

### Extension Popup (`entrypoints/popup/`)
- **Tabs:** Fuzzy search across open tabs (`Fuse.js`), group tabs, detect and close duplicate tabs, and save/restore tab sessions.
- **Bookmarks:** Instant fuzzy search over Chrome bookmarks.
- **Focus:** Toggle Focus Mode and manage a domain blocklist with starter suggestions.
- **Settings:** Configure name, theme (`auto`, `dark`, `light`), search engine, weather unit (`°C` / `°F`), wallpaper mode, Groq API key (with key test), and the **AI Mode** toggle.

### Focus Mode & Site Blocker (`entrypoints/blocked/`)
- Uses `chrome.declarativeNetRequest` dynamic rules to redirect blocked domains to a distraction-free blocked page showing your daily focus and task progress.
- Supports temporary 5-minute passes managed with `chrome.alarms`.

### Floating Page Assistant & Reading Mode (`entrypoints/content.ts`, `entrypoints/reader/`)
- **Draggable Edge Panel:** Shadow DOM floating widget on web pages for one-click **Read Later**, **Reading Mode**, **Bookmark**, **Group Tabs**, **Dedupe Tabs**, and **Screenshot** capture.
- **Context Menu:** Right-click any page to **Save to Read Later** or **Open in Reading Mode**.
- **Reading Mode:** Extracts clean article content and renders it in a customizable reader view (serif/sans-serif font toggle, adjustable font size, word count, and estimated reading time).

### Optional AI Mode (BYOK via Groq)
Every core feature works completely offline/locally without AI. When you add a **Groq API key** and enable **AI Mode** in Settings, Sidekick unlocks and enhances workflows via the background service worker (`llama-3.3-70b-versatile` and `llama-3.1-8b-instant`):
- **Alt + Hover Jargon Lookup:** Hold `Alt` and hover over unfamiliar terms for inline definitions (cached locally with LRU eviction).
- **Smart Upgrades:** AI-assisted task splitting, tab grouping, bookmark tagging, query expansion, and article summarization.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Extension Framework | [WXT](https://wxt.dev/) (`^0.20.27`), Manifest V3 |
| UI | React 19 (`^19.2.4`), TypeScript (`^5.9.3`), Tailwind CSS v4 (`@tailwindcss/vite`) |
| Icons | `lucide-react` |
| Search & Parsing | `fuse.js`, `@mozilla/readability`, `dayjs` |
| Storage | `wxt/utils/storage` (`chrome.storage.local`), `idb` (IndexedDB) |
| Testing | Vitest (`^4.1.9`), `jsdom` |
| Package Manager | `pnpm` |

---

## Project Structure

```text
.
├── .gitignore
├── phased_execution_plan.md
├── prd_extension.md
└── sidekick/                  # WXT extension package
    ├── assets/                # Global styles (Tailwind CSS)
    ├── components/            # Shared React UI components
    ├── entrypoints/
    │   ├── background.ts      # Service worker (message router, DNR, alarms, Groq & weather clients)
    │   ├── content.ts         # Content script (floating panel, selection/jargon tooltips, extraction)
    │   ├── newtab/            # New Tab dashboard entrypoint
    │   ├── popup/             # Toolbar popup entrypoint
    │   ├── options/           # Options page entrypoint
    │   ├── reader/            # Reading Mode page entrypoint
    │   └── blocked/           # Focus Mode blocked-site redirect entrypoint
    ├── lib/                   # Storage schema, typed messaging, pure helpers, API clients
    ├── public/icon/           # Extension icons (16, 32, 48, 128)
    ├── tests/                 # Vitest unit tests
    ├── package.json
    ├── tsconfig.json
    ├── vitest.config.ts
    └── wxt.config.ts
```

---

## Getting Started

### Prerequisites

- **Node.js** (LTS recommended)
- **pnpm**

### Installation & Development

All extension commands run from inside the `sidekick/` directory:

```bash
cd sidekick
pnpm install
```

Start the WXT development server (builds to `.output/chrome-mv3` with watch/reload):

```bash
pnpm dev
```

### Load in Chrome

1. Open `chrome://extensions` in Chrome or a Chromium-based browser.
2. Enable **Developer mode** (top-right toggle).
3. Click **Load unpacked** and select `sidekick/.output/chrome-mv3`.

### Production Build & Packaging

Build the production extension bundle:

```bash
pnpm build
```

Create a distributable `.zip` archive:

```bash
pnpm zip
```

---

## Running Tests

Run the Vitest unit test suite:

```bash
cd sidekick
pnpm test
```

Run tests in watch mode:

```bash
pnpm test:watch
```

---

## Privacy & Network Usage

- **Local-only persistence:** Settings, tasks, focus sessions, blocklists, and your Groq API key are stored locally in `chrome.storage.local` (never `chrome.storage.sync`). Custom wallpapers are stored locally in IndexedDB.
- **No telemetry or accounts:** Sidekick collects no analytics or tracking data.
- **External requests:** Network calls are limited to:
  - `https://api.open-meteo.com/*` & `https://geocoding-api.open-meteo.com/*` (weather forecasts and city lookup)
  - `https://api.bigdatacloud.net/*` (reverse geocoding when GPS location is used)
  - `https://api.groq.com/*` (only when **AI Mode** is enabled with your own API key)
