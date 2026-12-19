# PRD — Sidekick Chrome Extension
### A privacy-first personal dashboard, tab manager, and optional-AI browsing assistant

**Version:** 1.2 | **Date:** July 2026 | **Target:** Chrome (Manifest V3), Chromium browsers
**Status:** Reflects shipped code as of July 2026. All features described are implemented.

---

## 0. How to Use This Document (for LLM agents)

This PRD is the single source of truth for rebuilding Sidekick from scratch. Read it top to bottom before writing any code. Key sections:

- **§1** — product intent and non-negotiable design laws
- **§2** — exact tech stack, every dependency, and why each was chosen
- **§3** — file/folder structure and the messaging contract every feature must follow
- **§4** — complete feature specs with exact CSS values, API endpoints, and data shapes
- **§5** — weather system deep-dive (most complex subsystem)
- **§6** — wallpaper system deep-dive (second most complex)
- **§7** — AI routing pattern every upgradeable feature must follow
- **§11** — build phases (10 ordered phases, each ending in a clean loadable build)
- **§12** — feature classification table
- **§13** — cross-cutting rules (enforced in code review)

When in doubt: look at §9 before adding anything.

---

## 1. Product Summary

Sidekick replaces Chrome's new tab page with a personal productivity dashboard and adds browser-wide power features. It is a Chrome extension built on Manifest V3.

**Core design laws — non-negotiable, applies to every feature:**

1. **Local-first, no-AI-first.** Every feature ships with a fully working non-AI implementation. AI is an upgrade layer, never a dependency.
2. **AI Mode is an explicit toggle** in Settings, OFF by default. Turning it ON requires a validated Groq API key (user-supplied, BYOK).
3. **Same buttons, smarter underneath.** When AI Mode is ON, the same UI actions silently route to the AI implementation. No separate "AI buttons" for upgradeable features.
4. **AI-only features** (no sensible non-AI version) show a clear "This feature needs AI Mode — turn it on in Settings" message when AI is OFF. Never fail silently.
5. **Privacy:** No accounts, no analytics, no telemetry, no remote config. All data in `chrome.storage.local` / IndexedDB on-device. The ONLY network calls ever made: (a) Open-Meteo weather API, (b) BigDataCloud reverse-geocoding (lat/lon only, one-time on GPS enable), (c) Groq API when AI Mode is ON, (d) search navigation the user explicitly triggers. The Groq API key is stored in `chrome.storage.local` only — **never** `chrome.storage.sync`.

---

## 2. Tech Stack

Every dependency listed here is in `package.json`. Do not add new dependencies without adding them here.

| Concern | Package / API | Exact version | Notes |
|---|---|---|---|
| Extension framework | **WXT** (`wxt` package) | `^0.20.27` | Vite-based, MV3, file-based entrypoints. Config in `wxt.config.ts`. |
| UI framework | **React 19** + **TypeScript** | react `^19.2.4`, ts `^5.9.3` | Strict mode. No class components. |
| Styling | **Tailwind CSS v4** + `@tailwindcss/vite` | `^4.3.2` | v4 uses `@import "tailwindcss"` not `@tailwind` directives. CSS vars for theme tokens. |
| Build plugin | `@vitejs/plugin-react` | `^6.0.3` | `fastRefresh: false` — shadow DOM breaks HMR |
| WXT React module | `@wxt-dev/module-react` | `^1.1.5` | Required alongside wxt for React support |
| State | React `useState`/`useEffect` + WXT `storage.defineItem` | — | No Redux, no Zustand. Local state only. |
| Manifest | **Manifest V3** | — | Service worker background, DNR for blocking |
| AI provider | **Groq** via `fetch` from background SW | — | Never call Groq from content scripts or UI |
| Weather | **Open-Meteo** free API | — | No API key needed. `api.open-meteo.com/v1/forecast` |
| Reverse geocoding | **BigDataCloud** free API | — | `api.bigdatacloud.net/data/reverse-geocode-client` |
| City geocoding | **Open-Meteo geocoding** | — | `geocoding-api.open-meteo.com/v1/search` |
| Reading mode | **`@mozilla/readability`** | `^0.6.0` | Run in **content script** via `chrome.tabs.sendMessage`. Background sends `EXTRACT_ARTICLE` message to content script, which runs Readability on the live DOM. Background only stores the result in `chrome.storage.local`. |
| Site blocking | **`chrome.declarativeNetRequest`** | — | Dynamic rules only (not static) |
| Tab grouping | `chrome.tabs` + `chrome.tabGroups` | — | Native Chrome APIs |
| Fuzzy search | **Fuse.js** | `^7.4.2` | Used in popup tab search AND bookmarks panel search |
| Large binary storage | **`idb`** package | `^8.0.3` | IndexedDB wrapper for custom wallpaper images and videos |
| Dates/times | **Day.js** | `^1.11.21` | Imported as `import dayjs from 'dayjs'` |
| Icons | **lucide-react** | `^1.23.0` | Tree-shaken. Import only what's used. |
| Test runner | **Vitest** | `^4.1.9` | `pnpm test` = `vitest run`; `pnpm test:watch` = `vitest` |
| DOM test env | **jsdom** | `^29.1.1` | devDependency for vitest |

### WXT project setup specifics

```ts
// wxt.config.ts
import { defineConfig } from 'wxt';
import tailwind from '@tailwindcss/vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  vite: () => ({
    plugins: [react({ fastRefresh: false }), tailwind()],
  }),
  manifest: {
    name: 'Sidekick',
    permissions: ['storage','tabs','tabGroups','sessions','bookmarks',
      'declarativeNetRequest','scripting','activeTab','notifications',
      'favicon','contextMenus','alarms','downloads','history'],
    host_permissions: ['https://api.groq.com/*','https://api.open-meteo.com/*',
      'https://geocoding-api.open-meteo.com/*','https://api.bigdatacloud.net/*','<all_urls>'],
    chrome_url_overrides: { newtab: 'newtab.html' },
    web_accessible_resources: [{ resources: ['blocked.html'], matches: ['<all_urls>'] }],
  },
});
```

WXT auto-discovers entrypoints from `entrypoints/` folder. Each folder with a React app needs `main.tsx` + `index.html`. Background is `entrypoints/background.ts` (exports `default defineBackground(...)`).

---

## 3. Architecture

### Folder structure

```
wxt.config.ts
entrypoints/
  newtab/            main.tsx + index.html → chrome_url_overrides.newtab
  popup/             main.tsx + index.html → toolbar popup
  options/           main.tsx + index.html → options page (minimal, MV3 compliance)
  background.ts      service worker: message router, Groq client, DNR, weather, tab ops
  content.ts         content script (all_urls): explain, jargon, reading mode, floating assistant
  reader/            main.tsx + index.html → reader.html (reading mode display page)
  blocked/           main.tsx + index.html → blocked.html (focus-mode redirect target)
components/          shared React components (imported by entrypoints)
  AskTabs.tsx        popup Ask tab — tab selection, question input, map-reduce answer display
  BookmarkSearch.tsx popup Bookmarks tab — Fuse.js search over title/url/tags, tag filter chips
  BookmarksPanel.tsx newtab fixed overlay — full Chrome bookmark tree, search, drag-to-reorder
  Clock.tsx          newtab clock — HH:mm (tabular-nums), date line, 1s tick via setInterval
  CommandSearch.tsx  newtab omnibox — delegates to lib/command.ts parseCommand(), bookmark dropdown
  DailyFocus.tsx     newtab focus input — saves {text,dateISO} to store.focus, yesterday placeholder
  FocusMode.tsx      popup Focus tab — blocklist editor, toggle, starter suggestion chips
  Greeting.tsx       newtab greeting — inline name edit, re-exports getTimeOfDay/getGreeting
  Onboarding.tsx     first-run modal — name input, optional Groq key, slides, sets onboardingDone
  ReadLaterSection.tsx newtab read-later list — shows unread count, open/remove/mark-read
  RecentlyClosed.tsx newtab recently closed — chrome.sessions.getRecentlyClosed, collapsible
  SessionList.tsx    popup Tabs tab — saved sessions list with rename/restore/delete
  Settings.tsx       popup Settings tab — all settings fields, Groq key test, AI Mode toggle
  TabSearch.tsx      popup Tabs tab — Fuse.js search (title 0.7, url 0.3), click to switch tab
  TaskList.tsx       newtab task panel (TaskPanel) + task input (TaskInput) — see §4
  ThemeProvider.tsx  wraps all pages — resolves theme, sets data-theme on <html>
  Wallpaper.tsx      newtab background — animated scenes, preset picker, custom upload
  WeatherCard.tsx    newtab weather — location, WMO icons, temp, advice, C/F toggle
lib/
  storage.ts         typed storage keys + defaults — SINGLE SOURCE OF TRUTH for all data
  messages.ts        Msg discriminated union + sendMsg() + registerHandler() + installRouter()
  command.ts         parseCommand(), buildSearchUrl() — command prefix parsing for CommandSearch
  groq.ts            callGroq(), testGroqKey(), MODELS, error codes
  groq-pure.ts       AI_ERROR_STRINGS, MODELS constants (no storage import, safe for tests)
  router.ts          routeFeature() — AI-with-fallback pattern
  tasks.ts           addTask(), toggleTask(), deleteTask(), addTasks(), getTasks() — write ops
  tasks-pure.ts      pruneTasks(), splitTasksSimple(), hasSplitTrigger() — pure functions
  tabs.ts            groupTabsSimple(), findDuplicateTabs(), closeDuplicateTabs(),
                     saveSession(), restoreSession(), deleteSession(), renameSession()
  tabs-pure.ts       etld1(), normalizeUrl(), domainToColor() — pure, unit-testable
  bookmarks.ts       getBookmarks(), searchBookmarks(), autoTagBookmark(), removeBookmarkTags(),
                     tagAllExistingBookmarks() — 5-minute LRU cache on getBookmarks result
  bookmarks-pure.ts  autoTagUrl(), extractDomainTag(), extractPathTag(), STOPWORDS — pure
  weather.ts         fetchWeather(), getCachedWeather(lat, lon), forceRefreshWeather(), geocodeCity()
  weather-pure.ts    WMO_MAP, adviceFor(), celsiusToFahrenheit(), formatTemp(), interfaces
  readlater.ts       getReadLater(), saveReadLater(), removeReadLater(), markReadLaterRead()
  wallpaper.ts       saveCustomWallpaper(id,blob), getCustomWallpaper(id), deleteCustomWallpaper(),
                     listCustomWallpapers(), validateWallpaperFile(file), isVideoType(mimeType: string)
  focus.ts           getTodayISO(), isFocusExpired()
  theme.ts           resolveTheme() — used by ThemeProvider
  prompts.ts         ALL LLM prompt templates — nowhere else
  greeting.ts        getTimeOfDay(), getGreeting() — time-of-day greeting text
tests/               vitest unit tests — run with `pnpm test` (vitest run) or `pnpm test:watch`
  command.test.ts    tests for parseCommand() and buildSearchUrl()
public/wallpapers/   10 placeholder PNG files (w1.png–w10.png) — NOT the fixed presets
assets/tailwind.css  global CSS with @import "tailwindcss" and CSS custom property tokens
```

### Messaging contract (mandatory pattern)

UI surfaces **never** call `fetch` or privileged Chrome APIs directly. Every operation goes through `chrome.runtime.sendMessage`. The background SW handles it and returns a typed envelope.

```ts
// lib/messages.ts — the Msg union and envelope types
type Msg =
  | { type: 'PING'; payload?: undefined }
  | { type: 'FOCUS_APPLY'; payload?: undefined }
  | { type: 'FOCUS_PASS'; payload: { domain: string; returnUrl: string } }
  | { type: 'GET_LAST_URL'; payload?: undefined }
  | { type: 'GET_PASS_STATE'; payload?: undefined }
  | { type: 'WEATHER_GET'; payload?: undefined }
  | { type: 'TABS_GROUP'; payload?: undefined }
  | { type: 'TABS_DEDUPE'; payload?: undefined }
  | { type: 'SESSION_SAVE'; payload: { name: string } }
  | { type: 'SESSION_RESTORE'; payload: { id: string } }
  | { type: 'READ_LATER_SAVE'; payload: { url: string; title: string; excerpt: string; favicon?: string } }
  | { type: 'OPEN_READER'; payload: { url: string } }
  | { type: 'BOOKMARK_PAGE'; payload: { url: string; title: string } }
  | { type: 'SCREENSHOT'; payload?: undefined }
  | { type: 'AI_EXPLAIN'; payload: { text: string; pageTitle?: string; url?: string } }
  | { type: 'AI_JARGON'; payload: { term: string; sentenceContext: string } }
  | { type: 'AI_SPLIT'; payload: { raw: string } }
  | { type: 'AI_TAG'; payload: { title: string; url: string; metaDescription?: string } }
  | { type: 'AI_GROUP'; payload: { tabs: Array<{ i: number; title: string; host: string }> } }
  | { type: 'AI_ASK_TABS'; payload: { question: string; tabIds: number[] } }
  | { type: 'AI_SUMMARIZE'; payload: { articleText: string } }
  | { type: 'AI_QUERY_EXPAND'; payload: { query: string } }
  | { type: 'KEY_TEST'; payload: { key: string } }
  | { type: 'TABS_FIND'; payload: { query: string } };

type Ok<D> = { ok: true; data: D };
type Err = { ok: false; error: { code: string; message: string } };
type Envelope<D> = Ok<D> | Err;

// sendMsg from any UI surface:
const res = await sendMsg<{ url: string }>({ type: 'GET_LAST_URL' });
if (res.ok) console.log(res.data.url);

// registerHandler in background.ts:
registerHandler('FOCUS_APPLY', async () => {
  await applyFocusRules();
  return { applied: true };
});
```

**Note on `TABS_FIND`:** The `Msg` union includes `{ type: 'TABS_FIND'; payload: { query: string } }` but no background handler is registered for it. It was added to the union for future use. Do not add a handler for it unless implementing a new feature.

### Informal Chrome messages (NOT in the Msg union)

These messages are sent directly via `chrome.tabs.sendMessage` from background.ts to the content script, bypassing the formal Msg type. The content script handles them via a raw `chrome.runtime.onMessage` listener. They are intentionally outside the typed Msg contract because they go in the opposite direction (SW → content) and the content script isn't an extension page.

```ts
// background.ts → content script (NOT in Msg union, NOT routed through sendMsg)
{ type: 'EXTRACT_ARTICLE' }   // Content script runs @mozilla/readability on live DOM, returns { title, content, byline, length }
{ type: 'EXTRACT_TEXT', maxChars: number }  // Content script returns document.body.innerText.slice(0, maxChars)
{ type: 'GET_EXCERPT' }       // Content script returns first 40 words of body text for read-later save
```

### Storage schema (`lib/storage.ts`)

All storage is defined with `storage.defineItem` from `wxt/utils/storage`. This gives typed getValue/setValue/watch methods.

