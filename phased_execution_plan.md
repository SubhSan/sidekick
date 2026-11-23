# Phased Execution Task List — Sidekick Chrome Extension

This document outlines the phased build plan for the Sidekick Chrome Extension, mapped directly from the Product Requirement Document (PRD). Each phase is structured to be small enough to complete in a single, focused session, ending with a clean, compilable build (`pnpm build` exits with 0 and no TypeScript errors) that can be loaded unpacked into Chrome.

---

## Phase 1: Full Stub Skeleton (Everything Compiles)
*Goal: Initialize the WXT project, install dependencies, establish storage and messaging schemas, and construct stubs for all library files, components, and entrypoints so that the project compiles cleanly from day one.*

### Phase 1 Tasks:
- [ ] **1.1: Project Initialization**
  - Run `pnpm create wxt@latest sidekick --template react-ts` inside the workspace.
  - Install dependencies: `pnpm install fuse.js idb dayjs @mozilla/readability lucide-react`.
  - Install devDependencies: `pnpm install -D @types/chrome @tailwindcss/vite @vitejs/plugin-react @wxt-dev/module-react jsdom vitest @vitest/ui`.
- [ ] **1.2: Extension Configuration**
  - Replace `wxt.config.ts` contents exactly with the config specified in **§2** of the PRD.
  - Ensure all manifest permissions (`storage`, `tabs`, `tabGroups`, `sessions`, `bookmarks`, `declarativeNetRequest`, `scripting`, `activeTab`, `notifications`, `favicon`, `contextMenus`, `alarms`, `downloads`, `history`) and host permissions are fully listed.
- [ ] **1.3: Design System Base**
  - Create `assets/tailwind.css` with `@import "tailwindcss";` and define theme variables (`--fg`, `--bg`, `--muted`, `--border`, `--glass-bg`).
- [ ] **1.4: Single Source of Truth Storage**
  - Create `lib/storage.ts` implementing the full storage schema exactly as detailed in **§3**. Define all type declarations (`Theme`, `AutoThemeBy`, `SearchEngine`, `TempUnit`, `WallpaperMode`, `Settings`, `Task`, `SavedSession`, `ReadLaterItem`, `FocusEntry`, `WeatherCache`) and export the `store` object using WXT `storage.defineItem` definitions.
- [ ] **1.5: Extension Messaging Interface**
  - Create `lib/messages.ts` specifying the complete `Msg` discriminated union type, the response envelopes (`Ok`, `Err`, `Envelope`), the typed `sendMsg` caller, the background listener `registerHandler`, and the router initializer `installRouter` from **§3**.
- [ ] **1.6: Library File Stubs**
  - Create `lib/greeting.ts` with stubs for `getTimeOfDay` and `getGreeting`.
  - Create `lib/focus.ts` with stub for `getTodayISO` and `isFocusExpired`.
  - Create `lib/theme.ts` with stub for `resolveTheme`.
  - Create `lib/wallpaper.ts` with stubs for IndexedDB wrapper functions (`saveCustomWallpaper`, `getCustomWallpaper`, `deleteCustomWallpaper`, `listCustomWallpapers`), `validateWallpaperFile`, and `isVideoType` (takes a MIME type string, not a file).
  - Create `lib/weather-pure.ts` with stubs for `WMO_MAP`, `getWmoEntry` (takes 1 parameter), `adviceFor` (takes 2 parameters), `celsiusToFahrenheit`, and `formatTemp`.
  - Create `lib/weather.ts` re-exporting `weather-pure.ts` and stubbing API functions (`fetchWeather`, `getCachedWeather`, `forceRefreshWeather`, `geocodeCity`).
  - Create `lib/tasks-pure.ts` with stubs for `splitTasksSimple`, `hasSplitTrigger`, and `pruneTasks`.
  - Create `lib/tasks.ts` re-exporting `tasks-pure.ts` and stubbing CRUD operations (`addTask`, `addTasks`, `toggleTask`, `deleteTask`, `getTasks`, `pruneTasksAndSave`).
  - Create `lib/tabs-pure.ts` with stubs for `etld1`, `normalizeUrl`, and `domainToColor`.
  - Create `lib/tabs.ts` re-exporting `tabs-pure.ts` and stubbing operations (`groupTabsSimple`, `findDuplicateTabs`, `closeDuplicateTabs`, `saveSession`, `restoreSession`, `deleteSession`, `renameSession`).
  - Create `lib/bookmarks-pure.ts` with stubs for `autoTagUrl`, `extractDomainTag`, and `extractPathTag`.
  - Create `lib/bookmarks.ts` re-exporting `bookmarks-pure.ts` and stubbing operations (`autoTagBookmark`, `removeBookmarkTags`, `getBookmarks`, `searchBookmarks`, `tagAllExistingBookmarks`).
  - Create `lib/readlater.ts` with stubs for `getReadLater`, `saveReadLater`, `removeReadLater`, and `markReadLaterRead`.
  - Create `lib/command.ts` (Implement logic fully now: parsing command prefixes `t `, `f `, `b `, URL regex, and search engine link builder).
  - Create `lib/groq-pure.ts`, `lib/groq.ts`, `lib/router.ts`, and `lib/prompts.ts` containing the stubs described in **§12 (Phase 1)** of the PRD.
- [ ] **1.7: Components & Entrypoints Stubs**
  - Create `components/ThemeProvider.tsx` with a basic context provider stub that injects a default dark theme onto `<html>`.
  - Stub components `Clock.tsx`, `Greeting.tsx`, `DailyFocus.tsx`, `CommandSearch.tsx`, `TaskList.tsx`, `Wallpaper.tsx`, `WeatherCard.tsx`, `BookmarksPanel.tsx`, `RecentlyClosed.tsx`, `ReadLaterSection.tsx`, `Onboarding.tsx` with simple placeholder React renders.
  - Setup all entrypoint directories (`entrypoints/newtab/`, `entrypoints/popup/`, `entrypoints/options/`, `entrypoints/reader/`, `entrypoints/blocked/`) with boilerplate `index.html` (containing `<div id="root">`), `main.tsx` (mounting `<ThemeProvider><App /></ThemeProvider>`), and `App.tsx` (returning generic loading div).
  - Create `entrypoints/background.ts` with `defineBackground` call invoking `installRouter()`.
  - Create `entrypoints/content.ts` stub using `defineContentScript`.
- [ ] **1.8: Compilation and Installation Check**
  - Run `pnpm build` and verify that the command exits successfully with no TypeScript errors.
  - Load the generated `.output/chrome-mv3/` folder unpacked inside Chrome. Open the new tab page to verify it opens a clean blank page without console exceptions.

---

## Phase 2: New Tab Shell + Theme
*Goal: Implement the theme resolution engine, persistent settings provider, clock updates, daily focus expiration, and build the center glass layout for the new tab dashboard.*

### Phase 2 Tasks:
- [ ] **2.1: Theme Engine Implementation**
  - Implement `lib/theme.ts`: `resolveTheme` checks `settings.theme` ('light' | 'dark' | 'auto'). Auto setting checks `settings.autoThemeBy` ('system' → media query, 'time' → dark mode before 7 AM and after 8 PM).
  - Implement `components/ThemeProvider.tsx`: reads `store.settings`, invokes `resolveTheme`, sets the `data-theme` attribute on `<html>`, and watches for storage modifications.
- [ ] **2.2: Greeting Logic**
  - Implement `lib/greeting.ts`: `getTimeOfDay` and `getGreeting` returns greeting string based on hours (5–11: morning, 12–16: afternoon, 17–20: evening, 21–4: night).
- [ ] **2.3: Focus Expiration Helper**
  - Implement `lib/focus.ts`: `getTodayISO` returns `dayjs().format('YYYY-MM-DD')` (requires importing dayjs); `isFocusExpired` checks if stored dateISO is prior to today.
- [ ] **2.4: Greeting and Clock UI Components**
  - Create `components/Greeting.tsx`: reads `settings.name`, displays inline edit text box when `<h1>` is clicked, resizes dynamically using character count, and saves on blur/Enter. Update greeting string every 60 seconds.
  - Create `components/Clock.tsx`: uses a 1-second interval timer. Formats time as `HH:mm` (24h/12h based on system locale) and display date as `"dddd, MMMM D"` using Day.js.
- [ ] **2.5: Daily Focus Input**
  - Create `components/DailyFocus.tsx`: manages single-line text input. Saves `{ text, dateISO }` to `store.focus` on blur or Enter. Checks focus expiration; display yesterday's focus as input placeholder for one day, then clear.