```ts
import { storage } from 'wxt/utils/storage';

// Types
export type Theme = 'light' | 'dark' | 'auto';
export type AutoThemeBy = 'system' | 'time';
export type SearchEngine = 'google' | 'duckduckgo' | 'bing';
export type TempUnit = 'c' | 'f';
export type WallpaperMode = 'fixed' | 'custom' | 'weather'; // NO 'daily' mode

export interface Settings {
  name: string;
  theme: Theme;
  autoThemeBy: AutoThemeBy;
  aiMode: boolean;
  searchEngine: SearchEngine;
  tabNudgeThreshold: number;
  weather: { unit: TempUnit; lat?: number; lon?: number; place?: string };
  wallpaper: { mode: WallpaperMode; fixedId?: string; customId?: string };
  onboardingDone: boolean;
}

export const DEFAULT_SETTINGS: Settings = {
  name: '', theme: 'auto', autoThemeBy: 'system', aiMode: false,
  searchEngine: 'google', tabNudgeThreshold: 20,
  weather: { unit: 'c' },
  wallpaper: { mode: 'weather' },
  onboardingDone: false,
};

export interface Task { id: string; text: string; done: boolean; createdAt: number; }
export interface SavedSession { id: string; name: string; createdAt: number; tabs: Array<{ url: string; title: string; pinned: boolean }>; }
export interface ReadLaterItem { id: string; url: string; title: string; favicon: string; excerpt: string; addedAt: number; source: 'simple' | 'ai'; }
export interface FocusEntry { text: string; dateISO: string; }
export interface WeatherCache { data: unknown; fetchedAt: number; }

export const store = {
  settings:     storage.defineItem<Settings>('local:settings', { fallback: DEFAULT_SETTINGS }),
  groqKey:      storage.defineItem<string>('local:groqKey', { fallback: '' }),  // NEVER sync
  focus:        storage.defineItem<FocusEntry | null>('local:focus', { fallback: null }),
  tasks:        storage.defineItem<Task[]>('local:tasks', { fallback: [] }),
  blocklist:    storage.defineItem<string[]>('local:blocklist', { fallback: [] }),
  focusModeOn:  storage.defineItem<boolean>('local:focusModeOn', { fallback: false }),
  sessionsSaved: storage.defineItem<SavedSession[]>('local:sessionsSaved', { fallback: [] }),
  bookmarkTags: storage.defineItem<Record<string, string[]>>('local:bookmarkTags', { fallback: {} }),
  bookmarkOrder: storage.defineItem<Record<string, string[]>>('local:bookmarkOrder', { fallback: {} }),
  readLater:    storage.defineItem<ReadLaterItem[]>('local:readLater', { fallback: [] }),
  jargonCache:  storage.defineItem<Record<string, { def: string; at: number }>>('local:jargonCache', { fallback: {} }),
  weatherCache: storage.defineItem<WeatherCache | null>('local:weatherCache', { fallback: null }),
};
```

---

## 4. New Tab Dashboard (entrypoints/newtab/)

### Layout

```
┌─────────────────────────────────────────────────────────────┐
│ [Bookmarks pill]    [Tab+History search bar, max 640px]  [🖼][🎯Focus]│  ← top bar, fixed
├─────────────────────────────────────────────────────────────┤
│                                                             │
│              Greeting                                       │
│              Clock + Date                                   │  ← center glass panel
│              Daily Focus input                              │     rgba(0,0,0,0.25)
│              Command Search                                 │     backdrop-filter: blur(12px)
│              Task Input                                     │     max-w-2xl, rounded-2xl
│              Read Later section                             │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│ [Recently Closed]                   [Weather Card]          │  ← bottom row, fixed
└─────────────────────────────────────────────────────────────┘

Fixed overlays (outside main flow):
- [Task Panel]     position:fixed; top:6px; right:148px; width:220px  (conditional on tasks > 0)
- [Focus button]   position:fixed; top:12px; right:56px (normal) / 20px (focus mode on)
- [Bookmarks pill/panel] position:fixed; top:6px; left:20px
- [Wallpaper]      position:fixed; inset:0; z-index:-10
```

**Focus mode view:** When `focusMode === true`, the entire newtab UI hides — top bar, center column, bottom row, bookmarks panel all get `display:none`. Only the wallpaper and focus text remain. The focus text is shown centered on screen. Task panel stays visible (z-index still renders) so tasks can be checked off.

**Focus flash animation:** When the focus button is toggled, a `sk-focus-flash` CSS animation fires — a white overlay div that fades in and out in 0.35s with `animation-fill-mode: forwards`. Implemented by adding/removing a CSS class on toggle click.

### Glass panel style (reused across task panel, bookmarks panel, focus button)

```ts
// Dark glass — used for task panel, focus button, bookmarks panel
background: 'rgba(10,12,22,0.52)'
backdropFilter: 'blur(20px)'
WebkitBackdropFilter: 'blur(20px)'
border: '1px solid rgba(255,255,255,0.09)'
borderRadius: 14  // panels
borderRadius: 999 // pills/buttons

// Center column glass (slightly lighter)
background: 'rgba(0,0,0,0.25)'
backdropFilter: 'blur(12px)'
```

### Onboarding

`components/Onboarding.tsx` — shown on first install when `settings.onboardingDone === false`. Multi-slide modal overlay on the new tab page. **Exactly 4 slides** with 4 progress dots (current dot accent-colored). X button (top-right) dismisses at any time by calling `handleDone()`.

**Slide 0 — Welcome + name:** Heading "Welcome to Sidekick". Name input field, saves to `settings.name` on blur and on Enter. Advance button "Let's go →".

**Slide 1 — Tour:** Heading "What Sidekick does". Overview of the 3–4 main features (focus, tasks, tabs, weather). Advance button "Next →".

**Slide 2 — Optional AI key:** Heading "Power it up with AI (optional)". Groq API key input. "Test key" button → tests inline, shows green checkmark or red error. On success: saves key to `store.groqKey` AND sets `settings.aiMode = true`. Key is optional — skip button "Skip for now" advances without saving. Advance button only enabled after successful test (or skip).

**Slide 3 — Privacy Promise:** Heading "Your data stays yours". Bullet list: no accounts, no analytics, no remote config, all data local. "Get started →" calls `handleDone()`.

**`handleDone()`:** sets `settings.onboardingDone = true`; if `draftName` is set also saves `settings.name = draftName`.

### Tab + History Search Bar

Pinned to top, centered, `max-width: 640px`. Implemented entirely in `entrypoints/newtab/App.tsx` as `TabSearchBar` component (no separate file).

**Behavior:**
- On focus/click: immediately shows ALL open tabs (no query needed — synchronous from `useRef` cache)
- As user types: filters open tabs synchronously AND appends `chrome.history.search` results async
- Deduplicates history results against open tab URLs
- Two sections in dropdown: "Open Tabs" (Switch action) and "History" (Open action)
- Keyboard: ArrowDown/Up to navigate, Enter to activate, Esc to dismiss
- Favicons: `https://www.google.com/s2/favicons?sz=16&domain_url=…` with error fallback

**Tab list caching pattern** (avoid state delays):
```ts
const allTabsRef = useRef<chrome.tabs.Tab[]>([]);
useEffect(() => {
  chrome.tabs.query({}, (tabs) => { allTabsRef.current = tabs; });
  const listener = () => chrome.tabs.query({}, (tabs) => { allTabsRef.current = tabs; });
  chrome.tabs.onCreated.addListener(listener);
  chrome.tabs.onRemoved.addListener(listener);
  chrome.tabs.onUpdated.addListener(listener);
  return () => { /* remove all listeners */ };
}, []);
```

### Greeting

`lib/greeting.ts` — returns "Good morning/afternoon/evening/night, {name}" based on hour:
- 5–11: morning, 12–16: afternoon, 17–20: evening, 21–4: night

Time-of-day check runs every 60 seconds via `setInterval` so the greeting updates without a reload.

Name stored in `settings.name`. Empty name shows "Set your name →" link. Click the `<h1>` greeting text to enter inline edit mode: the `<h1>` is replaced with an `<input>` element. Input width: `Math.max(80, draftName.length * 30) + 'px'` (grows with content). Save: on blur or Enter → saves `draftName` to `settings.name`. `<h1>` className: `text-4xl font-semibold`.

### Clock

Updates every second via `setInterval`. Format: `HH:MM` (24h or 12h based on locale). Date line: `"Friday, July 4"` using Day.js `.format('dddd, MMMM D')`.

### Daily Focus

Single-line text input. Stored as `{ text, dateISO }` in `store.focus`. Expires at midnight — yesterday's focus shown as placeholder input for one day, then cleared. Uses `dayjs` (must be imported — `import dayjs from 'dayjs'`).

### Command Search Box

Omnibox-style. Parsed by `parseCommand()` in `lib/command.ts`, executed on Enter:
- `t <text>` or `todo <text>` → `addTask(text)` from `lib/tasks.ts`
- `f <text>` → set today's focus to `text`
- `b <query>` → search bookmarks live as user types; dropdown shows up to 6 results; ArrowUp/Down to navigate, Enter to open; no query shows first 6 bookmarks alphabetically
- Bare domain (has `.`, no spaces, matches hostname regex) → `window.location.href = 'https://' + input`
- Starts with `http://` or `https://` or `ftp://` → navigate directly
- Anything else → `buildSearchUrl(text, settings.searchEngine)` (google/duckduckgo/bing)

**No slash prefixes, no bang prefixes (`!g`, `!d`, `!b`).** The actual prefixes are plain letters: `t `, `f `, `b `.

Cycling hints: the `HINT_EXAMPLES` array contains 10 strings shown as placeholder/tip text rotating every 5000ms via `setInterval`. Example entries: `"t Buy groceries"`, `"f Ship the feature"`, `"b react hooks"`, `"reddit.com"`, etc. (exact strings defined in component).

**Props:** `CommandSearch` accepts optional `onTaskAdded?: () => void` callback called after a task is added via `t ` prefix.

**Bookmark dropdown:** `b` (no query) shows first 6 bookmarks alphabetically. Any query shows top 6 Fuse.js results. When dropdown is open, the input's bottom border-radius flattens to 0 (dropdown attaches flush below). ArrowUp/Down navigates, Enter opens the focused bookmark URL.

`parseCommand` and `buildSearchUrl` live in `lib/command.ts` — a pure module with its own unit tests in `tests/command.test.ts`.

### Task Input + Task Panel

**Task Input** lives in center glass panel. `<input>` with `onKeyDown` for Enter. Shows "Split into tasks" button when input contains newlines, `;`, `,` or is >80 chars (`hasSplitTrigger()` from `tasks-pure.ts`).

**Split preview modal:** When splitter button clicked, `splitTasksSimple()` runs (pure, no AI). Shows chips of each task. User can remove chips. Confirm → `addTasks(chips)`.

**Task Panel** — `components/TaskList.tsx`, exported as `TaskPanel`:
- `position: fixed; top: 6px; right: 148px; width: 220px; z-index: 40`
- Renders `null` when `tasks.length === 0` (absent from DOM entirely)
- Glass style: `rgba(10,12,22,0.52)` + `blur(20px)`
- Entrance animation: `sk-panel-in` keyframe (`translateX(16px)→0, opacity 0→1`, 250ms)
- Header: "TASKS" label + `done/total` count + collapse chevron
- Progress bar: `height: 2px`, indigo `#6366f1`, `transition: width 0.35s ease`
- Task list: `max-height: 300px`, `overflow-y: auto`, `gap: 1`
- Each task row: 15×15px checkbox (indigo fill + Check icon when done), text, hover-reveal Trash2 icon
- Done tasks: `text-decoration: line-through`, `color: rgba(255,255,255,0.28)`
- Auto-prune: tasks with `done: true` AND `createdAt` older than 7 days removed on load
- Max 200 tasks stored

Tasks persist via `store.tasks`. Write ops: `addTask()`, `toggleTask()`, `deleteTask()`, `addTasks()` from `lib/tasks.ts`. Read with `store.tasks.watch(cb)` for live updates.

### Read Later Section

`components/ReadLaterSection.tsx` — renders inside the center glass panel. Returns `null` (renders nothing) if `items.length === 0`. Shows at most `MAX_VISIBLE = 6` items.

**Unread count badge:** `items.filter(i => i.addedAt > 0).length` — only counts items with positive `addedAt` (items marked as read have negative `addedAt` — see cross-cutting rule 15).

**Item rendering:**
- `isRead = item.addedAt < 0` (marked read items have negated addedAt)
- Time display: `dayjs(Math.abs(item.addedAt)).fromNow()` — requires `dayjs/plugin/relativeTime` (see rule 16)
- Clicking the title: if not already read, calls `markReadLaterRead(item.id)` before navigating to `item.url`
- "AI" chip badge shown if `item.source === 'ai'`
- Remove button: calls `removeReadLater(item.id)`

### Focus Mode Button

`position: fixed; top: 12px; z-index: 50`
- Normal mode: `right: 56px` (leaves room for wallpaper picker button at `right: 20px`)
- **Wallpaper picker button:** `position: absolute; top: 12px; right: 20px`, `<Image size={13} />` icon (lucide), pill style, `opacity-0` until hover (uses Tailwind `group-hover` or CSS hover transition). Hidden when focus mode is ON.
- Focus mode ON: `right: 20px`
- Shows `<Target size={13} />` icon (lucide) + "Focus" label
- When ON: `background: rgba(99,102,241,0.5)`, `border: 1px solid rgba(99,102,241,0.7)`, `boxShadow: 0 0 20px rgba(99,102,241,0.3)`, label → "Exit Focus"
- Toggle fires `sk-focus-flash` animation (white overlay, 350ms, `forwards` fill), then sets state
- **Persistence:** On toggle: `await store.focusModeOn.setValue(on)` then `sendMsg({ type: 'FOCUS_APPLY' })`. On mount: `store.focusModeOn.getValue().then(setFocusMode)`. Survives new tabs.

### Bookmarks Panel

`components/BookmarksPanel.tsx` — `position: fixed; top: 6px; left: 20px; z-index: 40`. Hidden when `focusMode` is true.

**Collapsed pill:** Bookmark icon + "Bookmarks" label + count badge. Same glass pill style as Focus button.

**Expanded panel:** `width: 260px`, `max-height: calc(100vh - 80px)`, custom scrollbar 4px wide. Entrance: `sk-bm-panel-in` keyframe (`translateX(-12px)→0`, 250ms). **Keyboard:** Escape with query text → clears query (stays open); Escape with empty query → closes panel.

**Tree rendering:**
- `chrome.bookmarks.getTree()` on mount. Chrome returns `[root]` where `root.children = [BookmarksBar(id="1"), OtherBookmarks(id="2"), Mobile(id="3")]`
- Map Chrome's `BookmarkTreeNode[]` to internal `BNode` interface: `{ id, title, url?, parentId?, children? }`
- Folders render as clickable rows with chevron. Bookmarks bar (`id="1"`) starts expanded; all others collapsed.
- `store.bookmarkOrder` (`Record<string, string[]>`) — custom sort per folder. Merge logic:
  ```ts
  function getOrderedChildren(folder: BNode, order: Record<string, string[]>): BNode[] {
    const children = folder.children ?? [];
    const stored = order[folder.id] ?? [];
    if (stored.length === 0) return children; // native Chrome order
    const map = new Map(children.map(c => [c.id, c]));
    const ordered = stored.flatMap(id => map.has(id) ? [map.get(id)!] : []);
    const remaining = children.filter(c => !stored.includes(c.id));
    return [...ordered, ...remaining]; // stored order first, new bookmarks at end
  }
  ```
- **Drag-to-reorder:** HTML5 drag API (no library). `draggable` on bookmark rows. `dragOver` computes insert position (above/below midpoint). Drop indicator: `height: 2px; background: #6366f1`. On drop: save new order to `store.bookmarkOrder`.
- **Search:** Fuse.js instance built from flattened leaf nodes. Keys: `title` (weight 0.6) + `url` (weight 0.4), threshold 0.4. Search mode shows flat list, no drag handles.
- **Favicons:** `https://www.google.com/s2/favicons?sz=14&domain_url=${encodeURIComponent(url)}`. Error → `<Globe size={12} />` (lucide)
- **Live updates:** `chrome.bookmarks.onCreated/onRemoved/onChanged/onMoved` all call `reload()` which re-calls `getTree()`

### Recently Closed

`components/RecentlyClosed.tsx` — a separate component file (not inline in newtab App). Bottom-left. `chrome.sessions.getRecentlyClosed({ maxResults: 8 })`. Collapsed by default (`open: false`). Returns `null` (renders nothing) if there are no recently closed sessions. Click the collapsed label to expand. Click any entry to restore. Fixed position, `pointer-events: auto` within pointer-events-none bottom row wrapper.

**Pill UI when expanded:** Each recently-closed entry renders as a small pill button: favicon `<img>` (16px, fallback `https://www.google.com/s2/favicons?domain=${hostname}&sz=16`) + truncated title (`max-width: 120px`, overflow ellipsis). Clicking a pill calls `chrome.sessions.restore(session.lastModified)`.