- [ ] **2.6: Onboarding Flow**
  - Create `components/Onboarding.tsx`: overlay shown when `settings.onboardingDone` is false. Build 4 progress-dot slides (Slide 0: Welcome + Name; Slide 1: Feature Tour; Slide 2: BYOK Groq API Key input + test key validator; Slide 3: Privacy Promise + "Get started" which flags onboarding done).
- [ ] **2.7: Main Column Layout**
  - Edit `entrypoints/newtab/App.tsx` to arrange the centered column: `<Onboarding />` (if incomplete), `<Greeting />`, `<Clock />`, and `<DailyFocus />` layered inside a container styled with lighter glass properties (`rgba(0,0,0,0.25)` and `backdrop-filter: blur(12px)`).
- [ ] **2.8: Verification**
  - Run `pnpm build`. Load the extension, fill in onboarding name, type a focus item, reload the page, and verify the settings and text remain persistent.

---

## Phase 3: Wallpaper System
*Goal: Build the multi-mode wallpaper controller supporting CSS gradients, user-uploaded images/videos via IndexedDB, and procedurally animated weather particle canvases.*

### Phase 3 Tasks:
- [ ] **3.1: Wallpaper Storage Interface**
  - Implement `lib/wallpaper.ts` using `idb`'s `openDB`. Setup IndexedDB storage store `sidekick-wallpapers`.
  - Write custom wallpaper handlers: `saveCustomWallpaper` (stores blob under UUID), `getCustomWallpaper` (retrieves raw blob), `deleteCustomWallpaper`, and `listCustomWallpapers`.
  - Add validator `validateWallpaperFile` (Images ≤8MB, MP4/WebM Videos ≤50MB) and MIME-type checks `isVideoType` (takes string, not file).
- [ ] **3.2: Wallpaper Core UI**
  - Build `components/Wallpaper.tsx`: reads `settings.wallpaper.mode`.
  - Handle `'fixed'` mode: look up `fixedId` in `WALLPAPER_PRESETS` array and inject the linear-gradient string onto the HTML background property.
  - Handle `'custom'` mode: retrieve blob via UUID, generate `URL.createObjectURL`. If `isVideoType(blob.type)` is true, render fullscreen `<video autoPlay loop muted playsInline>` element; else render CSS cover image.
- [ ] **3.3: Weather Scene State Matching**
  - In `components/Wallpaper.tsx`, add `getWeatherScene` exactly as written in **§6** of the PRD.
  - Check mapping accuracy: codes 56, 57, 66, 67 must return `'snow'`, codes 80, 81, 82 must return `'rain'`, codes 0, 1 must return `'clear-*'`.
  - Read and watch `store.weatherCache` inside the component. If cache is empty, fall back to code `0`, `isDay=true` (clear-day).
- [ ] **3.4: Animated Weather Backgrounds**
  - Build `WeatherBackground` wrapper matching WMO codes to background canvas scripts:
    - **Clear Day:** Sun disk radial gradient, pulsing animation keyframe, 12 rotating rays, and атмосфер atmospheric glow.
    - **Clear Night:** 220 SVG stars (`STATIC_STARS` mapped once at module-level) with twinkling keyframes and random shooting star launches.
    - **Drizzle:** 55 slower vertical particles over two layers, with light horizontal drift.
    - **Rain:** 3 parallax layers (far, mid, near), 90 or 180 (heavy) drops, wind drift, and amber bottom wet-glow.
    - **Thunderstorm:** Rain backdrop + procedural lightning bolt polylines with stdDeviation blur filters and random double-flash triggers.
    - **Snow:** 110 flakes with varying drifts, rotation, and sizes. Add bottom ground accumulation glow.
    - **Fog:** 6 moving horizontal fog bands with customized delay, height, and opacity levels.
    - **Cloudy:** 6 parallax layers moving SVG ellipses of cloud shapes.
- [ ] **3.5: Layout Alignment & Verification**
  - Verify that `body` and `#root` styles are strictly `background: transparent`.
  - Test by manually editing the `local:weatherCache` key in DevTools to various WMO codes (e.g., 95, 71, 63) and confirm scenes update live.

---

## Phase 4: Weather Card
*Goal: Connect the Open-Meteo weather forecast and BigDataCloud reverse-geocoding APIs, implement client-side caching, and assemble the meteorological UI card.*

### Phase 4 Tasks:
- [ ] **4.1: Pure Weather Functions**
  - Implement `lib/weather-pure.ts`: populate the 27-code `WMO_MAP` flat table (no day/night sub-keys).
  - Implement `getWmoEntry(code: number)` (takes exactly 1 parameter).
  - Implement `adviceFor(current, daily)` using the exact 11 first-match rules described in **§5**.
  - Write helpers `celsiusToFahrenheit` and `formatTemp` (returns temperature suffixed with unit).
- [ ] **4.2: Weather API and Cache Client**
  - Implement `lib/weather.ts`:
    - `fetchWeather(lat, lon)`: calls the Open-Meteo forecast API requesting current parameters and daily aggregates. Returns coordinates and measurements.
    - `getCachedWeather(lat, lon)`: checks `store.weatherCache`. If timestamp is under 30 minutes, returns cached values. Otherwise fetches fresh data, updates storage, and yields results. On network failure, falls back to cache returning `stale: true`.
    - `forceRefreshWeather`: bypasses cache TTL checks.
    - `geocodeCity`: calls Open-Meteo search geocoder returning matching cities.
- [ ] **4.3: Weather Card UI State Machine**
  - Build `components/WeatherCard.tsx`: tracks state phases (`'idle'`, `'requesting'`, `'city-search'`, `'loaded'`, `'error'`).
  - Configure location acquisition: User clicks enable → trigger GPS tracker. On success, fetch the BigDataCloud reverse geocoding API client directly from the component to resolve locality name, store results in `settings.weather`, and call `loadWeather`. On geolocation error, switch phase to `city-search` allowing manual city name query.
- [ ] **4.4: Card Presentation**
  - Render the Weather card in bottom-right layout: display temperature, feels-like indicator, high/low limits, advice text, WMO weather icon, and staleness alert (WifiOff icon if data is stale). Add a Celsius/Fahrenheit toggle button which updates settings storage.
  - Set a dummy `WEATHER_GET` background handler for compatibility, but ensure the component queries cache/fetch directly.
- [ ] **4.5: Verification**
  - Build and run the project. Toggle location, search for a city manually, and verify temperature conversions function.

---

## Phase 5: Task Panel + Focus Mode
*Goal: Build the checkbox task manager, implement focus mode DOM hiding, configure dynamic chrome.declarativeNetRequest rules for site blocking, and handle the temporary bypass pass-through.*

### Phase 5 Tasks:
- [ ] **5.1: Task Splitting and Pruning**
  - Implement `lib/tasks-pure.ts`: `splitTasksSimple` (splits lists on newlines, commas, semicolons, and "and" for parts >25 chars), `hasSplitTrigger` (checks if input triggers split preview), and `pruneTasks` (deletes completed items older than 7 days).
  - Implement `lib/tasks.ts` containing the core CRUD functions `addTask`, `addTasks`, `toggleTask`, `deleteTask`, `getTasks`, and `pruneTasksAndSave`.
- [ ] **5.2: Task Panel Component**
  - Build `components/TaskList.tsx`: exports `TaskPanel` widget (`position: fixed; top: 6px; right: 148px; width: 220px`).
  - Render `null` if tasks list is empty. Style using dark glass properties (`rgba(10,12,22,0.52)` and `blur(20px)`). Add slide-in animation.
  - Implement checklist rows: checkboxes, delete trash cans, progress tracking bar, and done strike-through text styles.
- [ ] **5.3: Focus Mode Toggle UI**
  - Add Focus toggle button (`position: fixed; top: 12px; right: 56px` / `right: 20px` in Focus Mode).
  - On toggle: trigger the full-screen `sk-focus-flash` overlay animation, set `store.focusModeOn`, and send `FOCUS_APPLY` message to background.
  - Configure newtab layout: when Focus Mode is active, apply `display:none` to top bar, center column, bottom row, and bookmarks panel (only show wallpaper, centered focus text, and task panel).
- [ ] **5.4: Background Site Block Router**
  - In `background.ts`, implement `applyFocusRules`: reads `store.focusModeOn` and `store.blocklist`.
  - Clear existing dynamic rules. If focus is active, register dynamic rules using `chrome.declarativeNetRequest` (redirect blocked hostnames to `blocked.html?domain=X&returnUrl=Y`). Hash domains deterministically to create valid rule IDs.
  - Loop active tabs on enable and immediately redirect existing tabs matching blocked patterns.