### Weather Card

`components/WeatherCard.tsx`, bottom-right. See §5 for full weather system.

---

## 5. Weather System (deep dive)

### Data source: Open-Meteo

**No API key required.** Free, open, privacy-respecting.

API endpoint called by `fetchWeather(lat, lon)` in `lib/weather.ts`:
```
https://api.open-meteo.com/v1/forecast
  ?latitude={lat}
  &longitude={lon}
  &current=temperature_2m,apparent_temperature,weather_code,wind_speed_10m,precipitation,is_day
  &daily=temperature_2m_max,temperature_2m_min,precipitation_probability_max
  &timezone=auto
```

**IMPORTANT: Weather fetch and caching happen in `lib/weather.ts`, called directly from `components/WeatherCard.tsx` — NOT routed through the background service worker.** The `WEATHER_GET` background handler exists but is a simpler version; `WeatherCard` uses `getCachedWeather` and `forceRefreshWeather` directly.

Returned data shapes:
```ts
interface CurrentWeather {
  temperature_2m: number;           // actual temp in Celsius
  apparent_temperature: number;     // feels-like in Celsius
  weather_code: number;             // WMO code (see WMO_MAP)
  wind_speed_10m: number;           // km/h
  precipitation: number;            // mm
  is_day: 0 | 1;                   // 1 = daytime, 0 = nighttime
}
interface DailyWeather {
  temperature_2m_max: number[];     // index 0 = today
  temperature_2m_min: number[];
  precipitation_probability_max: number[];
}
interface WeatherData {
  current: CurrentWeather;
  daily: DailyWeather;
  placeName?: string;
}
```

### Location acquisition

**All location logic runs inside `WeatherCard` component** — not the background SW.

1. User clicks "Enable weather" button → `handleEnable()` in `WeatherCard`
2. `navigator.geolocation.getCurrentPosition()` with 10s timeout
3. On success: calls BigDataCloud reverse-geocode **directly from the component**:
   `https://api.bigdatacloud.net/data/reverse-geocode-client?latitude={lat}&longitude={lon}&localityLanguage=en`
4. Response: use `json.city` if present, else `json.locality`; format as `"City, CountryCode"` → store as `settings.weather.place`
5. Save `lat`, `lon`, `place` to `store.settings.weather`; call `loadWeather(lat, lon)`
6. On geolocation failure: switch to `'city-search'` state — shows text input
7. City search: `geocodeCity(query)` in `lib/weather.ts` calls `geocoding-api.open-meteo.com/v1/search?name={city}&count=5` → returns array `[{ name, latitude, longitude, country }]` → user picks one → save lat/lon/place → `loadWeather`

### WeatherCard state machine

The component uses a typed state union — one of five phases:
```ts
type State =
  | { phase: 'idle' }         // no location set yet — shows "Enable weather" button
  | { phase: 'requesting' }   // waiting for GPS permission
  | { phase: 'city-search' }  // GPS failed or user clicked location — shows city input + results
  | { phase: 'loaded'; data: WeatherData; stale: boolean }
  | { phase: 'error'; message: string }
```

### Caching

`getCachedWeather(lat, lon)` in `lib/weather.ts`:
- `WEATHER_CACHE_TTL = 30 * 60 * 1000` (30 minutes)
- Checks `store.weatherCache` — if fresh, returns `{ data, stale: false }`
- If stale: calls `fetchWeather(lat, lon)`, updates cache, returns `{ data, stale: false }`
- If fetch fails and cache exists: returns `{ data, stale: true }` — WeatherCard shows `WifiOff` icon

`forceRefreshWeather(lat, lon)` — bypasses TTL check, always fetches, falls back to stale cache on error.

### WMO code → icon mapping

`lib/weather-pure.ts` exports flat `WMO_MAP: Record<number, WmoEntry>` where `WmoEntry = { label: string; iconName: string }`. **No day/night variants in WMO_MAP** — day/night only affects wallpaper scene selection, not the icon map.

```ts
// Complete WMO_MAP (exact values used in code):
0  → { label: 'Clear sky',                    iconName: 'Sun' }
1  → { label: 'Mainly clear',                 iconName: 'Sun' }
2  → { label: 'Partly cloudy',                iconName: 'CloudSun' }
3  → { label: 'Overcast',                     iconName: 'Cloud' }
45 → { label: 'Foggy',                        iconName: 'CloudFog' }
48 → { label: 'Icy fog',                      iconName: 'CloudFog' }
51 → { label: 'Light drizzle',                iconName: 'CloudDrizzle' }
53 → { label: 'Moderate drizzle',             iconName: 'CloudDrizzle' }
55 → { label: 'Dense drizzle',                iconName: 'CloudDrizzle' }
56 → { label: 'Freezing drizzle',             iconName: 'CloudSnow' }   // NOT CloudDrizzle
57 → { label: 'Heavy freezing drizzle',       iconName: 'CloudSnow' }   // NOT CloudDrizzle
61 → { label: 'Light rain',                   iconName: 'CloudRain' }
63 → { label: 'Moderate rain',                iconName: 'CloudRain' }
65 → { label: 'Heavy rain',                   iconName: 'CloudRain' }
66 → { label: 'Freezing rain',                iconName: 'CloudSnow' }   // NOT CloudRain
67 → { label: 'Heavy freezing rain',          iconName: 'CloudSnow' }   // NOT CloudRain
71 → { label: 'Light snow',                   iconName: 'Snowflake' }
73 → { label: 'Moderate snow',                iconName: 'Snowflake' }
75 → { label: 'Heavy snow',                   iconName: 'Snowflake' }
77 → { label: 'Snow grains',                  iconName: 'Snowflake' }
80 → { label: 'Light showers',                iconName: 'CloudRain' }
81 → { label: 'Moderate showers',             iconName: 'CloudRain' }
82 → { label: 'Violent showers',              iconName: 'CloudRain' }
85 → { label: 'Snow showers',                 iconName: 'Snowflake' }
86 → { label: 'Heavy snow showers',           iconName: 'Snowflake' }
95 → { label: 'Thunderstorm',                 iconName: 'CloudLightning' }
96 → { label: 'Thunderstorm with hail',       iconName: 'CloudLightning' }
99 → { label: 'Thunderstorm with heavy hail', iconName: 'CloudLightning' }
```

`getWmoEntry(code: number): WmoEntry` — takes ONE argument (no `isDay`). Returns `WMO_MAP[code] ?? { label: 'Unknown', iconName: 'Cloud' }`.

Lucide icons used: `Sun, CloudSun, Cloud, CloudFog, CloudDrizzle, CloudRain, CloudSnow, CloudLightning, Snowflake` — all imported in `WeatherCard.tsx` and mapped by name string.

### Rule-based weather advice

`adviceFor(current: CurrentWeather, daily: DailyWeather): string` in `lib/weather-pure.ts`. Takes **two separate args** (not a single WeatherData object). First-match rules, exact strings used in code:

1. `weather_code` in `{95,96,99}` → `"Thunderstorms around - best to stay in."`
2. `weather_code` in `{71,73,75,77,85,86}` → `"Snowy out there - bundle up and watch your step."`
3. `weather_code` in rain codes AND `apparent_temperature < 15` → `"Cold and rainy - grab a jacket and an umbrella."`
4. `weather_code` in rain codes → `"Rain's likely - take an umbrella."`
5. `apparent_temperature < 5` → `"Seriously cold - heavy coat weather."`
6. `apparent_temperature < 15` → `"A bit chilly - a light jacket will do."`
7. `apparent_temperature > 35` → `"Scorching - stay hydrated and keep to the shade."`
8. `apparent_temperature > 28` → `"Hot one today - dress light and drink water."`
9. `wind_speed_10m > 35` → `"Pretty windy - hold onto your hat."`
10. `precipitation_probability_max[0] > 60` → `"Dry now, but rain's coming later - carry an umbrella."`
11. Default → `"Nice and mild - enjoy it."`

Rain codes set: `{51,53,55,56,57,61,63,65,66,67,80,81,82}`

### Temperature display

`celsiusToFahrenheit(c): number` returns `Math.round(c * 9/5 + 32)`. `formatTemp(celsius, unit)` returns e.g. `"22°C"` or `"72°F"`. WeatherCard shows a unit toggle button — clicking it updates `settings.weather.unit` in storage, no re-fetch needed.

---

## 6. Wallpaper System (deep dive)

### Modes

`WallpaperMode = 'fixed' | 'custom' | 'weather'` (stored in `settings.wallpaper.mode`)

### Fixed presets

11 CSS gradient presets defined as `WALLPAPER_PRESETS` array in `components/Wallpaper.tsx`. Each entry: `{ id, label, gradient }`. These are pure CSS `linear-gradient` strings — no image files are needed or used for fixed presets. Exact values (copy verbatim):

```ts
export const WALLPAPER_PRESETS: WallpaperPreset[] = [
  { id: 'starfield', label: 'Starfield', gradient: '#000000' },
  { id: 'aurora',    label: 'Aurora',    gradient: 'linear-gradient(135deg, #0f0c29, #302b63, #24243e)' },
  { id: 'sunset',    label: 'Sunset',    gradient: 'linear-gradient(135deg, #f093fb, #f5576c, #fda085)' },
  { id: 'ocean',     label: 'Ocean',     gradient: 'linear-gradient(135deg, #667eea, #764ba2)' },
  { id: 'forest',    label: 'Forest',    gradient: 'linear-gradient(135deg, #134e5e, #71b280)' },
  { id: 'midnight',  label: 'Midnight',  gradient: 'linear-gradient(135deg, #0f2027, #203a43, #2c5364)' },
  { id: 'peach',     label: 'Peach',     gradient: 'linear-gradient(135deg, #ffecd2, #fcb69f)' },
  { id: 'fire',      label: 'Fire',      gradient: 'linear-gradient(135deg, #f12711, #f5af19)' },
  { id: 'lavender',  label: 'Lavender',  gradient: 'linear-gradient(135deg, #a18cd1, #fbc2eb)' },
  { id: 'slate',     label: 'Slate',     gradient: 'linear-gradient(135deg, #1e3c72, #2a5298)' },
  { id: 'emerald',   label: 'Emerald',   gradient: 'linear-gradient(135deg, #11998e, #38ef7d)' },
];
```

`starfield` preset renders as solid `#000000` background with the animated canvas starfield overlay (not a gradient). The `gradient` field is applied as the `html` element's `background` CSS property.

The `public/wallpapers/` folder contains 10 placeholder PNG files (w1.png–w10.png) that are NOT the fixed presets and are NOT referenced by the wallpaper preset system.

### Custom upload (IndexedDB via `idb`)

`lib/wallpaper.ts` — functions:
- `saveCustomWallpaper(id: string, blob: Blob): Promise<void>` — caller provides UUID and blob; stores blob in IndexedDB
- `getCustomWallpaper(id: string): Promise<Blob | undefined>` — returns the raw Blob or undefined if not found
- `deleteCustomWallpaper(id: string): Promise<void>`
- `listCustomWallpapers(): Promise<string[]>` — returns array of stored IDs only
- `validateWallpaperFile(file: File): string | null` — returns error string or null if valid. Images (JPEG/PNG/WebP) max 8MB. Videos (MP4/WebM) max 50MB. Unsupported type returns error string.
- `isVideoType(mimeType: string): boolean` — takes a MIME type STRING, not a File. Returns `mimeType === 'video/mp4' || mimeType === 'video/webm'`. Called as `isVideoType(blob.type)` in Wallpaper.tsx.

**File limits:** Images (JPG/PNG/WebP) max 8MB. Videos (MP4/WebM) max 50MB.

**Video playback:** `<video autoPlay loop muted playsInline>` fullscreen. Images: CSS `background-image: url(...)`, `background-size: cover`.

### Weather animated scenes

**This is the most critical section for getting weather mode correct. Read every line.**

`components/Wallpaper.tsx` contains the `getWeatherScene(code, isDay)` function. This function is the ONLY bridge between WMO weather codes and visual backgrounds. Get this wrong and sunny days show rain, etc.

#### `getWeatherScene` — exact implementation (copy verbatim)

```ts
type WeatherScene = 'clear-day' | 'clear-night' | 'cloudy-day' | 'cloudy-night' | 'rain' | 'drizzle-day' | 'drizzle-night' | 'snow' | 'thunder' | 'fog-day' | 'fog-night';

function getWeatherScene(code: number, isDay: boolean): WeatherScene {
  if ([95, 96, 99].includes(code)) return 'thunder';
  if ([71, 73, 75, 77, 85, 86, 56, 57, 66, 67].includes(code)) return 'snow';
  if ([61, 63, 65, 80, 81, 82].includes(code)) return 'rain';
  if ([51, 53, 55].includes(code)) return isDay ? 'drizzle-day' : 'drizzle-night';
  if ([45, 48].includes(code)) return isDay ? 'fog-day' : 'fog-night';
  if ([2, 3].includes(code)) return isDay ? 'cloudy-day' : 'cloudy-night';
  return isDay ? 'clear-day' : 'clear-night';  // codes 0,1 and any unknown
}
```

**CRITICAL correctness rules in `getWeatherScene`:**
- Codes 56, 57 (freezing drizzle) → **`'snow'`**, NOT `'drizzle-*'` (freezing = ice, looks like snow)
- Codes 66, 67 (freezing rain) → **`'snow'`**, NOT `'rain'`
- Codes 80, 81, 82 (rain showers) → **`'rain'`**, same scene as regular rain
- `isDay` is `data.current.is_day !== 0` — Open-Meteo returns `0` or `1`, coerce to boolean
- `RainBackground` takes a `heavy` prop: `heavy={false}` for `'rain'` scene (thunder scene renders its own `<RainBackground heavy />`)
- **Codes 0 and 1 are clear sky** — both → `clear-day` or `clear-night`. An agent MUST NOT map them to rain/clouds.

#### How `Wallpaper.tsx` reads weather data

```ts
// Wallpaper component reads from store.weatherCache (NOT store.weather — that key doesn't exist)
useEffect(() => {
  if (settings?.wallpaper.mode !== 'weather') return;
  store.weatherCache.getValue().then((cache) => {
    if (cache?.data) {
      const data = cache.data as WeatherData;
      setWeatherCode(data.current?.weather_code ?? 0);
      setIsDay(data.current?.is_day !== 0);  // is_day is 0|1, coerce to boolean
    }
  });
  const unwatch = store.weatherCache.watch((cache) => {
    if (cache?.data) {
      const data = cache.data as WeatherData;
      setWeatherCode(data.current?.weather_code ?? 0);
      setIsDay(data.current?.is_day !== 0);
    }
  });
  return () => unwatch();
}, [settings?.wallpaper.mode]);
```

The `Wallpaper` component has two separate state vars: `weatherCode: number | null` and `isDay: boolean`. Default `isDay = true`. If no weather cache exists, `weatherCode` stays `null` and `<WeatherBackground code={0} isDay={true} />` renders (clear-day scene).

#### `WeatherBackground` — renders the correct scene

```ts
function WeatherBackground({ code, isDay }: { code: number; isDay: boolean }) {
  const scene = getWeatherScene(code, isDay);
  const isDarkScene = ['clear-night', 'cloudy-night', 'drizzle-night', 'fog-night', 'rain', 'thunder'].includes(scene);
  return (
    <div className="absolute inset-0 overflow-hidden" style={{ background: SCENE_BACKGROUNDS[scene] }}>
      {scene === 'rain'                                       && <RainBackground heavy={false} />}
      {scene === 'thunder'                                    && <ThunderBackground />}
      {(scene === 'drizzle-day' || scene === 'drizzle-night') && <DrizzleBackground />}
      {scene === 'snow'                                       && <SnowBackground />}
      {(scene === 'cloudy-day' || scene === 'cloudy-night')   && <CloudyBackground dark={scene === 'cloudy-night'} />}
      {(scene === 'fog-day' || scene === 'fog-night')         && <CloudyBackground dark={scene === 'fog-night'} />}
      {(scene === 'fog-day' || scene === 'fog-night')         && <FogBackground dark={scene === 'fog-night'} />}
      {scene === 'clear-day'                                  && <ClearDayBackground />}
      {scene === 'clear-night'                                && <ClearNightBackground />}
      {!isDarkScene && (
        <div style={{ position:'absolute',inset:0,background:'radial-gradient(ellipse at 50% 50%, transparent 40%, rgba(0,0,0,0.15) 100%)',pointerEvents:'none' }} />
      )}
    </div>
  );
}
```