- [ ] **5.5: Last Visited URL Tracker**
  - Add `chrome.tabs.onUpdated` listener in `background.ts` tracking the destination URL in a per-tab Map. Ignore `blocked.html` URLs. Handle `GET_LAST_URL` returning destination for active tab.
- [ ] **5.6: Focus Pass Bypass Alarm**
  - Implement background message handler `FOCUS_PASS`: removes the target domain DNR rule, saves an in-memory `passExpiry` Map entry (not persisted to storage), and configures a 5-minute `chrome.alarms` trigger named `focus-pass-rearm-${domain}`.
  - Alarm event listener must call `passExpiry.delete(domain)` and trigger `applyFocusRules` to re-apply the block rule.
- [ ] **5.7: Blocked Landing Page**
  - Build `entrypoints/blocked/App.tsx`: reads parameters from URL. Display today's focus text (editable), current task completion count, "Take a 5-min pass" button (triggers `FOCUS_PASS` then navigates window to destination), and "Turn off Focus Mode" button.
- [ ] **5.8: Pass Countdown Bar**
  - In `content.ts`, call `GET_PASS_STATE` on load. If active, inject a bottom-fixed banner displaying MM:SS countdown and progress line indicating pass time elapsed. Update every 1 second.
- [ ] **5.9: Verification**
  - Compile the build. Add a test site to blocklist, activate Focus, check that navigation redirects to the blocked landing page, request a pass, verify you can access the site, and ensure the site is blocked again after 5 minutes.

---

## Phase 6: Bookmarks Panel
*Goal: Create the slide-out Bookmarks tree manager, mapping nested folder chevrons, Fuse.js fuzzy searches, and custom order drag-and-drop coordinates.*

### Phase 6 Tasks:
- [ ] **6.1: Bookmarks Panel Shell**
  - Create `components/BookmarksPanel.tsx` (`position: fixed; top: 6px; left: 20px`).
  - Collapse mode: pill containing Bookmark icon, "Bookmarks" text, and total count.
  - Expand mode: panel sized at `width: 260px` with a maximum height boundary, sliding in via translation keyframes. Closable using Escape key.
- [ ] **6.2: Node Tree Mapping & Sorting**
  - Request `chrome.bookmarks.getTree()` and recursively map Chrome nodes to internal `BNode` nodes. Bookmarks bar (`id="1"`) default starts expanded; all others collapsed.
  - Implement `getOrderedChildren` merging local customized orders (`store.bookmarkOrder`) with native bookmark layouts.
- [ ] **6.3: Drag-and-Drop Reordering**
  - Attach native HTML5 drag-and-drop properties to bookmark items (no external libraries).
  - Calculate cursor coordinates during `dragOver` to render drop line indicator (`height: 2px; background: #6366f1`). On drop, save the updated sequence to `store.bookmarkOrder`.
- [ ] **6.4: Search and Favicons**
  - Embed Fuse.js search query: `keys: title 0.6, url 0.4` and threshold 0.4. When search query is entered, flat-list matches and hide folder sorting chevrons.
  - Load favicons: `https://www.google.com/s2/favicons?sz=14&domain_url=${encodeURIComponent(url)}` with Globe fallback icon.
- [ ] **6.5: Live Bookmark Observers**
  - Attach `chrome.bookmarks` event listeners (`onCreated`, `onRemoved`, `onChanged`, `onMoved`) to trigger reload.
- [ ] **6.6: Integration & Verification**
  - Mount `<BookmarksPanel />` in newtab page, hiding it when Focus mode is ON.
  - Compile and test: open panel, search bookmarks, verify drag-to-reorder saves state, and test folder expanding/collapsing.

---

## Phase 7: Command Search + Popup
*Goal: Implement command search parser, tab grouping/deduplication algorithms, and construct the 5-tab popup extension interface.*

### Phase 7 Tasks:
- [ ] **7.1: Pure Tab Actions**
  - Implement `lib/tabs-pure.ts`: `etld1` (extracts domain base), `normalizeUrl` (strips hashes, trailing slashes, and UTM queries), and `domainToColor` (consistent hue generator).
- [ ] **7.2: Tab Operations**
  - Implement `lib/tabs.ts`:
    - `groupTabsSimple`: buckets tabs by eTLD+1. Domains with ≥2 tabs form a group. Solo-domain tabs are grouped into "Misc" only if solo-domain tab count is ≥3.
    - `findDuplicateTabs`: returns list of matching normalized URLs and duplicate tab IDs.
    - `closeDuplicateTabs`: closes matching duplicate tab IDs.
    - `saveSession`: saves tabs list (ignoring `chrome://` URLs).
    - `restoreSession`: restores tabs by launching a new window (`chrome.windows.create`).