#### `SCENE_BACKGROUNDS` — exact gradient strings (copy verbatim)

```ts
const SCENE_BACKGROUNDS: Record<WeatherScene, string> = {
  'clear-day':    'linear-gradient(180deg, #0a3d6b 0%, #1a6fad 20%, #4fa3d1 50%, #f5c97a 80%, #f4845f 100%)',
  'clear-night':  'linear-gradient(180deg, #000005 0%, #06091a 40%, #0d1433 70%, #1a1040 100%)',
  'cloudy-day':   'linear-gradient(180deg, #2c3e50 0%, #485563 30%, #7f8c8d 65%, #b8c6cb 100%)',
  'cloudy-night': 'linear-gradient(180deg, #050810 0%, #0f1520 35%, #1c2535 65%, #2a3545 100%)',
  'rain':         'linear-gradient(180deg, #0a0e18 0%, #141d2e 25%, #1e2d44 55%, #2e3f55 80%, #3a4f63 100%)',
  'drizzle-day':  'linear-gradient(180deg, #1e2a3a 0%, #2d3f52 30%, #4a5f72 60%, #6b7f8f 100%)',
  'drizzle-night':'linear-gradient(180deg, #060a12 0%, #0e1520 35%, #1a2535 65%, #253040 100%)',
  'snow':         'linear-gradient(180deg, #c5d5e8 0%, #d8e4f0 30%, #e8eff7 60%, #f4f8fc 85%, #ffffff 100%)',
  'thunder':      'linear-gradient(180deg, #030508 0%, #0a0f1a 25%, #111926 50%, #1a2535 75%, #0f1e30 100%)',
  'fog-day':      'linear-gradient(180deg, #8a9bb0 0%, #a8b8c8 30%, #c2d0da 60%, #d8e4ec 85%, #e8f0f5 100%)',
  'fog-night':    'linear-gradient(180deg, #0a0d15 0%, #141c28 30%, #1e2a3a 60%, #2a3848 100%)',
};
```

#### Particle systems — exact implementation details

**Stars (clear-night):** `STATIC_STARS` is a module-level constant (computed once, not in a hook). 220 stars. Each star: `{ x: random*100, y: random*100, r: random*1.4+0.2, opacity: random*0.7+0.2, twinkle: r>1.0 && random>0.5, color: from STAR_COLORS }`. Color pool: `['#ffffff','#fff8f0','#f0f4ff','#ffe8d0','#d0e8ff']`. Rendered as SVG `<circle>` elements. Glow: `STATIC_STARS.filter(s => s.r > 1.3).slice(0, 8)` — only 8 brightest stars (r > 1.3) get a second circle with `r*2.5` and `opacity=0.08`. Twinkle: `sk-twinkle` keyframe fades `opacity` to 30% at 50%. Shooting stars: `ShootingStars` component renders one `<rect>` at a time, launched from a random screen edge every 1.2–4.2s.

**Rain (`RainBackground`):** `heavy` prop controls drop count (`heavy ? 180 : 90`). 3 depth layers:
```ts
const layerProps = [
  { width: 1,   blur: '0.5px', scale: 0.7 },  // layer 0: far
  { width: 1.5, blur: '0px',   scale: 1.0 },  // layer 1: mid
  { width: 2,   blur: '0px',   scale: 1.3 },  // layer 2: near
];
```
Each drop: `{ id, x: random*110-5, delay: random*2, duration: random*0.3+(heavy?0.35:0.55), height: random*20+(heavy?16:10), opacity: random*0.45+0.2, layer: floor(random*3) }`. Three keyframes `sk-rain-0/1/2` with 8vw/12vw/16vw horizontal drift. Drop background: `linear-gradient(to bottom, transparent, rgba(180,220,255,opacity*layer_factor), rgba(200,230,255,opacity))`. Amber wet-glow at bottom: `height: 30%, linear-gradient(to top, rgba(100,160,220,0.08), transparent)`.

**Drizzle (`DrizzleBackground`):** 55 drops, 2 layers, slower (duration 1.4–2.4s). Single `sk-drizzle` keyframe with only 4vw horizontal drift. Background overlay: `rgba(80,110,140,0.15)`.

**Lightning (`ThunderBackground`):** Renders `<RainBackground heavy />` plus dark cloud overlay plus flash. `doFlash()` randomly picks bolt X (20–80% screen width), Y (5–20% screen height). Double-flash: `active=true` → 80ms → `active=false` → 150ms → `active=true` → 110ms → `active=false`. Next flash: 2.5–7.5s later. Two `LightningBolt` elements (second one offset by ±20px). `LightningBolt`: SVG `<polyline>`, 6–10 segments, each segment: random X jitter ±30px, downward Y step 80–120px. `feGaussianBlur stdDeviation="3"` glow filter.

**Snow (`SnowBackground`):** 110 flakes. Each: `{ id, x: random*105, size: random*5+1.5, delay: random*8, duration: random*6+5, drift: (random-0.5)*80, opacity: random*0.6+0.3 }`. `sk-snow` keyframe: `translateY(-10px)` → `translateY(105vh) translateX(var(--drift)) rotate(360deg)`. CSS vars: `--drift` and `--flake-op`. Flakes with `size > 4` get `box-shadow: 0 0 3px rgba(255,255,255,0.5)`. Flakes with `size < 2.5` get `filter: blur(0.5px)`. Ground accumulation: 12% height glow at bottom, `filter: blur(4px)`.

**Fog (`FogBackground`):** 6 bands defined as:
```ts
[
  { id:0, top:8,  height:120, speed:14, delay:0,   opacity: dark?0.18:0.30 },
  { id:1, top:24, height:100, speed:20, delay:-5,  opacity: dark?0.14:0.25 },
  { id:2, top:40, height:140, speed:11, delay:-9,  opacity: dark?0.20:0.35 },
  { id:3, top:58, height:90,  speed:17, delay:-3,  opacity: dark?0.16:0.28 },
  { id:4, top:72, height:160, speed:24, delay:-14, opacity: dark?0.22:0.38 },
  { id:5, top:88, height:80,  speed:9,  delay:-7,  opacity: dark?0.12:0.20 },
]
```
Even-indexed bands → `sk-fog-l` (−8%→+8%), odd → `sk-fog-r` (+5%→−5%). Bands extend −15% to +115% width to prevent edge gaps. Fog color: dark mode `130,150,190`, light mode `255,255,255`. Dense ground fog: 25% height, `filter: blur(20px)`.

**Sun (`ClearDayBackground`):** Sun disk: 80×80px `div`, `position: absolute; top: 8%; left: 50%; transform: translateX(-50%)`. `border-radius: 50%`. Gradient: `radial-gradient(circle, rgba(255,240,160,1) 0%, rgba(255,210,80,0.9) 50%, rgba(255,170,40,0.6) 100%)`. Box shadow: `0 0 60px rgba(255,210,80,0.5), 0 0 120px rgba(255,180,40,0.25)`. `sk-sunpulse` keyframe: scale 1→1.08, opacity 0.6→0.85, 6s infinite. 12 ray `div`s, each `width:2px, height:55vh`, rotated `i*30deg`, `sk-sunray` keyframe (opacity 0.05→0.12). Atmospheric glow: radial-gradient yellow/orange blur, 30px filter.

**Clouds (`CloudShape` + `CloudyBackground`):** `CloudShape` SVG renders 7 ellipses (5 base in 2 rows + 2 side highlights + 1 inner shadow for depth). Day clouds: `rgba(255,255,255,...)`. Storm/night: `rgba(60,70,90,...)`. 6 cloud layers in `CloudyBackground`, each animated by `sk-cloud-{0..5}` keyframes translating from `−280..−560px` to `+115vw`. Fog scenes also render `<CloudyBackground>` underneath `<FogBackground>`.

### Layering rule

`body` and `#root` must have `background: transparent`. Only `html` gets a solid fallback background (hides Chrome's NTP grey footer). Wallpaper `div`: `position: fixed; inset: 0; z-index: -10`.

---

## 7. AI Routing Pattern

Every upgradeable feature uses `routeFeature()` from `lib/router.ts`. This is the ONLY place that checks `aiMode` and `groqKey`.

```ts
// lib/router.ts
export async function routeFeature<T>(
  simpleFn: () => Promise<T>,
  aiFn: () => Promise<T>,
  showToast?: (msg: string) => void,
): Promise<T> {
  const settings = await store.settings.getValue();
  const key = await store.groqKey.getValue();
  if (!settings.aiMode || !key) return simpleFn();
  try {
    return await aiFn();
  } catch (e) {
    showToast?.('AI unavailable — used simple mode.');
    return simpleFn();
  }
}
```

### Groq client (`lib/groq.ts`)

```ts
// Return type — CRITICAL: json mode returns obj, text mode returns text
type GroqResult<T = string> =
  | { ok: true; text: string }        // text mode (json: false or omitted)
  | { ok: true; obj: T }              // json mode (json: true)
  | { ok: false; error: GroqError }

interface CallGroqOptions {
  task: string;
  messages: Array<{ role: 'system' | 'user' | 'assistant'; content: string }>;
  model?: ModelKey;        // defaults to 'quality'
  json?: boolean;          // if true, appends JSON-forcing user message and sends response_format
  maxTokens?: number;
}

// Calling pattern:
const result = await callGroq<{ tasks: string[] }>({ task: 'split', model: 'fast', json: true, messages: [...] });
if (result.ok) {
  const tasks = result.obj?.tasks ?? [];  // json mode: result.obj
}
const result2 = await callGroq<string>({ task: 'explain', model: 'quality', messages: [...] });
if (result2.ok) {
  const text = result2.text;  // text mode: result.text
}

// Models
MODELS = {
  quality: 'llama-3.3-70b-versatile',  // explain, ask-across-tabs, ask-reduce
  fast:    'llama-3.1-8b-instant',      // jargon, split, tag, group, summarize, ask-map
}
type ModelKey = 'quality' | 'fast';

// Error codes (GroqErrorCode)
'AI_OFF'     → "This needs AI Mode — turn it on in Settings."
'NO_KEY'     → "Add your Groq key in Settings to use this."
'BAD_KEY'    → "Your Groq key was rejected — re-check it in Settings."
'RATE_LIMIT' → "Groq's free limit hit — try again in a minute."
'NETWORK'    → "Couldn't reach the AI — check your connection."
'TIMEOUT'    → "Couldn't reach the AI — check your connection." (20s AbortController timeout)
'BAD_JSON'   → "AI returned invalid data — try again."
'SERVER'     → "AI service error — try again."

// Retry policy (one retry only, capped):
RATE_LIMIT (429): wait min(retryAfter * 1000, 5000)ms then retry once
SERVER (5xx):     wait 2000ms then retry once
All others:       no retry — fail immediately

// JSON mode (json: true):
// Appends { role: 'user', content: 'Respond with ONLY valid JSON, no prose, no markdown fences.' }
// Sends response_format: { type: 'json_object' } to Groq API
// Strips ```json ... ``` fences from response before JSON.parse
// temperature: 0.3 hardcoded for all calls

// testGroqKey(key: string): Promise<boolean>
// Hits GET https://api.groq.com/openai/v1/models with 8s timeout
// Returns true if 200, false otherwise
```

`lib/router.ts` — `routeFeature` checks BOTH `settings.aiMode` AND `key` before routing to AI. Toast message on AI fallback: `"AI unavailable - used simple mode."` (exact string).

All prompt templates live in `lib/prompts.ts` only — never inline in handlers. Prompt objects have `.system` string and `.user(...)` function.

---

## 8. Floating Side Assistant (content.ts)

Injected via `content.ts` on all pages (`<all_urls>`). Entire UI inside a **shadow DOM** — mandatory for CSS isolation from page styles.

```ts
const host = document.createElement('div');
host.style.cssText = 'position:fixed;top:0;left:0;width:0;height:0;z-index:2147483646;pointer-events:none';
document.documentElement.appendChild(host);
const shadow = host.attachShadow({ mode: 'open' });
```

**Why shadow DOM:** Page CSS resets and `overflow:hidden` on body break elements appended directly to the DOM on many sites. `e.composedPath().includes(host)` for outside-click detection — `contains()` does not work with shadow DOM.

**Tab (collapsed):** 20×52px pill peeks from screen edge. Shows `‹` or `›`. Blue gradient background.

**Panel (expanded):** 182px wide. 6 action buttons. Auto-collapses after 4000ms inactivity (`AUTO_COLLAPSE_MS = 4000`). Hover resets timer.

**Drag:** User drags via mousedown on tab. Ghost pill follows cursor. On mouseup, snaps to nearest edge (left or right). Y position and edge saved to `localStorage` (not chrome.storage — intentionally ephemeral per-site).

**6 actions (in order):**
1. Read Later (🔖) → `READ_LATER_SAVE`
2. Reading Mode (📖) → `OPEN_READER`
3. Bookmark (⭐) → `BOOKMARK_PAGE` (checks duplicates first)
4. Group Tabs (🗂️) → `TABS_GROUP`
5. Dedupe Tabs (🧹) → `TABS_DEDUPE`
6. Screenshot (📸) → `SCREENSHOT`

**Clipboard and emoji pickers do not exist.** They were removed. Do not add them.

**Explain Selection:** Select 2–1200 chars → "Explain ✨" button appears near selection (positioned via `getBoundingClientRect`). This is triggered by text selection, NOT a panel button. AI required. Card dismisses on outside click or Esc.

**Alt+Hover Jargon:** Hold Alt, hover a word 600ms → one-line AI definition tooltip. This is triggered by Alt+hover, NOT a panel button. Cached in `store.jargonCache`. LRU 500 entries, 30-day TTL.

**CRITICAL — COMMON_WORDS filter:** Before sending any word to the AI jargon lookup, check it against a hardcoded `COMMON_WORDS` Set in `content.ts`. If the word is in the set, skip it silently (no tooltip). This prevents pointless lookups for words like "the", "be", "to", "of", etc. The set contains ~120 common English words defined at the top of `content.ts`. Example entries: `'the','be','to','of','and','a','in','that','have','it','for','not','on','with','he','as','you','do'` (and ~100 more). An LLM rebuilding this should include a representative set of top-200 English words.

---

## 9. Focus Mode + Site Blocking

### How blocking works

`applyFocusRules()` in `background.ts`:
1. Reads `store.focusModeOn` and `store.blocklist`
2. Clears ALL existing dynamic DNR rules
3. If `focusOn && blocklist.length > 0`: creates one rule per domain:
   ```ts
   { urlFilter: `||${domain}^`, resourceTypes: ['main_frame'],
     action: { type: 'redirect', redirect: { url: `${blockedBase}?domain=${domain}` } } }
   ```
4. Rule IDs are deterministic: `domainHash(domain)` = `abs(hash % 4000) + 1`

**`applyFocusRules()` also redirects currently-open tabs.** After installing DNR rules, it queries `chrome.tabs.query({ windowType: 'normal' })` and for each open tab whose hostname matches a blocked domain, calls `chrome.tabs.update(tab.id, { url: blockedUrl })`. This means enabling focus mode immediately redirects any already-open blocked tabs — not just future navigations.

**`lastTabUrl` tracking:** `chrome.tabs.onUpdated` stores `changeInfo.url` in a per-tab `Map<number, string>`. It stores `changeInfo.url` (the destination URL) rather than `tab.url` (which may already be `blocked.html` by event fire time after a DNR redirect). URLs starting with `blocked.html` are excluded. `GET_LAST_URL` returns this for the active tab — the blocked page uses it as `returnUrl`.

**Blocked page (`entrypoints/blocked/App.tsx`) displays:**
- Today's focus text pulled from `store.focus` (or an inline focus input if no focus is set — saves on blur/Enter to `store.focus`)
- Task progress count: `done / total` fetched from `store.tasks`
- `returnUrl` is fetched via `sendMsg({ type: 'GET_LAST_URL' })` on mount, falls back to `chrome.runtime.getURL('newtab.html')`
- "Take a 5-min pass" button → immediately renders as static "Pass active" div (not a button) after click; after `await sendMsg(FOCUS_PASS)` resolves, `window.location.href = returnUrl`
- "Turn off Focus Mode" button → `store.focusModeOn.setValue(false)` then `sendMsg({ type: 'FOCUS_APPLY' })` then `window.location.href = returnUrl`

**"Take a 5-min pass" flow:**
1. User clicks → button shows "Pass active" state immediately
2. `sendMsg({ type: 'FOCUS_PASS', payload: { domain, returnUrl: destination } })`
3. Background: removes that domain's DNR rule, sets `passExpiry`, creates `chrome.alarms` entry for 5min re-arm
4. After `await sendMsg(...)` resolves (DNR rule confirmed removed): `window.location.href = destination`
5. Navigate from the page — do NOT rely on background to navigate (race condition)

**Focus pass countdown bar (content script):** On every page load, content script sends `GET_PASS_STATE` to background. If `res.data.active === true`, content script injects a fixed bar at the bottom of the page. The bar:
- Position: `fixed; bottom: 0; left: 0; right: 0; z-index: 2147483645`
- Background: `rgba(15,15,20,0.92)`, white text, `font-family: system-ui`
- Left label: `"Focus pass active"`
- Right label: MM:SS countdown in monospace, color `#60a5fa`, updates every 1s via `setInterval`
- Progress track: 3px bar below the text row, `background: rgba(255,255,255,0.1)`, fill `#2563eb` animates `width` from 0→100% as time elapses, `transition: width 1s linear`
- `TOTAL = 5 * 60 * 1000` ms. Width = `((TOTAL - remaining) / TOTAL) * 100 + '%'`
- When `remaining <= 0`: bar removes itself, clears interval
- `GET_PASS_STATE` response shape: `{ active: boolean; expiresAt: number }` — `expiresAt` is a Unix timestamp in ms

**Toggle from new tab Focus button:**
```ts
await store.focusModeOn.setValue(on);
sendMsg({ type: 'FOCUS_APPLY' }); // must call this to update DNR rules
```

---

## 10. Reading Mode

**Flow (background → content script → storage slot → reader page):**
1. User clicks "Reading Mode" in floating panel → `sendMsg({ type: 'OPEN_READER' })`
2. `OPEN_READER` handler in `background.ts`: queries the active tab, sends `{ type: 'EXTRACT_ARTICLE' }` via `chrome.tabs.sendMessage` to the content script
3. Content script `EXTRACT_ARTICLE` handler: runs `new Readability(document.cloneNode(true)).parse()` (from `@mozilla/readability`), returns `{ ok: true, data: { title, content, byline, length } }`
4. If Readability returns null or `content.length < 500`: returns `{ ok: false, error: "This page can't be simplified." }` — background surfaces this as an error toast in the floating panel
5. Background stores result: `chrome.storage.local.set({ ['reader-slot-' + slot]: result.data })` where `slot = Date.now() % 100`
6. Background opens reader page: `chrome.tabs.create({ url: chrome.runtime.getURL('reader.html?slot=' + slot) })`
7. Reader page reads `slot` from `URLSearchParams`, calls `chrome.storage.local.get('reader-slot-' + slot)`, renders the article

**Reader UI** (`entrypoints/reader/App.tsx`): single-column article layout, serif toggle (saved to `localStorage`), font-size slider 14–28px (saved to `localStorage`), reading time at 220 WPM, site name + title + byline header, link to original URL.

**`EXTRACT_TEXT`** (separate message — for AskTabs): content script returns `document.body.innerText.slice(0, maxChars)`. NOT the same as `EXTRACT_ARTICLE`.

---

## 11. Popup (entrypoints/popup/)

Five-tab nav: **Tabs | Bookmarks | Ask | Focus | Settings**

**Context menus:** Background registers two right-click context menus inside `chrome.runtime.onInstalled.addListener` (NOT on every SW startup — `onInstalled` fires only once on install/update):
- `{ id: 'save-read-later', title: 'Save to Read Later', contexts: ['page'] }`
- `{ id: 'open-reader', title: 'Open in Reading Mode', contexts: ['page'] }`

`chrome.contextMenus.onClicked` handler:
- `save-read-later`: sends `{ type: 'GET_EXCERPT' }` to content script to get first ~40 words. If AI Mode is on, also sends `{ type: 'EXTRACT_TEXT', maxChars: 6000 }` and runs `AI_SUMMARIZE` to replace the excerpt. Saves with `source: settings.aiMode ? 'ai' : 'simple'`.
- `open-reader`: sends `EXTRACT_ARTICLE` to content script, stores result in `reader-slot-N`, opens `reader.html`.

**Popup dimensions:** `minWidth: 340, maxWidth: 400, maxHeight: 580` (set on `body` or root element). Toast: `position: fixed; bottom: 12px`, auto-hides after 3000ms.

**Default session name:** `"Session - " + dayjs().format('MMM D, h:mm A')` (e.g. "Session - Jul 4, 3:45 PM").

**Tabs tab:**
- `TabSearch` component: Fuse.js over all tabs, `title` (0.7) + `url` (0.3)
- "Group tabs" → `TABS_GROUP` message
- "Close duplicates" → first calls `findDuplicateTabs()` locally to get a preview list of duplicate URLs, shows the list in a modal before confirming; on confirm sends `TABS_DEDUPE` which closes them. `TABS_DEDUPE` handler returns `{ closed: number }`.
- "Save session" → `SESSION_SAVE`; restore → `SESSION_RESTORE` (opens a new Chrome window with all saved tabs — NOT in current window)
- Tab count chip in nav

**`findDuplicateTabs()` return shape:** Returns `Array<{ url: string; closeIds: number[] }>` — groups of duplicate normalized URLs with the tab IDs to close (keeping the active or lowest-ID tab). The handler calls `closeDuplicateTabs(closeIds)` with the flat array of IDs to close.

**Bookmarks tab:** `BookmarkSearch` component. Fuse.js over title + URL + auto-assigned tags (domain + first path segment).

**CRITICAL — two different Fuse.js configurations for bookmarks (do NOT mix them up):**
- `lib/bookmarks.ts` `searchBookmarks()`: `keys: [{ name: 'title', weight: 0.6 }, { name: 'url', weight: 0.2 }, { name: 'tags', weight: 0.2 }]`, threshold 0.4. Used in popup Bookmarks tab (`BookmarkSearch`).
- `components/BookmarksPanel.tsx` search: `keys: [{ name: 'title', weight: 0.6 }, { name: 'url', weight: 0.4 }]`, threshold 0.4. No tags key. Used in the newtab bookmarks panel. Both use threshold 0.4 but different weights and keys.

**`getBookmarks()` caching:** module-level `cachedBookmarks` variable with 5-minute TTL (`Date.now() - cachedAt < 5 * 60 * 1000`). If cache is fresh, returns cached value without calling Chrome API. `tagAllExistingBookmarks` invalidates the cache after completion.

**Ask tab:** `AskTabs` — AI-only. Select tabs, ask a question. Map-reduce via `AI_ASK_TABS` message.

**`AI_ASK_TABS` handler (background.ts):**
- Extracts text from each tab via `chrome.scripting.executeScript` (NOT `EXTRACT_TEXT` message — uses scripting API directly). Each tab gets `{ title, text: innerText.slice(0, 3500), url }`. Tabs that fail (chrome://, PDF, discarded) are silently skipped.
- `totalChars = sum of all text lengths`
- If `totalChars <= 12000`: single call to `quality` model with all tab contents
- If `totalChars > 12000`: map-reduce
  - **Map phase:** `fast` model (`llama-3.1-8b-instant`), `maxTokens: 200`, one call per tab. If response is exactly `'IRRELEVANT'` (case-sensitive), skip that tab. Collect non-irrelevant summaries.
  - **Reduce phase:** `quality` model with collected summaries joined by `\n\n---\n\n`
- If no tabs could be read: `"Couldn't read any of the selected tabs."`
- If map phase produces no relevant summaries: `"The selected tabs don't contain relevant information about your question."`
- **Does NOT use `EXTRACT_TEXT` message or content script** — uses `chrome.scripting.executeScript` directly. This requires `scripting` permission in manifest (already listed).

**Focus tab:** `FocusMode` component. Blocklist editor + toggle. Starter suggestion chips: `twitter.com, x.com, facebook.com, instagram.com, reddit.com, youtube.com, tiktok.com`.

**`FocusMode` component implementation details:**
- Domain input validation: strips `https://`, `www.`, and path (everything after first `/`) before validating. Regex: `/^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?(\.[a-z]{2,})+$/` (lowercase, proper domain format).
- Error messages: `"Enter a valid domain like 'reddit.com'"` or `"Already in list"`.
- Adding or removing a domain: immediately calls `sendMsg({ type: 'FOCUS_APPLY' })` if focus mode is currently ON (so blocking updates live without toggling).
- Toggle button: background `#dc2626` (red) when ON, accent indigo when OFF.

**Settings tab:** `SettingsPanel` component. Name, theme, search engine, tab nudge threshold, weather unit + location, Groq API key input (with test button), AI Mode toggle.

**`Settings` component implementation details:**
- Groq key display: shows `first4 + '••••••••' + last4` when key is saved (masked). Input shows full key while typing.
- AI Mode toggle: if user tries to enable AI Mode with no key saved → shows inline error `"Add your Groq key first"` (does NOT turn on aiMode).
- Remove key (`handleRemoveKey`): clears `store.groqKey` AND sets `settings.aiMode = false`.
- Tab nudge threshold: `type="number"`, `min={2}`, `max={100}`.
- "Test key" button → `sendMsg({ type: 'KEY_TEST', payload: { key } })` → shows green `"✓ Valid"` or red `"✗ Invalid"` inline result.

---

## 12. Build Phases

### Critical WXT constraint — read before starting

WXT compiles **every file in `entrypoints/`** in a single pass. If any entrypoint imports a `lib/` file that does not exist yet, the entire build fails with an entrypoint error. This means you cannot grow the codebase file-by-file — you must create every lib stub with its correct exports before running the very first `pnpm build`.

**The rule:** create stubs first, flesh them out in later phases. A stub exports the right names with placeholder implementations (empty functions, empty objects). It does NOT throw at import time.

**Only two commands are used throughout all phases:**
- `pnpm build` — production build to `.output/chrome-mv3/`. Run this to verify. Must exit 0 with no TypeScript errors.
- Load unpacked in Chrome → `chrome://extensions` → Developer mode → Load unpacked → select `.output/chrome-mv3/`

Do not run `pnpm dev` for verification — it starts a watcher and the terminal never returns. Always use `pnpm build`.

---

### Phase 1 — Full Stub Skeleton (Everything Compiles)

**Goal:** Every file WXT needs exists with correct exports. `pnpm build` completes with zero errors. New tab opens and shows a blank page. No features yet — just compilable structure.

**Why this phase is large:** `background.ts` imports from 12 lib files. All 12 must exist before the first build. Get this right once, then every later phase just fills in implementations.

**Step 1 — Init project**
```bash
pnpm create wxt@latest sidekick --template react-ts
cd sidekick
pnpm install fuse.js idb dayjs @mozilla/readability lucide-react
pnpm install -D @types/chrome @tailwindcss/vite @vitejs/plugin-react @wxt-dev/module-react jsdom vitest @vitest/ui
```

**Step 2 — Copy `wxt.config.ts` exactly from §2.** Do not omit any permission or host_permission.

**Step 3 — Create `assets/tailwind.css`:**
```css
@import "tailwindcss";

:root {
  --fg: #e8eaf0;
  --bg: rgba(10, 12, 22, 0.52);
  --muted: rgba(180, 185, 210, 0.6);
  --border: rgba(255, 255, 255, 0.08);
  --glass-bg: rgba(10, 12, 22, 0.52);
}
```

**Step 4 — Create `lib/storage.ts`** with the full schema from §3. This is not a stub — write it completely now. Every other lib and entrypoint imports from here.

**Step 5 — Create `lib/messages.ts`** with the full `Msg` union, `Ok`/`Err`/`Envelope` types, `sendMsg`, `registerHandler`, `installRouter` from §3. Not a stub — write it completely.

**Step 6 — Create all lib stubs.** Each file must export exactly the names that `background.ts` and the entrypoints import. Stub bodies can return `null`, `[]`, or `''` — they just cannot throw at import time.

```ts
// lib/groq-pure.ts — STUB (implement in Phase 9)
export const MODELS = { quality: 'llama-3.3-70b-versatile', fast: 'llama-3.1-8b-instant' } as const;
export type ModelKey = keyof typeof MODELS;
export type GroqErrorCode = 'NO_KEY' | 'AI_OFF' | 'BAD_KEY' | 'RATE_LIMIT' | 'NETWORK' | 'TIMEOUT' | 'BAD_JSON' | 'SERVER';
export interface GroqError { code: GroqErrorCode; message: string; retryAfter?: number; }
export const AI_ERROR_STRINGS: Record<GroqErrorCode, string> = { NO_KEY: '', AI_OFF: '', BAD_KEY: '', RATE_LIMIT: '', NETWORK: '', TIMEOUT: '', BAD_JSON: '', SERVER: '' };
export function stripJsonFences(s: string): string { return s; }
```

```ts
// lib/groq.ts — STUB (implement in Phase 9)
export { MODELS, AI_ERROR_STRINGS, stripJsonFences } from './groq-pure';
export type { ModelKey, GroqErrorCode, GroqError } from './groq-pure';
export interface CallGroqOptions { task: string; messages: Array<{ role: 'system' | 'user' | 'assistant'; content: string }>; model?: import('./groq-pure').ModelKey; json?: boolean; maxTokens?: number; }
export type GroqResult<T = string> = { ok: true; text: string } | { ok: false; error: import('./groq-pure').GroqError };
export async function callGroq(_opts: CallGroqOptions): Promise<GroqResult> { return { ok: false, error: { code: 'NO_KEY', message: '' } }; }
export async function testGroqKey(_key: string): Promise<boolean> { return false; }
```

```ts
// lib/router.ts — STUB (implement in Phase 9)
export type ToastFn = (msg: string) => void;
export async function routeFeature<T>(simpleFn: () => Promise<T>, _aiFn: () => Promise<T>, _toast?: ToastFn): Promise<T> { return simpleFn(); }
```

```ts
// lib/prompts.ts — STUB (implement in Phase 9)
export const PROMPTS = { explain: '', jargon: '', split: '', tag: '', group: '', summarize: '', askTabs: '' };
```

```ts
// lib/command.ts — NOT a stub — write it completely now (it's pure logic, no imports)
export type CommandKind = 'task' | 'focus' | 'bookmark' | 'url' | 'search';
export interface ParsedCommand { kind: CommandKind; value: string; }
const URL_REGEX = /^(https?:\/\/|ftp:\/\/)/i;
const DOMAIN_REGEX = /^[a-zA-Z0-9-]+(\.[a-zA-Z0-9-]+)+(\S*)$/;
export function parseCommand(input: string): ParsedCommand {
  const trimmed = input.trim();
  if (/^(t|todo)\s+/i.test(trimmed)) return { kind: 'task', value: trimmed.replace(/^(t|todo)\s+/i, '').trim() };
  if (/^f\s+/i.test(trimmed)) return { kind: 'focus', value: trimmed.replace(/^f\s+/i, '').trim() };
  if (/^b\s+/i.test(trimmed)) return { kind: 'bookmark', value: trimmed.replace(/^b\s+/i, '').trim() };
  if (URL_REGEX.test(trimmed)) return { kind: 'url', value: trimmed };
  if (!trimmed.includes(' ') && DOMAIN_REGEX.test(trimmed)) return { kind: 'url', value: `https://${trimmed}` };
  return { kind: 'search', value: trimmed };
}
export function buildSearchUrl(query: string, engine: 'google' | 'duckduckgo' | 'bing'): string {
  const q = encodeURIComponent(query);
  if (engine === 'duckduckgo') return `https://duckduckgo.com/?q=${q}`;
  if (engine === 'bing') return `https://www.bing.com/search?q=${q}`;
  return `https://www.google.com/search?q=${q}`;
}
```

```ts
// lib/groq-pure.ts, lib/groq.ts, lib/router.ts, lib/prompts.ts — done above

// lib/tasks-pure.ts — STUB (implement in Phase 5)
import type { Task } from './storage';
export function splitTasksSimple(_input: string): string[] { return []; }
export function hasSplitTrigger(_input: string): boolean { return false; }
export function pruneTasks(tasks: Task[]): Task[] { return tasks; }
```

```ts
// lib/tasks.ts — STUB (implement in Phase 5)
export { splitTasksSimple, hasSplitTrigger, pruneTasks } from './tasks-pure';
import { store } from './storage';
import type { Task } from './storage';
export async function getTasks(): Promise<Task[]> { return store.tasks.getValue(); }
export async function addTask(_text: string): Promise<Task> { return { id: '', text: '', done: false, createdAt: 0 }; }
// addTasks calls pruneTasks before saving
export async function addTasks(_texts: string[]): Promise<Task[]> { return []; }
export async function toggleTask(_id: string): Promise<void> {}
export async function deleteTask(_id: string): Promise<void> {}
export async function pruneTasksAndSave(): Promise<void> {}  // exported public function
```

```ts
// lib/tabs-pure.ts — STUB (implement in Phase 7)
export function etld1(_host: string): string { return ''; }
export function normalizeUrl(_url: string): string { return ''; }
export function domainToColor(_domain: string): string { return '#888'; }
```

```ts
// lib/tabs.ts — STUB (implement in Phase 7)
export { etld1, normalizeUrl, domainToColor } from './tabs-pure';
export interface GroupResult { groups: number; tabsGrouped: number; }
export async function groupTabsSimple(): Promise<GroupResult> { return { groups: 0, tabsGrouped: 0 }; }
export async function findDuplicateTabs(): Promise<chrome.tabs.Tab[]> { return []; }
export async function closeDuplicateTabs(): Promise<number> { return 0; }
export async function saveSession(_name: string): Promise<void> {}
export async function restoreSession(_id: string): Promise<void> {}
export async function deleteSession(_id: string): Promise<void> {}
export async function renameSession(_id: string, _name: string): Promise<void> {}
```

```ts
// lib/bookmarks-pure.ts — STUB (implement in Phase 7)
export function autoTagUrl(_url: string): string[] { return []; }
export function extractDomainTag(_hostname: string): string { return ''; }
export function extractPathTag(_pathname: string): string { return ''; }
```

```ts
// lib/bookmarks.ts — STUB (implement in Phase 7)
export { autoTagUrl, extractDomainTag, extractPathTag } from './bookmarks-pure';
export interface BookmarkItem { id: string; url: string; title: string; tags: string[]; dateAdded?: number; }
export async function autoTagBookmark(_id: string, _url: string): Promise<string[]> { return []; }
export async function removeBookmarkTags(_bookmarkId: string): Promise<void> {}
export async function getBookmarks(): Promise<BookmarkItem[]> { return []; }
export async function searchBookmarks(_query: string): Promise<BookmarkItem[]> { return []; }
export async function tagAllExistingBookmarks(_onProgress?: (done: number, total: number) => void): Promise<void> {}
```

```ts
// lib/readlater.ts — STUB (implement in Phase 8)
import { store } from './storage';
import type { ReadLaterItem } from './storage';
export async function getReadLater(): Promise<ReadLaterItem[]> { return store.readLater.getValue(); }
export async function saveReadLater(_item: Omit<ReadLaterItem, 'addedAt'>): Promise<void> {}
export async function removeReadLater(_id: string): Promise<void> {}
export async function markReadLaterRead(_id: string): Promise<void> {}
```

```ts
// lib/weather-pure.ts — STUB (implement in Phase 4)
// CRITICAL: Exact signatures — do not change arg counts or names
export interface WmoEntry { label: string; iconName: string; }
export interface CurrentWeather {
  temperature_2m: number;
  apparent_temperature: number;
  weather_code: number;
  wind_speed_10m: number;
  precipitation: number;  // NOT relative_humidity_2m
  is_day: 0 | 1;
}
export interface DailyWeather {
  temperature_2m_max: number[];
  temperature_2m_min: number[];
  precipitation_probability_max: number[];
}
export interface WeatherData { current: CurrentWeather; daily: DailyWeather; placeName?: string; }
export const WMO_MAP: Record<number, WmoEntry> = {};  // flat map — NO day/night variants
export function getWmoEntry(_code: number): WmoEntry { return { label: '', iconName: 'Cloud' }; }  // ONE arg only
export function adviceFor(_current: CurrentWeather, _daily: DailyWeather): string { return ''; }  // TWO separate args
export function celsiusToFahrenheit(c: number): number { return c * 9 / 5 + 32; }
export function formatTemp(c: number, unit: 'c' | 'f'): string { return unit === 'c' ? `${Math.round(c)}°C` : `${Math.round(celsiusToFahrenheit(c))}°F`; }
```

```ts
// lib/weather.ts — STUB (implement in Phase 4)
export { WMO_MAP, getWmoEntry, adviceFor, celsiusToFahrenheit, formatTemp } from './weather-pure';
export type { WmoEntry, CurrentWeather, DailyWeather, WeatherData } from './weather-pure';
export async function fetchWeather(_lat: number, _lon: number): Promise<import('./weather-pure').WeatherData | null> { return null; }
export async function getCachedWeather(_lat: number, _lon: number): Promise<import('./weather-pure').WeatherData | null> { return null; }
export async function geocodeCity(_name: string): Promise<{ lat: number; lon: number; place: string } | null> { return null; }
```

```ts
// lib/wallpaper.ts — STUB (implement in Phase 3)
export async function saveCustomWallpaper(_id: string, _blob: Blob): Promise<void> {}
export async function getCustomWallpaper(_id: string): Promise<Blob | undefined> { return undefined; }
export async function deleteCustomWallpaper(_id: string): Promise<void> {}
export async function listCustomWallpapers(): Promise<string[]> { return []; }
export function validateWallpaperFile(_file: File): string | null { return null; }
// CRITICAL: takes a MIME type STRING, not a File object. Called as isVideoType(blob.type).
export function isVideoType(_mimeType: string): boolean { return false; }
```

```ts
// lib/greeting.ts — STUB (implement in Phase 2)
export type TimeOfDay = 'morning' | 'afternoon' | 'evening' | 'night';
export function getTimeOfDay(_date: Date): TimeOfDay { return 'morning'; }
export function getGreeting(_name: string, _tod: TimeOfDay): string { return 'Hello'; }
```

```ts
// lib/focus.ts — STUB (implement in Phase 2)
export function getTodayISO(): string { return new Date().toISOString().slice(0, 10); }
export function isFocusExpired(_dateISO: string): boolean { return false; }
```

```ts
// lib/theme.ts — STUB (implement in Phase 2)
import type { Settings } from './storage';
export function resolveTheme(_settings: Pick<Settings, 'theme' | 'autoThemeBy'>, _now: Date): 'light' | 'dark' { return 'dark'; }
```

```tsx
// components/ThemeProvider.tsx — STUB (implement in Phase 2)
import { useEffect } from 'react';
export function ThemeProvider({ children }: { children: React.ReactNode }) {
  useEffect(() => { document.documentElement.setAttribute('data-theme', 'dark'); }, []);
  return <>{children}</>;
}
```

**Step 7 — Stub all entrypoints.** Each entrypoint folder needs `index.html` + `main.tsx` + `App.tsx`. The exact `index.html` and `main.tsx` structure is fixed (see §3 — every page uses `<div id="root">` and mounts `<ThemeProvider><App /></ThemeProvider>`). Stub `App.tsx` files can return `<div>loading</div>`.

`background.ts` must export `defineBackground`:
```ts
// entrypoints/background.ts — STUB (fill handlers in later phases)
import { defineBackground } from 'wxt/sandbox';
import { installRouter } from '../lib/messages';
export default defineBackground(() => {
  installRouter();
});
```

`content.ts` must export `defineContentScript`:
```ts
// entrypoints/content.ts — STUB (implement in Phase 8)
import { defineContentScript } from 'wxt/sandbox';
export default defineContentScript({
  matches: ['<all_urls>'],
  main() {},
});
```

**Step 8 — Run build and verify:**
```bash
pnpm build
```
Expected output: `✔ Finished in X.Xs` with a file list. Any TypeScript error means a stub is missing an export — fix it before continuing.

**Step 9 — Load in Chrome:**
Go to `chrome://extensions` → Developer mode ON → Load unpacked → select `.output/chrome-mv3/`. Open a new tab — blank page is correct. No console errors.

**Commit:** `chore: full stub skeleton — pnpm build clean, loads in Chrome`

---

### Phase 2 — New Tab Shell + Theme

**Goal:** New tab shows greeting, clock, date, daily focus input. Theme tokens applied. All data persists across reloads.

- [ ] Implement `lib/theme.ts` fully: `resolveTheme()` checks `settings.theme` (`'light' | 'dark' | 'auto'`); `'auto'` uses `settings.autoThemeBy` (`'system'` → `prefers-color-scheme`, `'time'` → dark before 7am and after 8pm)
- [ ] Implement `components/ThemeProvider.tsx` fully: reads `store.settings`, calls `resolveTheme`, sets `data-theme` attribute on `<html>`, watches for storage changes
- [ ] Implement `lib/greeting.ts` fully: morning 5–11, afternoon 12–16, evening 17–20, night 21–4
- [ ] Implement `lib/focus.ts` fully: `getTodayISO()` returns `dayjs().format('YYYY-MM-DD')` (import dayjs explicitly); `isFocusExpired(dateISO)` returns true if dateISO < today
- [ ] Implement `components/DailyFocus.tsx` fully (see §4): saves `{ text, dateISO }` to `store.focus` on blur/Enter; shows yesterday's focus as placeholder if today has none
- [ ] Build `entrypoints/newtab/App.tsx`: centered column layout, `<Wallpaper />` behind (stub — just a dark background div for now), greeting line, clock with 1s tick, date, `<DailyFocus />`
- [ ] Run `pnpm build` — must exit 0
- [ ] Open new tab → type focus → reload → text must still be there

**Commit:** `feat: new tab shell with greeting, clock, focus persistence`

---

### Phase 3 — Wallpaper System

**Goal:** New tab background is a live animated scene matched to the weather condition (or a fixed preset, or a custom upload).

- [ ] Implement `lib/wallpaper.ts` fully: use `idb` package (`openDB`) to store blobs in IndexedDB `sidekick-wallpapers` DB; implement `saveCustomWallpaper(id, blob)`, `getCustomWallpaper(id)` (returns `Blob | undefined`), `deleteCustomWallpaper`, `listCustomWallpapers` (returns `string[]` of IDs), `validateWallpaperFile(file: File): string | null` (check MIME + size: images ≤8MB, videos ≤50MB; returns error string or null), `isVideoType(mimeType: string): boolean` — takes MIME type string NOT a File; returns `mimeType === 'video/mp4' || mimeType === 'video/webm'`
- [ ] Implement `components/Wallpaper.tsx` fully (see §6 for all scene details):
  - `'weather'` mode: read `store.weatherCache` directly (NOT `store.weather` — that key doesn't exist). Watch `store.weatherCache` for changes. Extract `data.current.weather_code` and `data.current.is_day !== 0`. Call `getWeatherScene(code, isDay)` (exact function — see §6). Default: `weatherCode=null → code=0, isDay=true` (renders clear-day).
  - `getWeatherScene` must match §6 exactly — especially: codes 56,57,66,67 → `'snow'` NOT drizzle/rain; codes 80,81,82 → `'rain'`; codes 0,1 → `'clear-*'`
  - `SCENE_BACKGROUNDS` must use exact gradient strings from §6 — do not invent colors
  - `'fixed'` mode: look up `settings.wallpaper.fixedId` in `WALLPAPER_PRESETS` array (defined in same file), apply `preset.gradient` as `background` CSS on wrapper div
  - `'custom'` mode: call `getCustomWallpaper(settings.wallpaper.customId)` → blob → `URL.createObjectURL(blob)`; if `isVideoType(blob.type)` is true (passing MIME string, not File), render `<video autoPlay loop muted playsInline>`; else render as `backgroundImage: url(...)`
  - `html` element gets solid background; `body` and `#root` must be `background: transparent` (see §13 rule 9)
- [ ] Run `pnpm build` — must exit 0
- [ ] Open new tab → open DevTools → Storage → set `local:weatherCache` to `{"data":{"current":{"weather_code":0,"is_day":1,"temperature_2m":25,"apparent_temperature":24,"wind_speed_10m":10,"precipitation":0},"daily":{"temperature_2m_max":[26],"temperature_2m_min":[18],"precipitation_probability_max":[5]}},"fetchedAt":9999999999999}` → set `local:settings.wallpaper.mode` to `"weather"` → reload → must see sunny clear-day background (blue sky + sun disk). Then set `weather_code` to `95` → reload → must see dark thunderstorm + rain.

**Commit:** `feat: wallpaper system with animated canvas scenes`

---

### Phase 4 — Weather Card

**Goal:** Weather card shows live temperature, condition, high/low, and a contextual advice string.

- [ ] Implement `lib/weather-pure.ts` fully: complete `WMO_MAP` flat table (see §5 for all 27 codes — no day/night variants), `getWmoEntry(code: number): WmoEntry` (single arg), `adviceFor(current: CurrentWeather, daily: DailyWeather): string` (two separate args — see §5 for all 11 rules in order), `celsiusToFahrenheit`, `formatTemp`
- [ ] Implement `lib/weather.ts` fully:
  - `fetchWeather(lat, lon)`: GET `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current=temperature_2m,apparent_temperature,weather_code,wind_speed_10m,precipitation,is_day&daily=temperature_2m_max,temperature_2m_min,precipitation_probability_max&timezone=auto` — return `{ current: json.current, daily: json.daily }` (do NOT include `placeName` from the API response — that comes from BigDataCloud separately)
  - `getCachedWeather(lat, lon)`: check `store.weatherCache.getValue()`; if `now - cache.fetchedAt < 30*60*1000` return `{ data, stale: false }`; else fetch fresh, save to cache, return `{ data, stale: false }`; if fetch fails and cache exists return `{ data, stale: true }`
  - `forceRefreshWeather(lat, lon)`: always fetch, update cache, return `{ data, stale: false }`; on error return stale cache or throw
  - `geocodeCity(city)`: GET `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(city)}&count=5` → return `json.results ?? []`
- [ ] Build `components/WeatherCard.tsx` per §5 state machine: DO NOT have the card watch `store.weatherCache` — instead `getCachedWeather(lat, lon)` both fetches and caches. The card calls `getCachedWeather` directly in `loadWeather(lat, lon)` and gets back `{ data, stale }`. The `Wallpaper` component separately watches `store.weatherCache` for its own updates.
- [ ] WeatherCard `handleEnable()`: get GPS → call BigDataCloud reverse-geocode directly from component → save lat/lon/place to `store.settings` → call `loadWeather(lat, lon)`. GPS failure → switch to `city-search` phase.
- [ ] The `WEATHER_GET` background handler exists for legacy use but `WeatherCard` does NOT use it — card calls `getCachedWeather` directly from the component (in the newtab page context where fetch is allowed)
- [ ] Run `pnpm build` — must exit 0
- [ ] Enable location in new tab → reload → card must show real temperature

**Commit:** `feat: weather card with Open-Meteo, WMO codes, contextual advice`

---

### Phase 5 — Task Panel + Focus Mode

**Goal:** Task list renders top-right. Focus mode persists, blocks configured sites via DNR, and pass redirect lands on the originally requested URL.

- [ ] Implement `lib/tasks-pure.ts` fully: `splitTasksSimple` (split on `\n`, `;`, `,`, `and` for fragments >25 chars), `hasSplitTrigger` (returns true if input contains those separators or `input.length > 80`), `pruneTasks` (remove done tasks older than 7 days)
- [ ] Implement `lib/tasks.ts` fully: `addTask`, `addTasks`, `toggleTask`, `deleteTask`, `getTasks` — all read/write `store.tasks`
- [ ] Build `components/TaskList.tsx` (`TaskPanel`): position fixed `top: 6px, right: 148px`, width 220px, glass style; checkbox list; add-task input (Enter to add); brain-dump textarea (shows when no tasks)
- [ ] Add Focus button to newtab App: fixed `top: 12px`; `right: 56px` (normal mode) / `right: 20px` (focus mode ON); on mount reads `store.focusModeOn.getValue()` to set initial state; on toggle: `store.focusModeOn.setValue(on)` then `sendMsg({ type: 'FOCUS_APPLY' })`
- [ ] Add `FOCUS_APPLY` handler to `background.ts`: reads `store.focusModeOn` + `store.blocklist`; if on, install DNR dynamic rules (one rule per domain, redirect to `blocked.html?domain=X&returnUrl=Y`); if off, remove all dynamic rules
- [ ] Track `lastTabUrl` in `background.ts`: `chrome.tabs.onUpdated` listener captures `changeInfo.url` (NOT `tab.url` — that is already the blocked.html URL by event fire time) before any redirect
- [ ] Add `FOCUS_PASS` handler to `background.ts`: removes DNR rule for the domain, sets `passExpiry.set(domain, Date.now() + 5*60*1000)` in the in-memory Map, creates alarm `focus-pass-rearm-${domain}` (EXACT name — `chrome.alarms.create('focus-pass-rearm-' + domain, { delayInMinutes: 5 })`); alarm listener in `onAlarm` calls `passExpiry.delete(domain)` then `applyFocusRules()` to re-install the rule. **CRITICAL: `passExpiry` is an in-memory Map — it is LOST if the service worker restarts.** If the SW restarts mid-pass, the countdown bar disappears and the domain re-blocks on next navigation. This is acceptable — do not persist pass state to storage.
- [ ] Implement `entrypoints/blocked/App.tsx` fully: reads `domain` + `returnUrl` from `URLSearchParams`; shows today's focus text from `store.focus` (or inline input if none set); shows task done/total count; "Take 5-min pass" button calls `sendMsg({ type: 'FOCUS_PASS', payload: { domain, returnUrl } })` then `window.location.href = returnUrl` (page navigates itself after await — do NOT navigate from background, race condition); "Turn off Focus Mode" button sets `store.focusModeOn` to false and calls `FOCUS_APPLY`
- [ ] Run `pnpm build` — must exit 0
- [ ] Test: add `reddit.com` to blocklist, enable focus, navigate to reddit.com → must see blocked page. Click pass → must land on reddit.com (not newtab). Reload new tab → focus button must still show ON (not reset to off)

**Commit:** `feat: task panel, focus mode DNR blocking, pass redirect, focus persistence`

---

### Phase 6 — Bookmarks Panel

**Goal:** Collapsible glass panel at top-left shows the full Chrome bookmark tree, live search, drag-to-reorder persisted to storage. Hidden during focus mode.

- [ ] Add `bookmarkOrder` to `lib/storage.ts`: `storage.defineItem<Record<string, string[]>>('local:bookmarkOrder', { fallback: {} })`
- [ ] Build `components/BookmarksPanel.tsx` (see §4 for all implementation details):
  - `BNode` interface: `{ id: string; title: string; url?: string; parentId?: string; children?: BNode[] }`
  - `mapTree(nodes)`: recursively convert `chrome.bookmarks.BookmarkTreeNode[]` → `BNode[]`
  - `flattenLeaves(nodes)`: flatten all leaf nodes (have `url`) into a flat array for Fuse
  - `getOrderedChildren(folder, order)`: merge stored order with Chrome order — stored IDs first, new Chrome items appended
  - Collapsed state: pill shape, `position: fixed, top: 6px, left: 20px, borderRadius: 999px`, glass style, shows bookmark count
  - Expanded state: `width: 260px, borderRadius: 14px, max-height: calc(100vh - 80px)`, scrollable, glass panel
  - Bookmarks bar folder (`id="1"`) starts expanded on first load
  - Search input: Fuse.js with `keys: [{ name: 'title', weight: 0.6 }, { name: 'url', weight: 0.4 }]`, threshold 0.4, searches all leaf nodes
  - Drag-to-reorder: HTML5 drag API (no library), 2px indigo `#6366f1` drop indicator line, on drop saves new order via `store.bookmarkOrder.setValue()`
  - Favicon: `<img src="https://www.google.com/s2/favicons?sz=14&domain_url=${encodeURIComponent(url)}" />`, on error show lucide `Globe` icon
  - Live updates: attach `chrome.bookmarks.onCreated`, `onRemoved`, `onChanged`, `onMoved` listeners — all call `reload()` to re-fetch tree
- [ ] In newtab `App.tsx`: render `{!focusMode && <BookmarksPanel />}` (hidden while focus mode is ON)
- [ ] Run `pnpm build` — must exit 0
- [ ] Test: expand panel → drag two bookmarks to swap order → reload → order must be preserved. Type in search box → results must filter live. Enable focus mode → panel must disappear.

**Commit:** `feat: bookmarks panel with tree, search, drag-to-reorder`

---

### Phase 7 — Command Search + Popup

**Goal:** Command search on new tab handles slash/bang prefixes. Popup shows 5-tab nav with tab management, bookmark search, focus blocklist, and settings.

- [ ] Implement `lib/tabs-pure.ts` fully: `etld1(host)` (handles two-part TLDs like `co.uk`), `normalizeUrl(url)` (strip UTM params + trailing slash + hash), `domainToColor(domain)` (hash domain to a consistent hue)
- [ ] Implement `lib/tabs.ts` fully:
  - `groupTabsSimple`: bucket by eTLD+1; ≥2 tabs per domain → named group; solo-domain tabs are collected into a "Misc" group ONLY if there are ≥3 such solo tabs (if fewer than 3 misc tabs, they are left ungrouped)
  - `findDuplicateTabs`: returns `Array<{ url: string; closeIds: number[] }>` — groups of normalized URLs with IDs to close (keeps active tab or lowest ID)
  - `closeDuplicateTabs(closeIds: number[])`: accepts flat array of tab IDs to close
  - `saveSession(name)`: excludes `chrome://` URLs from saved tabs
  - `restoreSession(id)`: opens a new Chrome WINDOW (`chrome.windows.create`) with all saved tab URLs — does NOT open tabs in the current window
- [ ] Implement `lib/bookmarks-pure.ts` fully: `autoTagUrl(url)` returns domain tag + first path segment tag; `extractDomainTag`, `extractPathTag` (strip stopwords)
- [ ] Implement `lib/bookmarks.ts` fully: `autoTagBookmark`, `removeBookmarkTags`, `getBookmarks` (`chrome.bookmarks.getTree`), `searchBookmarks` (Fuse.js on title + url + auto-tags)
- [ ] Create `lib/command.ts`: `parseCommand(input)` returns `{ kind: 'task'|'focus'|'bookmark'|'url'|'search', value }`. Prefixes: `t ` / `todo ` → task, `f ` → focus, `b ` → bookmark search, `http(s)://` or bare domain (hostname regex) → url, anything else → search. `buildSearchUrl(query, engine)` builds google/duckduckgo/bing URLs.
- [ ] Build `components/CommandSearch.tsx`: calls `parseCommand()` on submit; `b ` prefix triggers live bookmark dropdown (Fuse.js, up to 6 results, ArrowUp/Down navigation); bare text → `buildSearchUrl` with `settings.searchEngine`
- [ ] Build `entrypoints/popup/App.tsx` with 5-tab nav — Tabs / Bookmarks / Ask / Focus / Settings:
  - **Tabs:** Fuse.js search (title 0.7 + url 0.3), "Group tabs" → `TABS_GROUP`, "Close duplicates" → `TABS_DEDUPE`, save/restore sessions
  - **Bookmarks:** `searchBookmarks` with Fuse.js, click → open URL
  - **Ask:** static text "Enable AI Mode in Settings to use Ask Tabs"
  - **Focus:** blocklist editor (add/remove domains), toggle matches newtab toggle
  - **Settings:** name, theme selector, search engine selector, tab nudge threshold, weather unit + location input, Groq key input with Test button (stub — test button does nothing until Phase 9)
- [ ] Add `TABS_GROUP`, `TABS_DEDUPE`, `SESSION_SAVE`, `SESSION_RESTORE` handlers to `background.ts`
- [ ] Register context menus in `background.ts`: `chrome.contextMenus.create` for "Save to Read Later" and "Open in Reading Mode" on all pages; wire handlers to `READ_LATER_SAVE` and `OPEN_READER` logic
- [ ] Run `pnpm build` — must exit 0
- [ ] Test: type `/t` in new tab search → must list open tabs. Open popup → switch between all 5 tabs without errors. Add a domain to blocklist in popup Focus tab → confirm it appears in newtab focus settings too (same storage).

**Commit:** `feat: command search, popup nav, tab grouping, session management`

---

### Phase 8 — Content Script + Floating Assistant + Reader

**Goal:** Floating toolbar appears on text selection on any page. Bookmark, Read Later, Screenshot work without AI. Reader mode works.

- [ ] Implement `lib/readlater.ts` fully: `getReadLater`, `saveReadLater`, `removeReadLater(_id)` (removes item by ID), `markReadLaterRead(_id)` (marks read by negating `addedAt` — sends item to end of list) — all read/write `store.readLater`
- [ ] Implement `entrypoints/content.ts` fully (shadow DOM is mandatory — see §8):
  - Create `host = document.createElement('div')`, `shadowRoot = host.attachShadow({ mode: 'open' })`
  - Inject Tailwind styles into shadow root via `<style>` tag (copy CSS from `assets/tailwind.css`)
  - Show toolbar on `mouseup` when `window.getSelection().toString().trim().length > 0`
  - Hide on outside click: `document.addEventListener('mousedown', e => { if (!e.composedPath().includes(host)) hide(); })`
  - 6 action buttons in the floating panel: Read Later, Reading Mode, Bookmark, Group Tabs, Dedupe Tabs, Screenshot
  - Explain Selection: separate "Explain ✨" button that appears near text selection (NOT a panel button)
  - Jargon: triggered by Alt+hover on a word (NOT a panel button)
  - Bookmark: `sendMsg({ type: 'BOOKMARK_PAGE', payload: { url, title } })`. The `BOOKMARK_PAGE` handler checks `chrome.bookmarks.search({ url })` first — if any result exists, returns `{ ok: false, alreadyExists: true }` without creating a duplicate. UI shows "Already bookmarked" if `alreadyExists: true`.
  - Read Later: `sendMsg({ type: 'READ_LATER_SAVE', payload: { url, title, excerpt, favicon } })`
  - Screenshot: `sendMsg({ type: 'SCREENSHOT' })` → background uses `chrome.windows.getLastFocused({ populate: true })` to find the active tab, then `chrome.tabs.captureVisibleTab(win.id, { format: 'png' })`. Filename: `sidekick-screenshot-YYYY-MM-DD-HH-MM.png` (zero-padded, e.g. `sidekick-screenshot-2026-07-04-15-30.png`). Downloaded via `chrome.downloads.download({ url: dataUrl, filename, saveAs: false })`.
  - Explain / Jargon: show "Enable AI Mode" message if AI is off (check `store.settings.aiMode`)
- [ ] Add handlers to `background.ts` for: `BOOKMARK_PAGE`, `READ_LATER_SAVE`, `OPEN_READER`, `SCREENSHOT`
- [ ] Implement `entrypoints/reader/App.tsx`: reads slot from `URLSearchParams` (`?slot=N`), calls `chrome.storage.local.get('reader-slot-' + slot)`, displays the article with: serif toggle (saved to `localStorage`), font-size slider 14–28px (saved to `localStorage`), reading time at 220 WPM, site name + title + byline header, link to original URL
- [ ] `OPEN_READER` handler in `background.ts`: queries active tab → sends `{ type: 'EXTRACT_ARTICLE' }` via `chrome.tabs.sendMessage` to content script → receives `{ title, content, byline, length }` → if Readability returned null or `content.length < 500` return error → store as `chrome.storage.local.set({ ['reader-slot-' + slot]: result })` where `slot = Date.now() % 100` → open `chrome.tabs.create({ url: chrome.runtime.getURL('reader.html?slot=' + slot) })`
- [ ] `EXTRACT_ARTICLE` handler in content script (`content.ts`): `new Readability(document.cloneNode(true) as Document).parse()` → sendResponse with `{ title, content, byline, length }` (Readability fields)
- [ ] `SCREENSHOT` handler: `chrome.windows.getLastFocused({ populate: true })` → find `tab = win.tabs?.find(t => t.active)` → `chrome.tabs.captureVisibleTab(win.id, { format: 'png' })` → data URL → `chrome.downloads.download({ url: dataUrl, filename: 'sidekick-screenshot-' + ts + '.png', saveAs: false })` where `ts = 'YYYY-MM-DD-HH-MM'` (zero-padded with Date object)
- [ ] Run `pnpm build` — must exit 0
- [ ] Test: select text on any webpage → floating bar must appear. Click Bookmark → check `store.bookmarks` in DevTools storage. Click Read Later → check `store.readLater`. Click Read Later → open reader page.

**Commit:** `feat: floating assistant in shadow DOM, read-later, reader mode, screenshot`

---

### Phase 9 — AI Layer

**Goal:** All upgradeable features (F10, F14, F19, F20, F22) route through Groq when AI Mode is ON. AI-only features (F12, F13, F21) activate. Groq key can be tested from Settings.

- [ ] Implement `lib/groq-pure.ts` fully: fill in all `AI_ERROR_STRINGS` with user-facing messages, `stripJsonFences`
- [ ] Implement `lib/groq.ts` fully: `callGroq` with 20s timeout, handles 401 (`BAD_KEY`), 429 (`RATE_LIMIT`, parse `retry-after`), 5xx (`SERVER`), network error (`NETWORK`), abort (`TIMEOUT`), JSON parse fail (`BAD_JSON`); `testGroqKey` sends a minimal request and returns bool
- [ ] Implement `lib/router.ts` fully: `routeFeature` checks `store.settings.aiMode` + `store.groqKey`; if AI fails, falls back to `simpleFn` and calls `showToast` with `AI_ERROR_STRINGS[code]`
- [ ] Implement `lib/prompts.ts` fully: system + user prompt templates for explain, jargon, split, tag, group, summarize, askTabs
- [ ] Wire AI handlers in `background.ts`:
  - `AI_SPLIT`: Calls `callGroq<{ tasks: string[] }>({ json: true, ... })`. Returns `{ tasks: string[], fallback: boolean }`. If Groq fails OR returns empty/invalid array → falls back to `splitTasksSimple(raw)` and returns `{ tasks, fallback: true }`. The UI shows no toast on split fallback (seamless).
  - `AI_GROUP`: If `tabs.length > 60` → returns `{ fallback: true }` immediately (too many tabs). Otherwise calls `callGroq<{ groups: Array<{ label: string; tabIndexes: number[] }> }>({ json: true, ... })`. Validates that all tab indexes are covered by the result. If any tab is uncovered or Groq fails → returns `{ fallback: true }`. Returns `{ groups, fallback: false }` on success.
  - `AI_TAG`: `routeFeature(autoTagUrl, () => callGroqTag(payload))`
  - `AI_QUERY_EXPAND`: used for F20 bookmark search AI upgrade — `routeFeature(passThrough, () => callGroqQueryExpand(payload.query))`
  - `AI_EXPLAIN`, `AI_JARGON`, `AI_SUMMARIZE`: AI-only; if `!aiMode` return `{ ok: false, error: { code: 'AI_OFF' } }`
  - `AI_ASK_TABS`: map-reduce — extract text from each tab, call `llama-3.1-8b-instant` per tab, reduce with `llama-3.3-70b-versatile`, return answer + citations
- [ ] Wire Settings Groq key test button to `sendMsg({ type: 'KEY_TEST', payload: { key } })`; add `KEY_TEST` handler calling `testGroqKey`; show green/red inline result
- [ ] Run `pnpm build` — must exit 0
- [ ] Test: enter a real Groq key, toggle AI Mode ON. Brain-dump several tasks → must come back as clean imperative list. Explain selected text on any page → explanation appears.

**Commit:** `feat: AI layer — Groq routing, all upgradeable features, key testing`

---

### Phase 10 — Polish + Edge Cases

**Goal:** Tab nudge, video wallpaper, custom wallpaper upload in UI, full edge-case hardening. Ready for real use.

- [ ] Tab nudge: `chrome.tabs.onCreated` and `chrome.tabs.onRemoved` in `background.ts` — both call `checkTabNudge()`. Also called once at SW startup. Logic: count all tabs in normal windows; if `count >= threshold` AND `nudgeState.firedThreshold !== threshold` → show notification, persist `nudgeState: { firedThreshold: threshold }` to `chrome.storage.local` (key `'nudgeState'`, NOT in `store`); if `count < threshold` → reset `nudgeState: {}`. Notification: `type: 'basic'`, title `"You have ${count} tabs open"`, message `"Want me to tidy up? Click 'Group them' to organize by domain."`, buttons `[{ title: 'Group them' }]`. Notification ID: `"tab-nudge-${Date.now()}"` (unique each time — prevents Chrome deduplication). `chrome.notifications.onButtonClicked`: if ID starts with `'tab-nudge'` and `btnIdx === 0` → call `groupTabsSimple()`. Tab nudge threshold range: min 2, max 100 (enforced in Settings UI).
- [ ] Recently closed tabs: render `<RecentlyClosed />` from `components/RecentlyClosed.tsx` in newtab App bottom-left
- [ ] Custom wallpaper upload UI in Settings tab: `<input type="file" accept="image/*,video/*">`, call `validateWallpaperFile`, save via `saveCustomWallpaper(id, blob)`, update `store.settings.wallpaper` to `{ mode: 'custom', customId }`
- [ ] Video wallpaper: in `components/Wallpaper.tsx`, if `isVideoType(blob.type)` true for the stored blob (pass MIME string, not File), render `<video autoPlay muted loop playsInline>` instead of `<img>`
- [ ] AI error toasts: ensure every AI failure shows a toast with the correct `AI_ERROR_STRINGS` message (not a silent failure)
- [ ] Groq 429 `retry-after`: parse the header and show "Rate limit — try again in Xs" in the toast
- [ ] Focus pass re-arm: verify `chrome.alarms.onAlarm` handler for alarm name `focus-pass-rearm-${domain}` calls `passExpiry.delete(domain)` then `applyFocusRules()` to restore the DNR rule (alarm name is `focus-pass-rearm-${domain}` — NOT `focusPassExpired-${domain}`)
- [ ] Settings all fields: open Settings in popup, change every field, close popup, reopen — every value must persist
- [ ] Run `pnpm build` — must exit 0
- [ ] Full end-to-end test on a clean Chrome profile: install → set name → set location (weather appears) → add tasks → brain-dump tasks (split works) → enable focus + block a site → navigate to blocked site → take pass → land on site (pass works) → enter Groq key → enable AI Mode → explain text (AI works) → all features still work

**Commit:** `feat: tab nudge, video wallpaper, upload UI, pass re-arm, edge case hardening`

---

### Build phase summary

| Phase | Key deliverable | Verify with |
|---|---|---|
| 1 | Full stub skeleton — all files exist with correct exports | `pnpm build` exits 0, extension loads in Chrome, new tab opens |
| 2 | New tab shell: greeting, clock, focus, theme | Open new tab, type focus, reload — persists |
| 3 | Animated wallpaper scenes | New tab shows canvas animation |
| 4 | Weather card with real data | Enable location, temperature appears |
| 5 | Task panel + focus blocking | Block a site, take a pass, redirect works |
| 6 | Bookmarks panel | Drag to reorder, search filters live |
| 7 | Command search + popup | `/t` lists tabs, popup 5-tabs work |
| 8 | Floating assistant + reader | Select text → bar appears, read-later works |
| 9 | AI layer active | Brain-dump → clean tasks, explain works |
| 10 | Polished for daily use | Full end-to-end on clean profile |

**Never skip Phase 1.** Every "entrypoint not found" / "cannot find module" build error is caused by starting Phase 2+ without completing Phase 1's stub creation step.

---

## 13. Feature Classification Table

| # | Feature | No-AI path | AI upgrade | Class |
|---|---|---|---|---|
| F1 | Greeting by name + time | Time-based strings from `lib/greeting.ts` | — | No-AI only |
| F2 | Clock + date | Day.js `.format()`, 1s tick | — | No-AI only |
| F3 | Wallpaper system | 11 CSS gradient presets (WALLPAPER_PRESETS in Wallpaper.tsx) + weather animated scenes + IndexedDB upload (image + MP4/WebM) | — | No-AI only |
| F4 | Daily focus line | Text + dateISO in storage; expires midnight | — | No-AI only |
| F5 | Recently closed tabs | `components/RecentlyClosed.tsx` — `chrome.sessions.getRecentlyClosed` | — | No-AI only |
| F6 | Command search box | Prefix rules + web search | — | No-AI only |
| F6b | Tab + history search | Sync tab filter + async history search | — | No-AI only |
| F7 | Dark/light/auto theme | CSS vars + `prefers-color-scheme` + time-of-day | — | No-AI only |
| F8 | Weather + advice | Open-Meteo + WMO map + rule-based advice | — | No-AI only |
| F9 | Task list + focus mode dashboard | Task panel conditional, Focus button persists via storage, DNR blocking | — | No-AI only |
| F10 | Brain-dump → tasks | Split on `\n`, `;`, `,`, `and` (pure) | LLM rewrites into clean imperative tasks | Upgradeable |
| F11 | Focus mode site blocking | DNR dynamic rules per domain | — | No-AI only |
| F12 | Explain selected text | — | LLM explanation card, `quality` model | AI-only |
| F13 | Alt+hover jargon | — | LLM one-sentence definition, cached, `fast` model | AI-only |
| F14 | Group tabs | Group by eTLD+1 (`lib/tabs-pure.ts etld1()`) | LLM semantic category labels, `fast` model | Upgradeable |
| F15 | Tab fuzzy search | Fuse.js title + URL | — | No-AI only |
| F16 | Close duplicate tabs | `normalizeUrl()` dedup | — | No-AI only |
| F17 | Save/restore tab sessions | Store + restore in new window | — | No-AI only |
| F18 | Too-many-tabs nudge | Count threshold + Chrome notification | — | No-AI only |
| F19 | Auto-tag bookmarks | Domain + first path segment (`autoTagUrl()`) | LLM 1–3 topic tags, `fast` model | Upgradeable |
| F20 | Search bookmarks | Fuse.js over title + URL + tags | LLM query expansion via `AI_QUERY_EXPAND` + Fuse re-run | Upgradeable |
| F21 | Ask across tabs | — | Map-reduce LLM with citations | AI-only |
| F22 | Read-later excerpt | Meta description or Readability first 40 words | LLM 2-sentence summary ≤45 words | Upgradeable |
| F23 | Reading mode | background sends `EXTRACT_ARTICLE` → content script runs `@mozilla/readability` → stored in `chrome.storage.local` slot → `reader.html?slot=N` | — | No-AI only |
| F24 | Bookmarks panel | Glass panel top-left; Chrome bookmark tree; Fuse.js search; drag-to-reorder saved to `bookmarkOrder` | — | No-AI only |
| F25 | Context menus | Right-click "Save to Read Later" and "Open in Reading Mode" on any page; registered via `chrome.contextMenus.create` in `background.ts` | — | No-AI only |

---

## 14. Cross-Cutting Rules

1. **Never block the UI on AI.** All AI calls show inline spinners; 20s hard timeout.
2. **One prompt file.** Any prompt text outside `lib/prompts.ts` is a defect.
3. **One routing helper.** `routeFeature()` in `lib/router.ts` implements AI-with-fallback once. Every upgradeable feature uses it.
4. **No new permissions** beyond those in §2 without updating this PRD.
5. **No external network calls** beyond Groq + Open-Meteo + BigDataCloud. No Google Fonts CDN, no analytics.
6. **TypeScript strict**, no `any` in `lib/`.
7. **No em dashes** anywhere in the codebase. Use a hyphen or rewrite the sentence.
8. **Shadow DOM for floating assistant** — mandatory. `e.composedPath().includes(host)` for outside-click (not `contains()`).
9. **Wallpaper layering** — `body` and `#root` must have `background: transparent`. Only `html` gets a solid background.
10. **`alarms` permission** must remain in manifest (`chrome.alarms` used for focus pass re-arm).
11. **`groqKey` never in `chrome.storage.sync`** — local only. Never log it. Never include in error reports.
12. **`fastRefresh: false`** in Vite React plugin — shadow DOM breaks HMR.
13. **Pure functions in `-pure.ts` files** — no storage imports, safe to unit test without mocking Chrome.
14. **Day.js must be imported explicitly** — `import dayjs from 'dayjs'` — not a global.
15. **`removeReadLater(id)` removes by ID** (not by URL). **`markReadLaterRead(id)`** marks an item read by negating `addedAt` (e.g. `item.addedAt = -Math.abs(item.addedAt)`), which sorts the item to the end of the list. This non-obvious pattern must be preserved — do not change it to a boolean flag or deletion.
16. **`dayjs/plugin/relativeTime`** must be explicitly extended in components that use relative time strings (`components/ReadLaterSection.tsx`, `components/SessionList.tsx`): `import relativeTime from 'dayjs/plugin/relativeTime'; dayjs.extend(relativeTime)`. It is NOT globally registered.
17. **Tests** live in `tests/` and run with `pnpm test` (vitest run). The only existing test file is `tests/command.test.ts` covering `parseCommand` and `buildSearchUrl`. New pure functions in `-pure.ts` files should get tests here.

---

## 15. What Was Removed (do not re-add)

- **Clipboard history** — no code, no UI, no permissions
- **Emoji picker** — no code, no UI
- **Daily wallpaper rotation** — `WallpaperMode` has no `'daily'` variant
- **Toggle Theme** action in floating assistant — removed. Theme is set in Settings only.
- **`ungroupAllTabs()`** — removed from `lib/tabs.ts`
- **`isAiAvailable()`** — removed from `lib/router.ts`
- **`ExplainCard` component** — explain card is built inline in `content.ts`, not a separate component

---

## 16. Out of Scope for v1

Sync across devices, Firefox/Safari builds, pomodoro timers, notes, quotes, multiple AI providers, streaming responses, keyboard-shortcut customization, i18n/localization.

---

## 17. Implementation Gotchas (mistakes LLM agents commonly make)

These are specific wrong assumptions that cause bugs. Read before implementing.

1. **`store.weather` does not exist.** Wallpaper reads `store.weatherCache`. `WeatherCache` type is `{ data: unknown; fetchedAt: number }`. Do not create a `store.weather` key.

2. **`is_day` is an integer 0 or 1, not a boolean.** Always coerce: `const isDay = data.current.is_day !== 0`. Never `if (data.current.is_day)` — technically works but misleading and wrong type.

3. **`getWeatherScene` codes 56,57,66,67 → `'snow'` NOT drizzle/rain.** These are freezing codes (ice/sleet). If you map them to drizzle or rain, sunny days may appear correct but winter drizzle will show wrong background.

4. **`getWmoEntry` takes ONE argument** (just `code: number`). No `isDay` parameter. Day/night only affects scene selection (`getWeatherScene`), not icon lookup.

5. **`adviceFor` takes TWO separate arguments** (`current: CurrentWeather, daily: DailyWeather`), NOT a single `WeatherData` object.

6. **`isVideoType` takes a MIME type string**, not a `File`. Call it as `isVideoType(blob.type)`.

7. **`passExpiry` is an in-memory Map.** It is NOT persisted to storage. If the SW restarts (which Chrome does aggressively), the pass state is lost. This is intentional — do not "fix" it by moving to storage.

8. **`nudgeState` is stored in `chrome.storage.local`** directly (key `'nudgeState'`), NOT via the typed `store` object. Access with `chrome.storage.local.get('nudgeState')` and `chrome.storage.local.set({ nudgeState: ... })`.

9. **Focus pass alarm name is `focus-pass-rearm-${domain}`.** NOT `focusPassExpired-${domain}`. Getting this wrong means the alarm fires but nothing handles it.

10. **`AI_ASK_TABS` uses `chrome.scripting.executeScript`** to extract tab content — NOT the `EXTRACT_TEXT` message. The content script is bypassed for AskTabs.

11. **`restoreSession` opens a new Chrome WINDOW** (`chrome.windows.create`), not tabs in the current window.

12. **`saveSession` excludes `chrome://` URLs.** Filter them before saving.

13. **Context menus are registered in `chrome.runtime.onInstalled`**, not on every SW startup. Running `chrome.contextMenus.create` on every startup causes "item with that ID already exists" errors.

14. **`findDuplicateTabs` returns `Array<{ url: string; closeIds: number[] }>`** not a flat array of tabs. The TABS_DEDUPE handler extracts `closeIds` and passes to `closeDuplicateTabs`.

15. **Two different Fuse configs for bookmarks** — `lib/bookmarks.ts` has `title: 0.6, url: 0.2, tags: 0.2`; `BookmarksPanel.tsx` has `title: 0.6, url: 0.4` (no tags). Swapping them changes search behavior.

16. **BookmarksPanel default expanded folder is `id="1"` (Bookmarks Bar only).** Other folders (`id="2"` Other, `id="3"` Mobile) start collapsed.

17. **`callGroq` with `json: true` returns `result.obj`**, not `result.text`. In text mode, result is in `result.text`. Check mode before accessing property.

18. **`groupTabsSimple` only creates a "Misc" group if there are ≥3 solo-domain tabs.** With 2 or fewer ungrouped tabs, leave them ungrouped — do not create a tiny Misc group.

19. **Screenshot handler uses `chrome.windows.getLastFocused`**, not `chrome.tabs.query`. File as `sidekick-screenshot-YYYY-MM-DD-HH-MM.png` with the word "screenshot" in it.

20. **`dayjs/plugin/relativeTime` must be explicitly extended** in each component that uses it. It is not global. Missing this causes `.fromNow()` to throw.

21. **`@wxt-dev/module-react` is a required devDependency.** Without it, WXT's React entrypoints will not compile.

22. **The `Wallpaper` component sets `html` background, NOT `body` or `#root`.** Body and root must be `background: transparent` — otherwise the wallpaper is hidden behind a white/black box.

---

## 18. Success Definition

A brand-new user with no API key installs the extension and gets a genuinely useful new tab + tab/history search + tab manager + bookmarks panel + focus blocker in under a minute. A user who spends one extra minute getting a free Groq key at `console.groq.com` (no credit card, free tier available) flips one toggle and every relevant feature quietly becomes smarter — with nothing ever breaking if the key dies, the network drops, or the rate limit hits.