- [ ] **7.3: Bookmark Tagging**
  - Implement `lib/bookmarks-pure.ts` (`autoTagUrl` extracting domain and path, stripping stopwords).
  - Implement `lib/bookmarks.ts` (`autoTagBookmark`, `removeBookmarkTags`, cache `getBookmarks` with 5-minute TTL, and `searchBookmarks` using Fuse.js weights: `title: 0.6, url: 0.2, tags: 0.2`).
- [ ] **7.4: Command Search Box**
  - Implement `components/CommandSearch.tsx`: matches inputs to `parseCommand` prefixes: `t ` (add task), `f ` (set focus), `b ` (triggers bookmark dropdown showing Fuse.js results, flattening bottom border radius when dropdown is open).
  - Web searches fall back to google/duckduckgo/bing query templates. Add carousel hints rotating every 5 seconds.
- [ ] **7.5: Popup Navigation Shell**
  - Build `entrypoints/popup/App.tsx` (`minWidth: 340, maxWidth: 400, maxHeight: 580`) with a 5-tab navigation bar: Tabs, Bookmarks, Ask, Focus, Settings.
- [ ] **7.6: Popup Core Pages**
  - **Tabs:** Fuse.js search, "Group tabs" trigger, "Close duplicates" preview modal, saved sessions manager.
  - **Bookmarks:** Fuse.js query search displaying results list.
  - **Ask:** simple label prompting AI settings enable.
  - **Focus:** Blocklist input validator (validates formatted domains via regex, strips https/www), toggle button (red when ON).
  - **Settings:** General preferences, weather settings, Groq API key mask (`first4 + '••••••••' + last4`), and test key validation button.
- [ ] **7.7: Router Observers**
  - Add service worker handlers: `TABS_GROUP`, `TABS_DEDUPE`, `SESSION_SAVE`, `SESSION_RESTORE`, `KEY_TEST`.
  - Add `chrome.contextMenus` right-click hooks ("Save to Read Later", "Open in Reading Mode") on page load.
- [ ] **7.8: Verification**
  - Compile the build. Test command search prefixes, open popup, add domains to blocklist, group tabs, and save a session to confirm.

---

## Phase 8: Content Script + Floating Assistant + Reader
*Goal: Code the content script injecting shadow DOM elements, assemble the floating assistant toolbar, and design the reading mode layout page.*

### Phase 8 Tasks:
- [ ] **8.1: Read Later Storage Handler**
  - Implement `lib/readlater.ts`: CRUD helpers on `store.readLater`. `markReadLaterRead` must negate the `addedAt` timestamp to push read entries to the bottom of the list.
- [ ] **8.2: Content Script Shadow DOM Mount**
  - Implement `entrypoints/content.ts` creating a shadow DOM mount host. Inject Tailwind styles inside shadow root using `<style>` tags.
- [ ] **8.3: Floating Panel Actions**
  - On page `mouseup`, if text is selected, render the floating toolbar. Auto-collapse panel after 4000ms inactivity. Snaps to screen edges on drag.
  - Wire actions:
    - **Read Later:** Saves current page URL and title along with first ~40 words snippet.
    - **Reading Mode:** Sends `OPEN_READER` to background.
    - **Bookmark:** Sends `BOOKMARK_PAGE` (checks duplicates first to prevent duplicate bookmarks).
    - **Group / Dedupe:** Calls respective tab actions.
    - **Screenshot:** Calls background `SCREENSHOT` handler. Captures visible tab, builds filename `sidekick-screenshot-YYYY-MM-DD-HH-MM.png`, and downloads.
- [ ] **8.4: Selection and Jargon Tooltips**
  - Show "Explain Selection" popup near mouse pointer on selection.
  - Alt+Hover jargon definition tooltip: triggers after hovering word for 600ms. Check word against `COMMON_WORDS` Set (~120 words) to ignore common vocabulary. Tooltips show "Enable AI Mode" alert if AI settings are disabled.
- [ ] **8.5: Reader Page Layout**
  - Build `entrypoints/reader/App.tsx`: retrieves content from storage slots.
  - Display page: includes font selector (serif/sans-serif), text-sizing slider, estimated reading time, details, and return page link.
- [ ] **8.6: Page Extraction Communicators**
  - Add background listener for `OPEN_READER`: requests content script to query `@mozilla/readability`. If readability fails or returns under 500 characters, returns error. On success, saves content inside storage slot `reader-slot-N` and launches reader page.
  - Add `EXTRACT_ARTICLE`, `EXTRACT_TEXT`, and `GET_EXCERPT` listeners in content script.
- [ ] **8.7: Verification**
  - Compile build. Select text on a page to verify floating toolbar, test reading mode extraction, save a link to Read Later, and check screenshot download.

---

## Phase 9: AI Layer
*Goal: Configure Groq API integrations, establish fallback routing rules, write prompt templates, and link upgradeable features to AI logic.*

### Phase 9 Tasks:
- [ ] **9.1: Groq API Client**
  - Implement `lib/groq-pure.ts` containing the standard `MODELS` constants ('quality' and 'fast'), `AI_ERROR_STRINGS` error mappings, and JSON cleanup regex functions.
  - Implement `lib/groq.ts`: `callGroq` fetches Groq completions under a 20-second timeout. Hardcode temperature to `0.3`. Add auto-retry handlers for status codes 429 and 5xx. Parse `retry-after` header fields.
  - Implement `testGroqKey`: query models endpoint to validate API key.
- [ ] **9.2: Feature Fallback Router**
  - Implement `lib/router.ts`: `routeFeature` checks `settings.aiMode` and key status. On error, falls back to non-AI implementation and triggers a toast notification showing the error.
- [ ] **9.3: Prompt Repository**
  - Implement `lib/prompts.ts`: store all prompt system and user templates for explanation, jargon, splits, tag, group, summary, and tab query operations (ensure NO prompts are declared inline in files).
- [ ] **9.4: AI Logic Handlers**
  - Implement message handlers in `background.ts`:
    - `AI_SPLIT`: queries fast model, parses JSON, and falls back to pure split if API fails.
    - `AI_GROUP`: categorizes up to 60 tabs, returns structured labels, and falls back to simple grouping on failure.
    - `AI_TAG`: generates 1–3 topic tags via Groq.
    - `AI_QUERY_EXPAND`: expands search queries for bookmarks search.
    - `AI_EXPLAIN` / `AI_JARGON` / `AI_SUMMARIZE`: returns explanation/definition/summary. If AI Mode is OFF, returns error.
    - `AI_ASK_TABS`: map-reduce processing. If combined text is under 12,000 characters, runs single completion. Otherwise, maps tabs via fast model to filter irrelevant tabs, and reduces relevant segments via quality model.
- [ ] **9.5: Verification**
  - Compile the build. Insert a valid Groq key, enable AI Mode, verify key testing returns success, and test split tasks, text explanation, and jargon lookups.

---

## Phase 10: Polish + Edge Cases
*Goal: Set up tab nudge notifications, load recently closed tabs list, connect manual wallpaper upload inputs, and execute clean-room verification.*

### Phase 10 Tasks:
- [ ] **10.1: Too-Many-Tabs Nudge**
  - Implement tab count observer in `background.ts`: on tab create/remove, if tab count exceeds settings threshold and hasn't notified on this threshold yet, dispatch a Chrome notification.
  - Store nudge state directly in `chrome.storage.local` under key `nudgeState`. Notification has CTA button "Group them" which triggers `groupTabsSimple()`.
- [ ] **10.2: Recently Closed Panel**
  - Implement `components/RecentlyClosed.tsx`: loads 8 closed tabs using `chrome.sessions.getRecentlyClosed`. Return null if empty. Add restorer action.
- [ ] **10.3: Wallpaper Upload UI**
  - Add manual upload input to settings tab. Wire validation and save to IndexedDB.
- [ ] **10.4: Edge Case Polish**
  - Implement error boundary fallback styling, custom scrollbars, and toast animations.
  - Check cross-cutting rules: no em dashes (`—`), shadow DOM composite path checks, and correct import formats (ensure relativeTime plugin is explicitly extended in Day.js components).
- [ ] **10.5: Automated & Manual Testing**
  - Run `pnpm test` (verify vitest tests compile and run).
  - Perform a complete clean install test (onboarding → focus rules → bypass passes → AI actions) to verify extension integrity.
