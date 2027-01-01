# CLAUDE.md — Seven 7s

This document is a complete specification of the **Seven 7s** web game. It is written so that an AI coding agent (or a human developer) can rebuild the project from scratch without needing any additional context.

---

## 1. Project Overview

**Seven 7s** is a browser word puzzle inspired by Wordle. The player must guess seven hidden 7-letter words that all share one "common letter", using feedback from each guess to narrow down the answers. The whole game is static HTML/CSS/JS — no build step is required to play — and a small Firebase Firestore backend stores the daily leaderboard.

### Core concept

- A hidden "common letter" (e.g. `e`) is shown to the player.
- Seven (or eight) secret words all contain that letter. In **Daily** mode, it is always seven 7-letter words; in **Practice** mode, the player can choose seven 7-letter words or eight 8-letter words.
- The player types guesses. Every guess must be a valid dictionary word of the current length and must contain the common letter.
- Feedback is shown per row (one row per secret word):
  - Letters in the correct position turn **green** inside the row.
  - Letters that belong to that row's secret word but in the wrong position are listed **yellow** to the right of the row, in a compact grid (no positional info given).
  - Below each column, **red** letters show letters that have been guessed somewhere as yellow but which are not correct in that particular column.
  - The on-screen keyboard colors tell the player which letters are still useful.

### Modes

There are **four** top-level modes, exposed as buttons in `.mode-toggle`. Daily, Daily Hard, and Past 7 share one game day: the Pacific calendar date, rolling over at **1:00 AM Pacific Time** (`America/Los_Angeles`). Practice is not tied to that clock.

- **Daily** — the classic daily puzzle. Same for everyone on a given date. Uses the *Common 5k* word list (`WORDS.slice(0, 5000)`). Seed is a hash of the local date string. Scores submit to the `daily_scores` Firestore collection. A scoreboard sidebar shows today's finishers. From `2026-11-19` on, offensive words are removed from the secret-word pool (see §5.4); they can still be guessed.
- **Daily Hard** — a **second, independent** daily puzzle that uses the **full** 7-letter WGPO list (`WORDS`), including rare words excluded from the Common 5k list. The same offensive-word exclusion applies to its secret pool from `2026-11-19` on. Has its own leaderboard in a separate Firestore collection `daily_scores_wgpo`. Uses a different seed (`date + ':wgpo'`) and **is guaranteed to have a different common letter from the classic Daily on the same date** — the picker explicitly excludes the classic daily's letter from its alphabet search. (Internal identifier is `'wgpo'` everywhere — variant id, collection name, seed salt, DOM element ids, function names — to stay backward-compatible with existing data from when the mode was called "Daily WGPO". Only the display label changed.)
- **Practice** — infinite random puzzles. The player chooses word length (7 or 8) and a difficulty:
  - *Common* — 5k most frequent words by usage.
  - *Probable* — 5k "most probable" words by Scrabble-tile likelihood.
  - *All* — full WGPO word list.
- **Past 7** — read-only gallery of the seven preceding daily puzzles (yesterday back through seven days ago). A sub-toggle at the top of the section switches between the classic **Daily** and the **Daily Hard** history — the two can be reviewed independently and are backed by the two separate Firestore collections. **Yesterday** is featured on the left as a full **Top Ten** leaderboard (identical columns/sort to the live puzzle page; clicking any clean hint-free solve replays it); the other six days (2–7 days ago) each appear as a card with its common letter (unique per variant) and the best solve's stats. Clicking a card opens a **move-by-move viewer** of that player's guesses: the board is redrawn for each step and the cells/letters that the currently-viewed guess produced are visually highlighted (bright glow + pop animation). The viewer is step-based (no real-time playback) — just `◀` and `▶` arrow buttons with a `step / total` counter, keyboard `←` / `→` shortcuts, and a side log listing `mm:ss  WORD` for every guess; clicking any guess in the log jumps to the board state right after it. Unfinished rows also show the current guess's letters as faded "ghosts" so the viewer can see where each letter landed, whether it became a green, a yellow, or was pruned.

---

## 2. File layout

```
seven_game/
├── index.html              # single-page UI
├── style.css               # all styling (also serves admin.html)
├── script.js               # all game logic (vanilla JS, globals, no modules)
├── firebase-config.js      # Firebase init + config (public keys only); shared by index.html and admin.html
├── admin.html              # private admin dashboard (NOT linked from index.html)
├── admin.js                # admin logic: Google sign-in, session list, full guess replay, CSV export
├── firestore.rules         # informational copy of recommended Firestore security rules (NOT auto-deployed)
├── words.js                # const WORDS = [...]   7-letter lexicon, ordered by usage freq
├── offensive-secrets.js    # words never chosen as Daily / Daily Hard secrets; still valid guesses
├── game-day.js             # shared Pacific game-day clock (rolls at 1:00 AM America/Los_Angeles)
├── words8.js               # const WORDS8 = [...]  8-letter lexicon, ordered by usage freq
├── scrabble_ranks.js       # const SCRABBLE_RANKS = [...]  parallel array of "probability" ranks
├── scrabble_ranks8.js      # const SCRABBLE_RANKS8 = [...] parallel array for WORDS8
├── en_full.txt             # (gitignored) English frequency list; one "word count" per line
├── scripts/
│   └── build-words8.mjs    # regenerates words8.js + scrabble_ranks8.js from a WOW lexicon + en_full.txt
├── README.md
├── LICENSE
└── .gitignore              # ignores en_full.txt and node_modules/
```

There is no `package.json` — the game ships as plain static files. The only Node script (`build-words8.mjs`) uses ES-module syntax and Node's built-in `fs` / `path` / `url`; no dependencies are needed.

### Word list format

- `WORDS` and `WORDS8` are JavaScript arrays of lowercase strings of length 7 and 8 respectively, **sorted by descending usage frequency** (most common first). Tied frequencies break alphabetically. The first 5,000 entries are considered "Common".
- `SCRABBLE_RANKS[i]` / `SCRABBLE_RANKS8[i]` is the "probability rank" (1 = most probable) of the word at the same index of `WORDS` / `WORDS8`. Probability is computed as the sum of `log(tileCount[letter])` across the word, using standard English Scrabble tile counts (98-tile distribution, blanks omitted). See `scripts/build-words8.mjs` for the exact algorithm.
- `en_full.txt` is a large whitespace-separated `word<space>count` file used only for ordering by usage frequency at build time.

---

## 3. HTML structure (`index.html`)

One page, one `<body>`. Major elements, in order:

1. **Mode toggle** (`.mode-toggle`) with four buttons in order: `#mode-daily` ("Daily"), `#mode-daily-wgpo` ("Daily Hard"), `#mode-practice` ("Practice"), `#mode-past7` ("Past 7"). The active one has the `.active` class. Only the first and last buttons have rounded outer corners; all non-first buttons share a left border with their neighbour (`border-left:none`). `.mode-toggle` uses `flex-wrap: wrap` so the row still fits on narrow phones, with reduced button padding under a `@media (max-width: 500px)` breakpoint.
2. **`.main-wrapper`** containing:
   - **`.container`** — the playfield. Inside:
     - `<h1>Seven 7s</h1>`
     - Tagline paragraph with `#game-tagline-text` span and a `#rules-link` (`<a href="#">Rules</a>`).
     - **`#controls`** (hidden unless in practice mode) — `#practice-word-length` select (7/8), `#difficulty` select (common/probable/all), `#new-game-btn`.
     - **`#game-play-area`** — wrapper around all live-game UI (hidden in Past 7 mode via `display:none`). Contains, in order:
       - **`.game-header`**:
         - `#common-letter-display` → "Common Letter: `<span id="common-letter">`".
         - `.game-header-right` containing `#guess-count-display` (`Guesses: <span id="guess-count">0</span>`), and `#timer-display` with `<span id="timer">00:00</span>` plus a `#pause-btn` (`⏸` / `▶`).
       - **`.board-wrap` (#board-wrap)** containing `#game-board` and a `.fireworks-overlay` `#fireworks-overlay`.
       - **`.column-feedback-row` (#column-feedback-row)** with `#column-feedback` + a `.column-feedback-spacer` so columns align with letter-boxes above them (there's a trailing spacer matching the yellow-feedback grid's width).
       - **`.input-area`** with `#guess-input` (text input, maxlength initially 7, `inputmode="none"` so the on-screen keyboard appears instead of the OS one, `autocomplete="off"`, `spellcheck="false"`) and a `#guess-btn`.
       - **`.hint-area`** with `#green-hint-btn` (showing `Green Hint (<span id="green-hint-count">0</span>)`) and `#yellow-hint-btn` (showing yellow count).
       - `#message` — transient error/info line.
       - **`#keyboard`** — three `.keyboard-row`s containing `.key` buttons with `data-key` attributes: Q-W-E-R-T-Y-U-I-O-P, A-S-D-F-G-H-J-K-L, ENTER (`.key.wide data-key="Enter"`) + Z-X-C-V-B-N-M + Backspace (`.key.wide data-key="Backspace"` rendered as `⌫`).
     - **`#past7-section`** (hidden except in Past 7 mode) — contains:
       - `<h2 class="past7-title">Past 7 Days</h2>` and `.past7-subtitle` paragraph.
       - `.past7-variant-toggle` — a two-button sub-toggle (`#past7-variant-common` labelled "Daily", `#past7-variant-wgpo` labelled "Daily Hard") that flips the grid between the classic Daily history and the Daily Hard history. The active button has `.active`.
       - `#past7-grid.past7-grid` — a CSS-grid rendered by JS: yesterday's full **Top Ten** leaderboard panel (`.past7-leaderboard`) pinned to the left column spanning both rows, and the six older days as `.past7-card` tiles filling cols 2-4 (days 2·3·4 top, 5·6·7 bottom). On narrow screens (`max-width:760px`) the leaderboard stacks full-width on top and the six cards fall below in a 2-column grid.
       - `#past7-replay.past7-replay.hidden` — the replay panel, shown when a card is clicked. Contains `#past7-back-btn`, `#past7-replay-header`, and a `.past7-replay-body` with a horizontal `.past7-replay-stage` row — inside that, the vertical stepper `#past7-replay-controls` (stacked top-to-bottom: `#past7-replay-prev` (`▲`) · `#past7-replay-step` counter · `#past7-replay-next` (`▼`)) sits to the **left** of `#past7-replay-board`. Below the stage sit the hint paragraph and `ul#past7-replay-log.past7-replay-log`.
   - **Sidebars** (outside `.container` but inside `.main-wrapper`):
     - `#sidebar-history` (`.sidebar.history`, only visible in practice mode, `display:none` by default) containing `<h3>Guess History</h3>` and `<ul id="guess-history">`.
     - `#sidebar-scoreboard` (`.sidebar`, only visible in daily mode) contains, in order: a `#daily-view-toggle-btn` (hidden until the puzzle is complete), a `#scoreboard-block` wrapper holding `<h3>Today's Top Ten</h3>` (rewritten to `"Today's Tough Top Ten"` for Daily Hard) + `#scoreboard-list`, and a `.daily-history-section` (`#daily-history-section`) with `<h4 id="daily-history-title">Your Guesses</h4>`, a hidden `#daily-review-hint` paragraph, and `<ul id="daily-guess-history">`. The sidebar has **three** layouts driven by `updateDailySidebarView()` (see §5.13b): during play only the guess list shows (leaderboard hidden); after completion the default view shows the leaderboard + a "Review your game" button; toggling that button enters a move-by-move review where the leaderboard is hidden and the guess list becomes an interactive stepper and the button reads "Today's Top Ten".
3. **Nickname Modal** `#nickname-modal` (`.modal-overlay.hidden` by default): `.modal-content` containing `<h2>Puzzle Complete!</h2>`, a prompt, `#nickname-input` (maxlength 20), and `#nickname-save-btn`.
4. **Splash/Rules Overlay** `#splash-overlay` (visible initially; click-anywhere dismisses) containing an `#splash-content` block with the rules (see section 7) and a link to the WGPO official word list.
5. **Script tags**, in this order:
   ```html
   <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
   <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>
   <script src="words.js?v=2"></script>
   <script src="scrabble_ranks.js?v=2"></script>
   <script src="offensive-secrets.js?v=2"></script>
   <script src="game-day.js?v=2"></script>
   <script src="firebase-config.js?v=2"></script>
   <script src="script.js?v=2"></script>
   ```
   `words8.js` and `scrabble_ranks8.js` are **not** preloaded — they are fetched on demand by `script.js` the first time the user switches to 8-letter practice mode (see §5). The dynamic loader also appends `?v=${ASSET_VERSION}` to those filenames.

**Cache-busting.** GitHub Pages serves static assets with a multi-minute `Cache-Control`, so without query-string versioning browsers will happily run a new `index.html` against a stale cached `script.js` — which presents as "button X exists but does nothing" (its click listener lives in the newer JS that never downloaded). To prevent this, every local asset URL carries `?v=N`, and `script.js` defines a matching `const ASSET_VERSION = 'N'`. **On every release, bump both**: the suffix on all `<link>` / `<script>` tags in `index.html` and the `ASSET_VERSION` constant at the top of `script.js`.

---

## 4. Styling rules (`style.css`)

Palette and key metrics (match exactly for a faithful rebuild):

- Background: `#f0f0f0`; card background `white` with `border-radius:8px`, box-shadow `0 4px 6px rgba(0,0,0,0.1)`.
- Primary blue: `#007bff` / hover `#0056b3`. Accent greens and yellows match Wordle:
  - Correct / green: `#6aaa64`
  - Yellow (wrong position): `#c9b458`
  - Red column feedback: `#d9534f` on light red `#fde8e8` background with `border-radius:4px`.
  - Cyan (keyboard "finished but still in unresolved rows"): `#06b6d4` / hover `#0891b2`.
  - Black (keyboard "letter no longer useful"): `#3a3a3c`.
- Letter boxes are `40px × 40px`, `border:2px solid #ccc`, `font-size:22px`, uppercase. In 8-letter mode (`#game-board[data-word-len="8"] .letter-box`) they shrink to `34×34` with `font-size:18px`.
- `.word-row` is flex, `gap:5px`. Each row has a `.wrong-position-feedback` block to the right: a `40px`-wide CSS grid (`grid-template-columns: repeat(3, 1fr); grid-template-rows: repeat(2, 1fr)`), yellow text, uppercase. In 8-letter mode it widens to 48px and uses a 4-column grid.
- `.col-feedback` matches letter-box width (40 / 34 px), red uppercase letters in a 2-column grid with tight line-height and negative letter spacing so up to ~6 letters can fit.
- On-screen keyboard: three rows of `.key` buttons. Normal key `max-width:45px`, `padding:15px 5px`, `font-size:1.2em`, `background-color:#d3d6da`, `color:black`; `.key.wide` (Enter / Backspace) `max-width:65px`. States add classes `black`, `green`, `yellow`, `cyan`. Below 400px viewport, key padding/font shrinks.
- `.fireworks-overlay` is absolutely positioned over the board, with particles animated via `@keyframes firework-particle` (translate + scale to 0 over 0.42s). Honors `prefers-reduced-motion`.
- **Responsive**: at `max-width:900px`, `.main-wrapper` becomes `flex-direction: column` so sidebars stack below the playfield. At `min-width:1100px` the layout flips into a *wide* mode: `.main-wrapper`'s max-width grows to `1400px`, `.container`'s to `940px` with a **min-width of 860px** so the side-by-side keyboard cannot be squeezed, and `#sidebar-scoreboard` is 400px to fit the career-stat columns. `#game-play-area` becomes a 2-column CSS grid (`grid-template-columns: minmax(360px, 1fr) auto`) with named areas `header / board / colfeed / input / hint / msg` stacked in the left column and a single `keyboard` area that **spans all six left rows**. `#keyboard` sets `width:460px; max-width:100%; margin:0; align-self:center` so the on-screen keyboard sits alongside the board, vertically centered against the entire left stack — this lets the whole game (board + keyboard + Top Ten) fit on a 13" MacBook (1440×900 effective) without clipping. If the viewport is too narrow for pane + 400px sidebar, flex-wrap drops the sidebar below. Between 901px and 1099px viewport width, the layout stays the original stacked column-of-rows. Past 7 mode is unaffected because `#past7-section` is a sibling of `#game-play-area`, not a child of it.
- **Definition tooltip** (`.def-tooltip`) floats above completed rows on hover (max 250px wide, `z-index:100`, fade in/out). The guess-history items use an analogous `.guess-tooltip` that appears to the left (`right:100%`).
- **Splash overlay** is `position:fixed; inset:0; background:rgba(0,0,0,0.6); z-index:2000`, scrollable, dismissed by click.
- **Nickname modal** uses `.modal-overlay` (fixed, z-index 3000) and `.modal-content` centered card.
- Always reserve horizontal space with `body { padding: env(safe-area-inset-*) }` and use `-webkit-text-size-adjust:100%` so mobile Safari does not rescale.

---

## 5. Game logic (`script.js`)

Single vanilla JS file, no modules, all globals on `window`. Firebase-compat SDK is used through the global `firebase` object.

### 5.1 Global state

```js
let secretWords = [];        // length = wordLen; the hidden words
let commonLetter = '';       // single char shared by all secret words
let revealedLetters;         // wordLen × wordLen array of '' or the letter (green cells)
let wrongPositionLetters;    // wordLen strings; each is the sorted unique yellow letters for row i
let columnRedLetters;        // wordLen strings; each is the red-in-this-column letters
let guesses = [];            // array of lowercase guessed strings
let guessLog = [];           // [{word, t}] — elapsed seconds when each guess was made
let gameOver = false;
let startTime, timerInterval;
let pausedElapsed = 0, paused = false;
let greenHintCount = 0, yellowHintCount = 0;
let gameMode = 'daily';      // 'daily' | 'daily_wgpo' | 'practice' | 'past7'
let currentDailyVariant = 'common'; // 'common' | 'wgpo' — which daily leaderboard/collection to use
let dailySubmitted = false;  // whether the user already submitted a score today (for the current variant)
let finalElapsedSeconds = 0;
let secondarySortKey = 'guesses';  // 'guesses' | 'time' | 'streak' | 'best' | 'quarter'
let wordLen = 7;             // 7 or 8
let fireworksTimerId = null, fireworksEpoch = 0;
let words8LexiconLoadPromise = null;
let probableWordListCache = null, probableWordListCache8 = null;
let definitionsCache = {};

// Past 7 mode + replay state (see §5.14)
let past7Variant = 'common'; // 'common' | 'wgpo' — which daily flavor the grid is showing
let past7Days = [];          // [{date, letter, secrets, bestScore, loaded, variant, leaderboardScores, leaderboardLoaded}]; index 0 = yesterday
let past7LeaderboardSortKey = 'guesses'; // secondary sort for yesterday's Top Ten panel
let replaySecrets = [];
let replayCommon = '';
let replayRevealed, replayWrongPos, replayColumnReds;
let replayGuesses = [];
let replayLog = [];          // [{word, t}] sorted by t ascending
let replayStep = 0;          // index of next guess to apply (i.e. how many have been played)
let replayDiff = null;       // {newGreens, newYellows, newReds, guessWord} — what the most recent step produced
let currentReplayDayIdx = -1;
```

### 5.2 Lazy 8-letter lexicon loading

- `appendLexiconScript(src)` dynamically inserts a `<script src>` tag, returning a Promise that resolves on `onload` / rejects on `onerror`. It caches by an id derived from `src` so calling twice is a no-op after load.
- `ensureWords8LexiconLoaded()` returns a cached Promise that sequentially loads `words8.js` then `scrabble_ranks8.js`. If `WORDS8` and `SCRABBLE_RANKS8` are already defined it resolves immediately.
- `getActiveLexicon()` returns `WORDS8` if `wordLen === 8` else `WORDS`. `getActiveRanks()` similarly. The helper functions `getProbableWordList()` / `getProbableWordList8()` return the 5,000 words with the lowest Scrabble rank (most probable), cached on first call.

### 5.3 Seeded RNG for daily puzzles

- `mulberry32(seed)` — standard 32-bit PRNG returning `() => float in [0,1)`.
- The game day is **not** the viewer's local date. `game-day.js` (loaded by both `index.html` and `admin.html`) defines `gameDayString(now)` and `shiftGameDay(dateStr, deltaDays)`. `gameDayString` formats `now` in `America/Los_Angeles` and, when that wall-clock hour is before `01`, steps back one calendar day. So the worldwide reset is **1:00 AM Pacific**, including across PST/PDT. `getTodayString()` returns that `YYYY-MM-DD`. Admin `todayString()` calls `gameDayString` directly. The string is still the puzzle seed and the Firestore `date`; a given date still reconstructs the same puzzle.
- `getDailySeed()` hashes `getTodayString()` via `seedForDateStr`.
- While a Daily or Daily Hard session is open, `activeGameDate` is the day it was loaded for. Saves, live-guess logs, the leaderboard query, and score submit use that date, so a guess made as the clock passes 1:00 AM is still filed on the puzzle being played. `refreshIfGameDayRolled()` (every 30s, and when the tab becomes visible) saves that in-progress daily under `activeGameDate`, then reloads Daily, Daily Hard, or Past 7 onto the new game day. It waits if the nickname modal is open. Practice is not reloaded.

### 5.4 Word picking

The pure primitive is `pickPuzzle(rng, wordList, wordCount, excludeLetter, minHamming, excludeWords) → {letter, secrets}` (`minHamming` defaults to 2; `excludeWords` defaults to null):

1. Build an array of 26 indices 0–25 and Fisher–Yates shuffle it with `rng`.
2. For each letter in that shuffled alphabet (skipping `excludeLetter` if given), filter `wordList` for words containing it. The first letter for which `candidateWords.length >= 50` becomes the puzzle's common letter; its filtered list becomes the candidate pool.
3. Pick `wordCount` words from the pool without replacement by repeatedly `splice`-ing a random index using `rng`. A drawn word in `excludeWords` is discarded and never selected (and is not eligible for the fallback below). When `minHamming > 1`, a drawn word is **skipped** (removed from the pool, not selected) unless it differs from every already-picked secret in at least `minHamming` positions (Hamming distance). This keeps spelling variants like `analyze` / `analyse` from both appearing. If the pool is exhausted short of `wordCount` (pathological), leftover skipped words fill the remaining slots so the puzzle still has `wordCount` unique secrets. Passing `excludeWords = null` adds no extra branch that changes the draw, so old puzzles stay bit-identical.
4. Returns `{letter, secrets}`. Never mutates globals.

Helpers: `hammingDistance(a, b)` counts positions that differ; `differsFromAllBy(word, others, minPositions)` is the pairwise check. `PAIRWISE_HAMMING_FROM_DATE = '2026-09-20'` and `minSecretHammingForDate(dateStr)` return `2` on/after that date and `0` before it, so historical daily puzzles reconstruct bit-identically (the unconstrained draw consumes the same RNG sequence).

`pickWordsWithRng(rng, wordList)` is a thin back-compat wrapper that calls `pickPuzzle` (default `minHamming = 2`) and writes the results into the `commonLetter` / `secretWords` globals. It's used by Practice mode only. Practice does **not** apply the offensive-word filter below.

**Offensive secrets.** `offensive-secrets.js` (loaded by both `index.html` and `admin.html`) defines `OFFENSIVE_SECRET_WORDS` and `offensiveSecretsForDate(dateStr)`. The set is exact-match slurs, strong profanity, and explicit sexual vocabulary. Those words stay in `WORDS`, so `handleGuess` still accepts them. On and after `OFFENSIVE_SECRETS_FROM_DATE` (`2026-11-19`), `puzzleForDate` / `puzzleWgpoForDate` pass that set as `excludeWords`, so a drawn secret is discarded instead of selected. The common-letter search is unchanged, and a day whose seven secrets would not have included a listed word keeps those exact secrets — only a draw that actually hits the set consumes an extra pick. Dates before the cutoff pass `null`, so already-published puzzles, including days already underway in timezones ahead of Pacific when the filter shipped, reconstruct bit-identically. Practice does not pass the set.

**Daily variants.** The two daily puzzles are derived by:
- `puzzleForDate(dateStr)` → `pickPuzzle(mulberry32(seedForDateStr(dateStr)), WORDS.slice(0,5000), 7, null, minSecretHammingForDate(dateStr), offensiveSecretsForDate(dateStr))` — the **classic Daily**. The seed algorithm is the unchanged `seedForDateStr(dateStr)` so that `Past 7 → Daily` can still reconstruct every historical `daily_scores` puzzle exactly. Dates before `2026-09-20` pass `minHamming = 0` for the same reason. Dates before `2026-11-19` pass `excludeWords = null`.
- `puzzleWgpoForDate(dateStr)` → first computes the classic daily's letter for the same date, then returns `pickPuzzle(mulberry32(seedForDateStr(dateStr + ':wgpo')), WORDS, 7, classic.letter, minSecretHammingForDate(dateStr), offensiveSecretsForDate(dateStr))` — the **Daily Hard**. Using the `':wgpo'` suffix gives a completely different alphabet shuffle; passing `classic.letter` as `excludeLetter` guarantees the Hard daily's common letter is **never** the same as classic Daily's on the same day. (Function and seed-salt names keep the `wgpo` token — they're internal identifiers from when the mode was called "Daily WGPO" and must stay stable so existing `daily_scores_wgpo` puzzles still reconstruct correctly.) The same date cutoff applies to `excludeWords`.
- `puzzleForDateVariant(dateStr, variant)` is the single dispatcher used by both the live game init and Past 7.

**Daily init.** `initDailyGame()` and `initDailyWgpoGame()` are thin aliases for `initDailyVariant('common'|'wgpo')`, which:

1. Sets `currentDailyVariant = variant` and `wordLen = 7`.
2. `resetGameState()` (clears arrays, timer, history, keyboard).
3. Reads `localStorage.getItem(dailySubmittedKey(variant, todayStr))` into `dailySubmitted` — that key is `"daily_submitted_"+YYYY-MM-DD` for classic and `"daily_submitted_wgpo_"+YYYY-MM-DD` for Daily Hard, so submissions for the two variants are tracked independently.
4. Calls `puzzleForDateVariant(todayStr, variant)`, copies the result into `commonLetter` + `secretWords`.
5. Calls `updateScoreboardHeading(variant)` which rewrites the sidebar title between `"Today's Top Ten"` and `"Today's Tough Top Ten"`.
6. Renders the board, calls `fetchLeaderboard()` (which picks the right collection via `currentDailyVariant`), and focuses the input.

`initGame()` (practice) is async. It reads `#practice-word-length` and, if 8, awaits `ensureWords8LexiconLoaded()` while showing a loading message. Then it picks the active word list based on `#difficulty` (common = first 5k, probable = 5k lowest Scrabble rank, all = full list), and calls `pickWordsWithRng(() => Math.random(), currentWordList)` so practice uses the same picker (including the Hamming ≥ 2 pairwise constraint) as daily, just unseeded. If no letter has ≥50 candidates `pickPuzzle` falls back to `e` (or `a` if `e` was excluded).

### 5.5 Guess handling

`handleGuess()` validates the input in this exact order, with `showMessage` for errors:

1. `guess.length !== wordLen` → "Guess must be exactly N letters." (reject_reason `'wrong_length'`)
2. `!getActiveLexicon().includes(guess)` → "Not a valid word in the list." (`'not_in_lexicon'`)
3. `!guess.includes(commonLetter)` → "Word must contain the common letter: X" (`'missing_common_letter'`)
4. `guesses.includes(guess)` → "You already guessed that word." (`'duplicate'`)

**Live-guess logging.** Every call to `handleGuess` — both the four reject paths and the success path — invokes `logLiveGuess(word, valid, rejectReason, elapsedSeconds)`, which fires off a Firestore `add()` to `live_guesses` (classic Daily) or `live_guesses_wgpo` (Daily Hard) **only when `gameMode === 'daily' || gameMode === 'daily_wgpo'`** (Practice and Past 7 are not logged). Logging is fire-and-forget: any rejection or network failure is caught and ignored so a flaky connection never blocks the live game. See §11 for the schema and the admin page that consumes these collections.

On success: start the timer if not running, capture `elapsedAtGuess = getElapsedSeconds()`, push the guess onto `guesses`, append `{word: guess, t: elapsedAtGuess}` onto `guessLog`, increment the display, call `processGuess(guess)`, update keyboard colors, prepend an `<li>` to the appropriate history list (`#daily-guess-history` in daily via `addGuessToDailyHistoryList(word, t)` which renders a `mm:ss` timestamp + the word; `#guess-history` in practice) that includes a hover tooltip `.guess-tooltip` whose content is fetched by `fetchDefinition(guess, tooltip)`. In daily modes the guess is also appended to `dailyEvents` as `{type:'guess', word, t}` for the post-game review (§5.13b). Re-render the board and check win condition.

`processGuess(guess)` does four passes across all `wordLen` rows:

1. **Greens**: for each row `i` and column `j`, if `guess[j] === secretWords[i][j]`, set `revealedLetters[i][j] = guess[j]`.
2. **Yellows (add)**: for each row, for each unique letter in `guess`, if the secret contains that letter and it's not already in `wrongPositionLetters[i]`, append it.
3. **Yellows (prune row-local duplicates)**: for each char in that row's yellow list, count its occurrences in the secret word vs. in the revealed row; keep it only while `countRevealed < countInSecret`. Re-sort the string alphabetically.
4. **Yellows (prune globally fully-revealed)**: a letter should no longer appear as yellow in any row if every secret word's copies of that letter are already revealed as green across all rows.

Then call `computeColumnRedLetters()`:

- For each column `j`, skip if all seven rows already have `revealedLetters[i][j]` (column is complete → no red letters).
- Collect the set of letters guessed in column `j` (by `guess[j]` across all `guesses`).
- For each such letter, require that it is currently yellow in *some* row (otherwise it's either useless or all-green); if so, and if no secret word has that letter at column `j`, add it to `columnRedLetters[j]`.
- Sort each column's red letters alphabetically.

### 5.6 Hints

- **Green hint** (`useGreenHint`): collect every `(i,j)` pair where `revealedLetters[i][j]` is empty. Pick one uniformly at random. The chosen letter is `secretWords[pick.i][pick.j]`. Reveal that letter in column `pick.j` for every row whose secret has the same letter in that column. Then `recomputeYellowLetters()`, `computeColumnRedLetters()`, `updateKeyboardColors()`, `renderBoard()`, `checkWinCondition()`. Increment `greenHintCount` and update display.
- **Yellow hint** (`useYellowHint`): build the set of all letters present in any secret word. Drop any letter that is already "known" — defined as appearing in any row's `wrongPositionLetters` or `revealedLetters`. If the remaining set is empty, `showMessage('No new letters to reveal!')`. Otherwise pick one uniformly at random and, for each row whose secret contains it (and doesn't already show it as yellow), append it to that row's yellow string and re-sort. Recompute column reds, keyboard colors, render; increment `yellowHintCount`.

`recomputeYellowLetters()` is the same two-pass prune used by `processGuess` (row-local, then global) — factored out so green hints can reuse it.

### 5.7 Keyboard colors

`updateKeyboardColors()` loops over every `.key` button with a single-char `data-key`. Logic, in this order:

1. If the letter has never been included in any guess → do nothing (keep default grey).
2. If no secret word contains the letter → `.black`.
3. If every occurrence of the letter in every secret is already revealed → `.cyan` if there is still any incomplete row whose secret contains this letter (so the player still needs it for spelling), else `.black`.
4. Otherwise look at where the letter has been guessed. For each position `j` the letter has appeared in `guesses`, check each secret word: if the secret has the letter and it's at column `j`, mark `isGreen = true`; otherwise `isYellow = true`.
5. Prefer `yellow` over `green` when both are true (`if (isYellow) yellow else if (isGreen) green`).

Helper `incompleteWordRowContainsChar(char)` returns true when some row whose secret contains `char` still has at least one unrevealed cell.

### 5.8 Board rendering

`renderBoard()` empties `#game-board` and rebuilds it from the state arrays:

- Sets `board.dataset.wordLen = String(wordLen)` and likewise on `#column-feedback-row`, so CSS can size cells accordingly.
- For each row, creates a `.word-row` with `wordLen` `.letter-box` children (green if revealed). Tracks `isCompleted` (all cells filled). If the row is completed, adds `.completed` class and appends a `.def-tooltip` ("Loading definition...") then calls `fetchDefinition(secretWords[i], tooltip)`.
- Appends a `.wrong-position-feedback` block whose innerHTML is `wrongPositionLetters[i].split('').map(c => '<span>'+c+'</span>').join('')`.
- Then fills each `#col-j` feedback div (created once by `buildColumnFeedbackDom()`).

`buildColumnFeedbackDom()` creates the `#col-0`..`#col-N-1` children inside `#column-feedback` every time a new game starts.

### 5.9 Timer & pause

- Timer starts lazily: `startTimerIfNeeded()` on the first guess or hint. Updates every 1s via `setInterval(updateTimer, 1000)`.
- `getElapsedSeconds()` = `(now - startTime)/1000 + pausedElapsed`.
- `togglePause()`: while paused, the board and column-feedback rows are visually hidden (`.hidden` → `visibility:hidden`), all input controls are disabled, and the button swaps between `⏸`/`▶` with matching `title`. Elapsed time is preserved in `pausedElapsed`.

### 5.10 Win / fireworks

`checkWinCondition()`: if every cell in `revealedLetters` is truthy, set `gameOver`, stop the timer, disable the guess button, call `launchFireworks()`, and — in daily mode — show the nickname modal (unless already submitted today); in practice mode show a congratulations message.

`launchFireworks()`: skip entirely if `prefers-reduced-motion` is set. Otherwise increments `fireworksEpoch` (so any in-flight timers become no-ops), reveals the overlay, and schedules 6 "bursts" 80ms apart. Each burst is positioned at a random `(12..88%, 12..88%)` inside the overlay and spawns 28 particles at equally-spaced angles (`angle = i/28 * 2π + random*0.35`) with distance `28 + random*40`px, using `--tx` / `--ty` CSS vars and one of eight colors: `#ff6b6b #ffd93d #6bcb77 #4d96ff #ff922b #e599f7 #ffffff #22d3ee`. Each burst cleans itself up after 450ms. A master timer hides and clears the overlay after `FIREWORKS_TOTAL_MS = 1000`. `clearFireworksOverlay()` bumps the epoch, clears the timer, hides and empties the overlay.

### 5.11 Definitions

`fetchDefinition(word, tooltipElement)`:

1. For 8-letter mode, ensure `WORDS8`/`SCRABBLE_RANKS8` are loaded.
2. Compute a small "ranks" HTML block:
   - "Usage: #<index+1> / <total>" and "Probability: #<SCRABBLE_RANKS[index]> / <total>", formatted with `toLocaleString`. If the word is not in the active lexicon, show em dashes.
3. Use `definitionsCache[word]` if already present.
4. Otherwise `fetch('https://api.dictionaryapi.dev/api/v2/entries/en/<word>')`. On success, render `<strong>WORD</strong>` + ranks + for each meaning `<em>partOfSpeech</em><ul>` with up to 2 `<li>` per meaning. On failure, cache + render "Definition not found in dictionary."
5. Cache the HTML in `definitionsCache` and write it into the tooltip element.

### 5.12 Event wiring

`setupEventListeners()` binds:

- Click on `#guess-btn` → `handleGuess`. Click on `#new-game-btn` → `initGame`. Change on `#difficulty` and `#practice-word-length` → `initGame`. Click on `#green-hint-btn` / `#yellow-hint-btn` → `useGreenHint` / `useYellowHint`. Click on `#pause-btn` → `togglePause`.
- Click on `#mode-daily` / `#mode-practice` → `switchMode('daily'|'practice')`.
- Click on `#splash-overlay` → add `.hidden`, focus input. Click on `#rules-link` → prevent default + remove `.hidden` to show the rules.
- Click on `#nickname-save-btn` → `saveNickname`. Enter key on `#nickname-input` → `saveNickname`.
- Enter key on `#guess-input` → `handleGuess`.
- Document-level keydown: if `gameOver` is false, any plain letter key pressed while the input is not focused refocuses the input (so desktop users can just start typing).
- Each `.key` on the on-screen keyboard: Enter → `handleGuess`; Backspace → slice last char off input value; letter → append to input value if under `wordLen`. Always refocuses the input. `e.preventDefault()` so mobile keyboards don't pop up.

`window.onload`: `initFirebase()`, `setupEventListeners()`, `switchMode('daily')`.

### 5.13 Mode switching

`switchMode(mode)` toggles the `.active` class on all four mode buttons, shows `#controls` only in practice, shows `#sidebar-history` only in practice, shows `#sidebar-scoreboard` for both daily variants, and swaps `#game-play-area` with `#past7-section` via `style.display` for Past 7 vs. the other modes. Finally it calls `initPast7()`, `initDailyGame()`, `initDailyWgpoGame()`, or `initGame()` as appropriate, then `updateGameTaglineText()`. No playback-timer bookkeeping is needed — the Past 7 viewer is purely step-driven.

`updateGameTaglineText()` writes the per-mode tagline into `#game-tagline-text`. It uses `textContent` for all branches **except** `daily_wgpo`, which uses `innerHTML` so the string can embed a static hyperlink: `Daily Hard — harder puzzle drawn from all <a href="https://wordgameplayers.org/wgpo-official-words/" target="_blank" rel="noopener">WOW24</a> 7-letter words. Find all 7 secret words!` The content is entirely author-controlled (no user input interpolated), so the `innerHTML` usage is safe.

`resetGameState()` clears all state arrays including `guessLog` (sized by current `wordLen`), rebuilds column feedback DOM, clears input/history/board/keyboard classes, resets hint counts, stops timer, shows board, re-syncs `#guess-input.maxLength` and placeholder, and clears the fireworks overlay.

### 5.13a Daily-game persistence

**Goal**: a player who closes the browser mid-puzzle (or after finishing) can revisit the page later in the same day and resume / review exactly where they left off. Two separate buckets — one per variant — keyed by date, so the classic Daily and Daily Hard are tracked independently and old days don't collide. Practice is **not** persisted (each Practice game is random and disposable).

**Storage**: localStorage, key `seven_sevens_daily_state_<common|wgpo>_<YYYY-MM-DD>` via `dailyStateKey(variant, dateStr)`. The payload object:

```js
{
  date: 'YYYY-MM-DD',
  variant: 'common' | 'wgpo',
  commonLetter: 'e',            // for sanity-check on restore
  secretWordsHash: 'a,b,c,d,e,f,g',  // comma-joined secrets; defensive vs. algorithm drift
  guesses: ['preview', 'present', ...],
  guessLog: [{ word, t }, ...],
  events: [{ type:'guess', word, t }, { type:'green', col, letter, t }, ...],  // move timeline for review (§5.13b)
  revealedLetters: [['p','','','','','',''], ...],  // 7×7
  wrongPositionLetters: ['ae', 'i', ...],            // 7 strings
  columnRedLetters: ['xy', '', ...],                 // 7 strings
  greenHintCount: 0,
  yellowHintCount: 1,
  elapsedSeconds: 142,
  finished: false,
  finalElapsedSeconds: 0,  // only meaningful when finished===true
}
```

**Save**: `saveDailyState()` is called at the end of `handleGuess` (after `checkWinCondition`, so the `finished: true` final state is captured by the same call), at the end of `useGreenHint`, and at the end of `useYellowHint`. Early-returns on non-daily modes. Wraps the localStorage write in try/catch so a `QuotaExceededError` (or any other failure) does not break gameplay.

**Restore**: `initDailyVariant(variant)` calls `loadDailyState(variant, todayStr)` *after* setting `commonLetter` + `secretWords`. If a non-null payload is returned, `restoreDailyState(state)` validates the puzzle hasn't drifted (matches `commonLetter` and `secretWordsHash` against the freshly-derived puzzle), then:

- Copies `guesses` / `guessLog` / `revealedLetters` / `wrongPositionLetters` / `columnRedLetters` / hint counts back into globals. Restores `dailyEvents` from `state.events`; if absent (pre-review-feature saves), falls back to deriving guess-only events from `guessLog` (exact when no hints were used).
- Parks `state.elapsedSeconds` into `pausedElapsed`, leaves `startTime = null`, and clears any live `timerInterval` — so the timer is **paused on restore**. The next guess or hint call to `startTimerIfNeeded()` re-arms it; `getElapsedSeconds()` then naturally adds `(now - startTime) + pausedElapsed`. Writes the formatted `mm:ss` straight into `#timer` via `renderTimerFromElapsed`.
- Rebuilds the `#daily-guess-history` `<ul>` by iterating `guessLog` and calling `addGuessToDailyHistoryList(word, t)` for each — extracted from `handleGuess` so both the live and restore paths use the same DOM construction (timestamp + word + `.guess-tooltip` fetched via `fetchDefinition`).
- If `state.finished` is true, sets `gameOver = true`, restores `finalElapsedSeconds`, and disables `#guess-btn`. Does **not** auto-show the nickname modal — the player presumably dismissed it the first time, and the modal lacks a cancel button.

`updateKeyboardColors()` is called once *after* the restore so the keyboard reflects the restored guesses. `renderBoard()` is called once afterwards regardless (so a no-save first visit also renders correctly). Finally `updateDailySidebarView()` (§5.13b) sets the sidebar to the playing view or, for a restored finished game, the completed default view.

**Drift safety**: if either `commonLetter` or `secretWordsHash` differ from the live puzzle (algorithm bump or word-list change between visits), `restoreDailyState` discards the stale payload via `discardDailyState` and returns false; the game starts fresh as if there were no saved state. Old days' keys are simply left in localStorage — they take ~1KB each and the per-origin quota is in the megabytes, so no cleanup pass is required.

**One-call-covers-all**: because `saveDailyState` is invoked from the end of every state-changing path (handleGuess + the two hint functions) **after** `checkWinCondition`, there is no separate "final save on win" code path. The same save call captures `finished: true` automatically.

### 5.13b Daily post-game review

Once a daily puzzle is complete the player can review their own solve move-by-move. The sidebar (`#sidebar-scoreboard`) has **three** states, all driven by `updateDailySidebarView()` (the single source of truth):

1. **Playing** (`!gameOver`): the `#daily-view-toggle-btn` and `#scoreboard-block` (leaderboard) are hidden; only `#daily-history-section` ("Your Guesses") shows. So the leaderboard is **not** revealed until the puzzle is solved.
2. **Complete — default view** (`gameOver && !dailyReviewMode`): the toggle button shows reading "Review your game", the leaderboard shows, the guess list is hidden, and the main board shows the completed final board (rendered from the live globals).
3. **Complete — review view** (`gameOver && dailyReviewMode`): the toggle button reads "Today's Top Ten", the leaderboard is hidden, and `#daily-history-section` shows the full **move timeline** as an interactive stepper; the main `#game-board` shows the reconstructed state after the selected move.

**The move timeline (`dailyEvents`)**. During daily play, every state-changing move is appended to `dailyEvents`: `{type:'guess', word, t}` (in `handleGuess`), `{type:'green', col, letter, t}` (in `useGreenHint`, recording the chosen column + letter), and `{type:'yellow', letter, t}` (in `useYellowHint`). Recording the hint *choices* (not just counts) is what makes the review reproducible — hints reveal otherwise-random cells, so replaying `guesses` alone would not reconstruct a hinted board. `dailyEvents` is persisted in the saved-state payload (§5.13a) and reset in `resetGameState`.

**Reconstruction**. `buildDailyReviewState(step)` replays the first `step` events onto a fresh board accumulator (`newDailyReviewBoard`) using standalone duplicates of the live logic — `applyDailyReviewEvent` (guess → greens/yellows; green hint → reveal in column; yellow hint → add yellow), `dailyReviewRecomputeYellows` (row-local + global prune) and `dailyReviewRecomputeReds` (column reds from `guessesApplied`). It returns `{board, diff, ghostWord}` where `diff` (via `dailyReviewDiff`) is the greens/yellows/reds produced by the **last** applied event and `ghostWord` is that event's word if it was a guess. These duplicate `processGuess` / `recomputeYellowLetters` / `computeColumnRedLetters` rather than refactoring them, keeping the live path untouched (same philosophy as the Past 7 replay engine).

**Rendering**. `renderDailyReviewBoard()` draws the reconstructed board into the **main** `#game-board` (and the existing `#col-j` feedback divs), reusing the generic `.diff-new` highlight and `.replay-ghost` letter classes from the Past 7 viewer. `renderDailyReviewList()` rebuilds `#daily-guess-history` as the chronological (oldest-first) timeline: each `<li>` carries `data-step`, guesses show timestamp + uppercase word, hints show "Green hint · X" / "Yellow hint · X" with a `.hint-entry` tint; clicking any row calls `jumpDailyReviewTo(step)`.

**Navigation**. `jumpDailyReviewTo(step)` clamps to `[0, dailyEvents.length]`, re-renders the board, and updates the `.current-step` highlight (scrolling it into view). `dailyReviewStep` is the number of events applied. Keyboard `ArrowUp` = previous move (`step-1`), `ArrowDown` = next (`step+1`), active only while `gameOver && dailyReviewMode` in a daily mode — matching Past 7's ↑/↓ convention. The live "any letter refocuses the input" document handler early-returns on `gameOver`, so it never conflicts.

**Toggling**. `toggleDailyView()` flips `dailyReviewMode`. Entering review calls `renderDailyReviewList()` then `jumpDailyReviewTo(1)` (start at the first move so the board visibly differs from the completed view). Exiting calls `renderBoard()` to restore the final board from the untouched live globals. Both paths end with `updateDailySidebarView()`. The completed default view is (re-)entered automatically by `checkWinCondition` on solve and by `initDailyVariant` when a finished game is restored.

### 5.14 Past 7 mode & replay

**Date selection.** `past7Dates()` returns the seven game days before `getTodayString()` (yesterday back through seven days ago), most recent first, via `shiftGameDay`. Those are Pacific game days, not the viewer's local dates.

**Deterministic puzzle re-creation.** `seedForDateStr(dateStr)` re-implements the same date → seed hash used by `getDailySeed()` but parameterized by an arbitrary date string. `puzzleForDate(dateStr)` is a **pure** reimplementation of the daily picker that returns `{letter, secrets}` without touching any globals: seed `mulberry32`, shuffle the alphabet, pick the first letter whose 5k-Common filter has ≥50 candidates, then pick 7 words without replacement under the date's `minHamming` rule. This works because daily puzzles are always deterministic from the date.

**Initialization** (`initPast7()`): stops any prior replay, hides `#past7-replay`, shows `#past7-grid`, calls `updatePast7VariantButtons()`, builds `past7Days` by calling `puzzleForDateVariant(date, past7Variant)` for each date (tagging each day with `day.variant` and marking `loaded:false`), renders the grid with a "Loading…" state, and — if `db` is available — kicks off fetches in parallel. **Yesterday** (`past7Days[0]`) gets `fetchPast7Leaderboard(day)`, which loads **every** score for that date into `day.leaderboardScores` (so the full Top Ten can be rendered). The other six days each get `fetchBestScoreForDay(day)`, which queries the variant's collection filtered to `day.date`, applies the **zero-hint-only → fewest guesses → fastest time** ordering described in §6.4, and picks the best-ranked entry that has a non-empty `guess_log` (falling back to the top-ranked entry if none are replayable). Each completion flips `day.loaded`/`day.leaderboardLoaded` and re-renders the grid.

**Grid rendering** (`renderPast7Grid`). The grid is a CSS layout with **two regions** (see §4):
- **Left column, full height** — yesterday's (`past7Days[0]`) full **Top Ten panel** (`.past7-leaderboard`): a header (short date + big common letter + a "Yesterday's Top Ten" / "Yesterday's Tough Top Ten" title), then `renderPast7LeaderboardList` renders the same table as the live puzzle page via the shared `renderScoreboardInto()` (columns # · Name · Guess/Hint · Time; primary sort fewest hints; a clickable Guess/Hint and Time secondary-sort toggle tracked in `past7LeaderboardSortKey`; top 10; the player's own row pinned as an 11th line when they rank outside the top 10). Guess/Hint shows the guess count alone when hints are 0, otherwise `guesses/hints`. Rows that are **clean replayable solves** (`isCleanReplayableScore` = zero hints + non-empty `guess_log`) get the `.lb-replayable` class and click → `openReplay(day, score)` for that specific player; other rows are inert. Handles the `!db` / loading / error / empty states with muted `.past7-lb-note` text.
- **Right side, cols 2-4 × 2 rows** — the six older days (`past7Days[1..6]`) as `.past7-card` tiles: days 2·3·4 on top, 5·6·7 on the bottom (auto-placement flows them around the pinned leaderboard). Each card shows the formatted short date, the common letter in large type, and either:
  - "Loading…" (muted) while `!day.loaded`;
  - the best player's nickname + `N guesses · mm:ss` + the `.has-replay` class making the card clickable, if a replayable zero-hint solve exists;
  - the best player's nickname + "No replay data" (muted) if there's a zero-hint score but no `guess_log` (older data);
  - a single muted "No replay data" line if no zero-hint solve exists at all for that day — same copy as the previous case so the grid reads uniformly.

Only `.has-replay` cards (and `.lb-replayable` leaderboard rows) are wired to `openReplay`.

**Opening a replay** (`openReplay(day, score)`): copies `day.secrets` into `replaySecrets`, sets `replayCommon`, builds `replayLog` from that score's `guess_log` (normalized to lowercase + sorted ascending by `t`), calls `resetReplayBoardState()` (clears revealed/yellow/red arrays + `replayGuesses` + `replayStep = 0`), nulls `replayDiff`, hides the grid, shows `#past7-replay`, renders the header with the player's nickname and stats, and renders an empty board + the full guess log (all rows start faded). Called with `day.bestScore` from a card, or with a specific row's score from yesterday's Top Ten.

**Replay rendering** (`renderReplayBoard`). Identical visuals to the live board but drawn into `#past7-replay-board`: seven `.word-row` rows each with seven `.letter-box` cells (green when revealed), a trailing `.wrong-position-feedback` grid for yellows, and a trailing `.column-feedback-row` with seven `.col-feedback` cells for reds. Completed rows also get a `.def-tooltip` fetched via `fetchDefinition(secret, tooltip)` (temporarily pinning `wordLen = 7` around the call so the tooltip's rank math uses the 7-letter lexicon even if the user was last in 8-letter practice mode). `renderReplayLog` rebuilds the `<ul>` of `.replay-log-entry` rows — those with index `< replayStep` get the `.played` class (full opacity + pale-blue background), the rest are faded.

**Applying a guess** (`applyReplayGuess(guess)`). Mirrors `processGuess` exactly — greens, yellow add, row-local yellow prune (by letter count vs. revealed), global yellow prune (by fully-revealed-globally), and column-red recompute — but operates on the replay state arrays. This is a standalone duplicate rather than a refactor of `processGuess`, so the live-game code path is untouched and guaranteed stable.

**Step-based navigation** (no real-time playback):
- `resetReplayBoardState()` — zeroes `replayRevealed` / `replayWrongPos` / `replayColumnReds` / `replayGuesses` and sets `replayStep = 0`. Used by `jumpReplayTo` and `openReplay`.
- `snapshotReplayState()` — returns a shallow-but-independent copy of `{revealed, wrongPos, columnReds}` so before/after comparisons can be made without aliasing.
- `computeReplayDiff(before, after, guessWord)` — returns `{newGreens: Set<"r,c">, newYellows: Set<"r,letter">, newReds: Set<"c,letter">, guessWord}`. These sets are exactly what the most recently applied guess produced.
- `jumpReplayTo(step)` — the scrubber primitive. Clamps `step` into `[0, replayLog.length]`, calls `resetReplayBoardState()`, replays guesses `0..step-2` in order by calling `applyReplayGuess` on each (rather than trying to "un-apply" — the column-red / yellow-prune logic depends on the full history). For the final step it takes a `before` snapshot, applies the guess, takes an `after` snapshot, and stores `replayDiff = computeReplayDiff(before, after, word)`. When `step === 0`, `replayDiff` is cleared. Finally sets `replayStep = target` and re-renders.
- `replayStepForward()` / `replayStepBackward()` — thin wrappers that call `jumpReplayTo(replayStep ± 1)`.
- Clicking any `.replay-log-entry` calls `jumpReplayTo(i + 1)` so the clicked guess becomes the `.current` entry (highlighted blue, with a 3px left bar) and the board reflects the state immediately after that guess — **including** the diff highlight.
- Keyboard: while the replay panel is visible (`gameMode === 'past7'` and `#past7-replay` is not `.hidden`), `ArrowUp` steps backward (earlier guess) and `ArrowDown` steps forward (later guess). The direction matches the top-to-bottom reading order of the guess list and the `▲` / `▼` on-screen buttons.
- `updateReplayControls()` — toggles `disabled` on `#past7-replay-prev` / `#past7-replay-next` at the endpoints and writes the `#past7-replay-step` counter as `"${replayStep} / ${replayLog.length}"`.

**Diff highlighting in `renderReplayBoard`**. When `replayDiff` is non-null:
- Revealed cells `(i, j)` whose `"${i},${j}"` is in `newGreens` get an extra `.diff-new` class — a bright yellow outer glow plus a brief `diff-pop` scale animation.
- Per-row yellow `<span>`s whose `(row, letter)` is in `newYellows` get the same `.diff-new` class (outline + shadow + pop).
- Per-column red `<span>`s whose `(col, letter)` is in `newReds` get the same treatment.
- Additionally, for rows that are **not** yet fully revealed, blank cells render the current guess's letter at that column as a faded-grey `.replay-ghost` — so the viewer can see exactly which letter of the guess landed in each position, even if that column was pruned to nothing.
- When the viewer is at step 0 (`replayDiff === null`), none of the highlighting or ghost letters appear — the board is an empty 7×7 grid, matching the pre-game state.

**Controls layout** (`#past7-replay-controls`, vertical, sitting to the left of the 7×7 board inside `.past7-replay-stage`): top-to-bottom `▲` · `N / M` counter · `▼`. The arrow buttons are 40px circular blue buttons; the counter is a bold tabular-nums span. The stage uses `flex-direction: row; align-items: center` so the stepper is vertically centered against the board. Below the stage sits a muted hint line ("Step through guesses with the ↑ / ↓ arrows, or click any guess below to jump to it.") and then the guess log.

**Back button** (`backToPast7Grid`): clears `currentReplayDayIdx` and `replayDiff`, hides the replay panel and re-shows the grid. No timers to stop; no playback state to tear down.

---

## 6. Firebase / scoreboard

### 6.1 `firebase-config.js`

Exports (as globals) a `firebaseConfig` object — a normal Firebase Web config (publishable API key, authDomain, projectId, storageBucket, messagingSenderId, appId, measurementId). A comment notes that these keys are safe to expose; security is enforced by Firestore rules.

A module-level `let db = null` is created, and `initFirebase()`:
- Warns if `firebase` is undefined (SDK failed to load).
- Calls `firebase.initializeApp(firebaseConfig)` only if `firebase.apps.length === 0` (avoids "app already exists" after bfcache).
- Assigns `db = firebase.firestore()`. On errors, tries to attach to an existing app silently.

### 6.2 Firestore schema

**Two parallel collections**, one per daily variant:

- `daily_scores` — classic Daily leaderboard (unchanged historically).
- `daily_scores_wgpo` — Daily Hard leaderboard. (Collection name keeps the historical `wgpo` token so existing documents remain valid; the mode is displayed in the UI as "Daily Hard".)

Both have **identical** document shapes. The active collection is chosen at call sites via `dailyScoresCollection(currentDailyVariant)` (live game) or `dailyScoresCollection(day.variant)` (Past 7). Using separate collections — rather than a shared collection with a `variant` field — keeps Firestore queries trivial and avoids any migration of existing classic documents.

Each document:

```js
{
  date: 'YYYY-MM-DD',         // from getTodayString()
  nickname: string,            // user-entered, max 20 chars, stored in localStorage('seven_sevens_nickname')
  time_seconds: number,
  guesses: number,
  green_hints: number,
  yellow_hints: number,
  total_hints: number,         // convenience: green + yellow
  guess_log: [                 // sequence of guesses with timestamps (used by Past 7 replay)
    { word: 'preview', t: 12 },      // t = elapsed seconds when the guess was submitted
    { word: 'present', t: 45 },
    ...
  ],
  timestamp: serverTimestamp(),
  // Career stats for this nickname in this variant, computed at submit time
  // from prior finishes + today. Optional on older documents (render as —).
  current_streak: number,      // consecutive Pacific game-days ending on `date`
  longest_streak: number,      // best consecutive run across all that nickname's dates
  games_quarter: number        // unique days finished in the calendar quarter of `date` (header shows e.g. 27Q1)
}
```

`guess_log` is built client-side by `handleGuess` and flushed at submit time. Older documents written before this field existed are tolerated: the Past 7 grid will show the solver's stats but mark the card "No replay data" (non-clickable). Career-stat fields are likewise optional: scores submitted before they existed show an em dash in those columns.

Recommended Firestore rule tweak if you previously restricted the writable field set — apply the **same** rule to both collections:

```
match /daily_scores/{docId} {
  allow create: if request.resource.data.keys().hasOnly(
    ['date', 'nickname', 'time_seconds', 'guesses',
     'green_hints', 'yellow_hints', 'total_hints',
     'guess_log', 'timestamp',
     'current_streak', 'longest_streak', 'games_quarter',
     'games_2027', 'days_played']);
}

match /daily_scores_wgpo/{docId} {
  allow create: if request.resource.data.keys().hasOnly(
    ['date', 'nickname', 'time_seconds', 'guesses',
     'green_hints', 'yellow_hints', 'total_hints',
     'guess_log', 'timestamp',
     'current_streak', 'longest_streak', 'games_quarter',
     'games_2027', 'days_played']);
}
```

In addition to the two daily score collections above, the project has **two parallel "live guess log" collections** — `live_guesses` (classic Daily) and `live_guesses_wgpo` (Daily Hard) — that record every guess the player makes during a daily puzzle (both valid guesses *and* invalid attempts). These power the admin replay viewer described in §11. Document shape:

```js
{
  date: 'YYYY-MM-DD',
  variant: 'common' | 'wgpo',
  session_id: string,        // anonymous device id (UUID), in localStorage('seven_sevens_session_id')
  nickname: string | null,   // present iff the player has already submitted a daily score in some prior session
  word: string,              // the player's typed input as-rejected/accepted (lowercase, may be < 7 chars for wrong_length rejects)
  valid: boolean,            // true iff the guess passed all four validation checks
  reject_reason:             // null when valid; otherwise one of the four strings below
    'wrong_length' | 'not_in_lexicon' | 'missing_common_letter' | 'duplicate' | null,
  t: number,                 // elapsed timer seconds at the moment of guess (0 if timer hadn't started)
  client_timestamp: number,  // Date.now() at write time, ms-resolution sort key
  timestamp: serverTimestamp()
}
```

The two `live_guesses*` collections are read-restricted: anyone may **create** documents (so anonymous players can be logged), but only the admin's authenticated UID may **read** them. See `firestore.rules` in the repo for the full ruleset, and §11 for how to set the admin UID.

### 6.3 Submit flow

`showNicknameModal()` → `saveNickname()` trims the value, stores it in localStorage, hides the modal, then `submitScore(nickname)`. The whole flow is variant-aware via `currentDailyVariant`:

- Aborts with a warning if `db` is null.
- Aborts if `localStorage(dailySubmittedKey(currentDailyVariant, todayStr))` is already `'true'` — that key is `daily_submitted_<date>` for classic and `daily_submitted_wgpo_<date>` for Daily Hard, so the two variants have **independent** once-per-day locks.
- Before writing, queries the same collection for this nickname's prior `date`s and attaches `computeCareerStats(...)` (`current_streak`, `longest_streak`, `games_quarter`) to the payload. A computation failure still submits the score without those fields. If Firestore rules reject the new keys (`permission-denied`), `submitScore` retries once without them so an unpublished rules update cannot block the leaderboard.
- Writes to `db.collection(dailyScoresCollection(currentDailyVariant))`; on success, set `dailySubmitted = true`, set the variant's localStorage flag, and re-fetch the leaderboard. On failure, log + `showMessage('Error submitting score: ' + e.message)`.

### 6.4 Leaderboard & Past 7 queries

`fetchLeaderboard()` reads `currentDailyVariant`, queries `db.collection(dailyScoresCollection(variant)).where('date','==',todayStr).get()`, and also calls `updateScoreboardHeading(variant)` so the sidebar title matches. On empty result it shows "No scores yet today. Be the first!". Otherwise, it sorts the scores client-side:

- Default (`guesses` / `time`): primary ascending `green_hints + yellow_hints` (fewer hints is better); secondary is `guesses` then `time_seconds`, or `time_seconds` then `guesses` when `secondarySortKey === 'time'`.
- Career keys (`streak` / `best` / `quarter`): that field descending (missing values sort last), then the default puzzle ranking as the tiebreaker.

Renders a `<table class="scoreboard-table">` with columns `# | Name | Guess/Hint | Time | YYQn | Streak | Best` on the **live** daily board (`showCareerStats: true`). Guess/Hint shows the guess count alone when no hints were used, otherwise `guesses/hints` with no parentheses (e.g. `14/2`). Streak is the current consecutive-day run, Best is the longest run, and the quarter column (labelled from the Pacific game day, e.g. `27Q1` for Jan–Mar 2027, rolling to `27Q2` on April 1) is unique days finished in that calendar quarter — all per nickname and per variant. After loading today's scores, `attachCareerStats` queries each nickname's finish dates in that variant and writes the three numbers onto the in-memory score objects — so the columns fill in even when the stored documents predate the fields (or Firestore rules have not yet allowed them on create). Guess/Hint, Time, Streak, Best, and the quarter header are clickable `.sort-header-btn` buttons (they set `secondarySortKey` and re-render from the cached list); the active header gets a " ▼" appended. The top 10 under the current sort are shown. Rows whose `nickname` matches the user's stored nickname get the `.my-score` class. If that rank is > 10, the same highlighted row is pinned as an 11th line (`my-score-outside`) showing the player's **true** rank, not 11.

`escapeHtml(str)` uses the textContent/innerHTML trick for safety when rendering nicknames.

**Past 7** reads from the collection that matches the currently selected `past7Variant` (`daily_scores` for Common, `daily_scores_wgpo` for Daily Hard). Each `day` built by `initPast7` is tagged with `day.variant` at construction time. **Yesterday** (`past7Days[0]`) uses `fetchPast7Leaderboard(day)` which pulls **all** scores for `day.date` into `day.leaderboardScores` and renders them via the shared `renderScoreboardInto()` (same sort as the live board, driven by `past7LeaderboardSortKey`). The other six days use `fetchBestScoreForDay(day)`, which issues `db.collection(dailyScoresCollection(day.variant)).where('date','==',day.date).get()`. Tagging per-day keeps late-arriving results from a prior variant harmless: if the user flips the toggle while fetches are in flight, `past7Days` is rebuilt and the orphaned `day` objects are no longer in the array, so their `day.loaded`/`day.leaderboardLoaded` update silently no-ops against the new grid.

The live scoreboard and yesterday's Top Ten share two helpers so they never drift: `sortLeaderboardScores(scores, secondaryKey)` (fewest hints → guesses/time) and `renderScoreboardInto(container, scores, opts)` (builds the `<table class="scoreboard-table">`, wires the sort headers via `opts.onSortChange`, adds the three career columns when `opts.showCareerStats` is set — live board only — and — for Past 7 only — makes `isCleanReplayableScore` rows clickable via `opts.getRowReplay`). Past 7 does **not** pass `showCareerStats`, so yesterday's panel stays `# · Name · Guess/Hint · Time`.

**Best-score selection** for a Past 7 card is deliberately stricter than the live daily scoreboard's sort. Only solves that used **zero hints** (green + yellow = 0) are eligible; they are then ranked **fewest guesses → fastest time**. The displayed best is the **best-ranked zero-hint solve that has a non-empty `guess_log`** — the Past 7 card is primarily a replay surface, so non-replayable entries are skipped so the card always opens something watchable. If every zero-hint solve for that day lacks a guess log, we fall back to the top-ranked zero-hint solve and the card renders "No replay data" (non-clickable). If no zero-hint solve exists at all, `day.bestScore` stays `null` and the card also renders "No replay data" — both no-replay states use the same copy to keep the grid visually uniform. Queries are independent — one failure doesn't block the others; each `fetch` updates only its own card.

Flipping the sub-toggle inside `#past7-section` is handled by `switchPast7Variant(variant)`, which stops any running replay, updates the two buttons' `.active` classes via `updatePast7VariantButtons()`, and calls `initPast7()` again to rebuild the grid for the new variant.

---

## 7. Rules shown in the splash

These are user-facing; reuse the wording verbatim for consistency:

1. All guesses must include the common letter of the day.
2. **Green** indicates correct position.
3. **Yellow** indicates a guessed letter is in a non-guessed position.
4. **Red** indicates letters not in a column.
5. **Black** indicates unnecessary letters.
6. **Blue** indicates unnecessary letters in unfinished words.
7. **Green Hint**: Reveal a letter in the correct position.
8. **Yellow Hint**: Reveal a letter used, but not the position.

The splash also links to `https://wordgameplayers.org/wgpo-official-words/` as the source of words.

---

## 8. Build script

`scripts/build-words8.mjs` is the only tool script. Run with `node scripts/build-words8.mjs [path/to/WOW24.txt]` (default path `/tmp/WOW24.txt`).

Algorithm:

1. Read the WOW lexicon file; keep only lowercase alphabetic words of length 8 into a `Set` (de-duplicated), then sort alphabetically.
2. Read `en_full.txt` and build a `Map<string, number>` of word → frequency (words are lowercased, frequencies parsed with `parseInt`; lines without 2+ whitespace-separated tokens are skipped).
3. For each word compute:
   - `freq` = frequency map lookup (default 0).
   - `play` = Scrabble "playability" = `sum(log(TILES[ch] || 1))` over its letters, with `TILES` = standard English scrabble distribution: `a:9 b:2 c:2 d:4 e:12 f:2 g:3 h:2 i:9 j:1 k:1 l:4 m:2 n:6 o:8 p:2 q:1 r:6 s:4 t:6 u:4 v:2 w:2 x:1 y:2 z:1` (total 98).
4. Sort the words by `freq` descending, ties alphabetical. Emit `words8.js` as `const WORDS8 = ["...","..."];\n`.
5. Sort the *same* words by `play` descending, ties alphabetical; assign rank 1..N in that order. Emit `scrabble_ranks8.js` as `const SCRABBLE_RANKS8 = [n,n,...];\n` where position i corresponds to `WORDS8[i]`.

Use `fs.writeFileSync` (UTF-8). No external dependencies. `words.js`/`scrabble_ranks.js` for 7-letter words were built by an analogous process (not included in the repo).

---

## 9. Rebuild checklist

To recreate this project from scratch:

1. Create the file layout in §2. No package.json is needed for runtime; add one only if you intend to use the build script under `npm run`.
2. Obtain a WGPO official-words list (7-letter and 8-letter). Obtain an English usage-frequency list (any `word count` text file; the current project uses `en_full.txt` gitignored).
3. Port `scripts/build-words8.mjs` and run it for both lengths (duplicate the file for 7-letter and change `WORDS8` → `WORDS`, length filter from 8 → 7, and output filenames).
4. Write `index.html` exactly as in §3; include the five script tags in the given order.
5. Implement `style.css` following §4's palette and metrics.
6. Implement `script.js` following §5. Pay particular attention to:
   - Lazy loading of the 8-letter lexicon (§5.2) — do **not** preload.
   - Seeded daily RNG (§5.3) using the local date.
   - The two-pass yellow-letter prune (row-local, then global) in `processGuess` and `recomputeYellowLetters`.
   - Keyboard-color priority: **black > cyan (finished but still needed) > yellow > green** — yellow wins ties with green.
   - The timer starts only on the first guess or hint.
   - Fireworks honor `prefers-reduced-motion`.
   - Every valid guess must be appended to both `guesses` and `guessLog` (with elapsed seconds at that moment), and `guess_log` must be included in the Firestore submission payload — otherwise Past 7 replays will appear empty.
   - `pickPuzzle`, `puzzleForDate`, and `puzzleWgpoForDate` must all be pure (no global writes) so Past 7 can derive any past day's letter/secrets for either variant without clobbering the current game. Classic Daily's seed must remain exactly `seedForDateStr(dateStr)` to preserve replay-compatibility with existing `daily_scores` documents.
   - `puzzleWgpoForDate` must pass the classic day's common letter as `excludeLetter` to `pickPuzzle`, guaranteeing the two daily variants never share a letter on the same date.
   - Secret words in a puzzle must pairwise differ in at least two positions (`minHamming = 2`), except daily dates before `PAIRWISE_HAMMING_FROM_DATE` (`2026-09-20`), which pass `minHamming = 0` so already-published puzzles reconstruct unchanged. `admin.js` must duplicate `hammingDistance`, `differsFromAllBy`, `minSecretHammingForDate`, and the updated `pickPuzzle` verbatim.
   - From `OFFENSIVE_SECRETS_FROM_DATE` (`2026-11-19`), Daily and Daily Hard pass `offensiveSecretsForDate(dateStr)` as `pickPuzzle`'s `excludeWords` so listed words are never secrets. They stay in `WORDS` and remain valid guesses. Earlier dates pass `null`. Practice does not pass the set. `admin.js` must call the same helper, and its `pickPuzzle` copy must honor `excludeWords`.
   - `getTodayString()` and admin `todayString()` must both come from `gameDayString` in `game-day.js` (1:00 AM `America/Los_Angeles`). Past 7 dates are `shiftGameDay` steps back from that game day. Do not derive "today" from the viewer's local timezone.
7. Create a Firebase project, copy the web config into `firebase-config.js`, and add **four** Firestore collections: `daily_scores` and `daily_scores_wgpo` (the two daily leaderboards) plus `live_guesses` and `live_guesses_wgpo` (the two per-variant live guess logs). Apply the rules in `firestore.rules` (or copy the snippets from §6.2 + §11). The two `daily_scores*` collections allow public `read` and schema-validated `create`; the two `live_guesses*` collections allow public `create` (so anonymous players can be logged) but restrict `read` to a single admin UID.
8. Open `index.html` in a browser. No server is required for local play; to persist scores you need to host it somewhere that Firebase allows as an auth domain.
9. (Optional) Set up the admin page (§11): in the Firebase console, enable Authentication → Google sign-in. Open `admin.html`, sign in once, copy the displayed UID into the `ADMIN_UID` constant in `admin.js` and into the two `request.auth.uid == '...'` checks in your Firestore rules, then redeploy the rules.

---

## 10. Conventions & style

- Vanilla JS, no build step for runtime. No modules; everything is on `window` globals. Firebase uses the compat SDK (`firebase.*`), not modular.
- Use `document.getElementById` / `document.querySelectorAll` — no framework.
- All data (secret words, board state) is held in module-level `let` variables, not on DOM elements.
- Rendering is *full re-render* after every state change (`renderBoard()` rewrites `#game-board.innerHTML`). This is cheap since the board is ≤64 cells and fine for the UX.
- The on-screen keyboard is the primary input; the hidden `input[inputmode="none"]` is used so mobile Safari doesn't show its own keyboard but we still get focus/selection/caret behavior.
- Error messages use the transient `#message` div with a 3-second clear timer in `showMessage(msg)`.
- `escapeHtml` is used around any user-supplied string (`nickname`) before putting it into `innerHTML`.
- Never block on Firestore: wrap every Firebase call in `try/catch`, degrade gracefully if `db` is null (e.g. "Firebase not configured" message in the scoreboard).
- All event-listener setup in `setupEventListeners` goes through the small `on(id, event, handler)` helper, which null-checks the element and logs a warning instead of throwing. This means a stale cached `index.html` that's missing a newly-added button won't abort the rest of the listener setup — older controls keep working. `switchMode` uses the same null-safe pattern for its `classList.toggle` and `style.display` writes.

---

## 11. Admin page (`admin.html` / `admin.js`)

A separate, **private** dashboard for the puzzle owner. It is intentionally NOT linked from `index.html`; auth is the primary gate, and the unguessable URL is just defense-in-depth. It serves two purposes:

1. **Step through every player's full guess sequence** for any given day — including invalid attempts (which never appear in the public `daily_scores` `guess_log`). Useful for understanding how players approach the puzzle and for discovering interesting alternative words.
2. **Export "not in lexicon" guesses as CSV** — a corpus of words players actually tried but the WGPO lexicon doesn't include. Useful for evaluating new candidate words or finding gaps.

### 11.1 Auth & gates

`admin.html` loads `firebase-app-compat`, `firebase-auth-compat`, `firebase-firestore-compat`, then `words.js`, `offensive-secrets.js`, `game-day.js`, `firebase-config.js`, and `admin.js`. On `DOMContentLoaded`, `bootstrap()` calls `initFirebase()` (from `firebase-config.js`) and registers an `onAuthStateChanged` handler. There are four UI states, exactly one of which is visible at a time:

- `#admin-signin-gate` — not signed in. Click the button to invoke `firebase.auth().signInWithPopup(new firebase.auth.GoogleAuthProvider())`.
- `#admin-setup-gate` — signed in, but `ADMIN_UID === '__SET_ME__'` in `admin.js`. Displays the user's UID and walks them through editing `admin.js` and `firestore.rules`.
- `#admin-denied-gate` — signed in, but `currentUser.uid !== ADMIN_UID`. Displays the user's UID for diagnostics. Sign-out button still visible in the header.
- `#admin-dashboard` — signed in and authorized. The full admin UI renders.

The single source of truth for "am I the admin?" is the `ADMIN_UID` constant in `admin.js`. Keep that constant in sync with the two `request.auth.uid == '<ADMIN_UID>'` checks in `firestore.rules`. There is no environment file or build-time substitution — both files are edited by hand once.

### 11.2 Dashboard controls

Three controls along the top:

- `#admin-date` — `<input type="date">` defaulting to the current Pacific game day (`todayString()` → `gameDayString`), `max` clamped to that day (a future game day has no data).
- `.admin-variant-toggle` — two-button toggle (`#admin-variant-common` / `#admin-variant-wgpo`). Each click calls `switchVariant(v)` which updates `selectedVariant` and re-runs `loadDashboardData()`.
- `#admin-export-lexicon` — fetches **both** `live_guesses` and `live_guesses_wgpo` collections in parallel, filters to `reject_reason == 'not_in_lexicon'`, sorts by date then by `client_timestamp`, and downloads a CSV with columns `date, variant, word, session_id, nickname, t_seconds, client_timestamp_iso`. The export is **all dates and both variants** in a single file regardless of the currently selected date — the date/variant pickers only affect the replay viewer below, not the export.

`#admin-puzzle-info` re-derives and displays the puzzle for the selected (date, variant): common letter and the seven secret words, by calling `puzzleForDateVariant(dateStr, variant)`.

### 11.3 Puzzle reconstruction

`admin.js` contains its own copies of `mulberry32`, `seedForDateStr`, `hammingDistance`, `differsFromAllBy`, `minSecretHammingForDate`, `pickPuzzle`, and `puzzleForDateVariant`, **duplicated verbatim** from `script.js`. This is intentional — `admin.html` is a separate page that doesn't load `script.js` (which would try to attach event listeners to elements that don't exist on the admin page), and the project doesn't use modules. If those functions, `PAIRWISE_HAMMING_FROM_DATE`, or the wgpo seed-salt (`':wgpo'`) ever change in `script.js`, they must be updated in `admin.js` too, or daily-mode replays will silently mismatch. Both pages load `offensive-secrets.js` and pass `offensiveSecretsForDate(dateStr)` into `pickPuzzle`; that helper is not copied. The `excludeWords` parameter on `pickPuzzle` must match in both files.

### 11.4 Loading & grouping live guesses

`loadDashboardData()` queries `db.collection(liveGuessesCollection(selectedVariant)).where('date','==',selectedDate).get()` and feeds the results to `groupAndStat(docs)`:

- Groups documents by `session_id`.
- Within each session, sorts entries ascending by `entrySortKey(e)` — `client_timestamp` if present, else `timestamp.toMillis()`, else `t * 1000`, else 0. This handles old data missing some fields without crashing.
- Picks the most recent non-null `nickname` seen in that session as the displayed name.
- Computes `stats`: `validCount`, `invalidCount`, `rejectCounts` (per reject reason), `elapsed` (last `t`), and `finished` (true iff simulating the session's valid guesses on a fresh board fully reveals it).
- Sorts sessions: finished first, then by `validCount` descending, then by first-activity ascending.

### 11.5 Sessions list

Each session is rendered as an `.admin-session-card` (left column) showing the nickname (or "anonymous"), a `Finished` / `In progress` badge, valid/invalid guess counts, the `not in lexicon` count if non-zero, the elapsed time, and a truncated session id. Clicking a card calls `openSession(idx)`.

### 11.6 Replay viewer

The replay panel reuses the same DOM idiom as Past 7 — vertical stepper to the left of the 7×7 board, column-feedback strip below, guess log underneath — but the entry data structure is richer because it includes invalid attempts. State:

- `replayBoard` — `{ revealed, wrongPos, columnReds, validApplied[] }` rebuilt from scratch on every `jumpReplayTo(step)` call. Like Past 7, we don't try to "un-apply" guesses; we just replay valid ones from the start up to `step - 1`.
- `replayStep` — index of the next entry to apply (0..N).
- `replayDiff` — produced by `diffBoards(before, after, guessWord, valid)`. For valid entries it captures the new greens, yellows, and reds produced by that guess; for invalid entries it returns empty sets but still carries `guessWord` so the renderer can show ghost letters in unfinished rows. For invalid entries the board does NOT advance — `before` and `after` are the same snapshot.

`renderReplayBoard()` mirrors Past 7's renderer (greens, yellow grid, column reds, ghost letters, `.diff-new` highlighting). `renderReplayLog()` adds two extras for the admin view:

- `.admin-invalid` class on `<li>` elements for invalid entries, which gives them a light-red wash and the attempted word a strikethrough.
- A `.admin-reject-reason` badge at the right showing the human-readable reason (`'not in lexicon'`, `'duplicate'`, …).

Keyboard shortcuts: while the dashboard is visible, `ArrowUp` / `ArrowDown` step the replay backward/forward. Clicking any log entry jumps to that step.

### 11.7 Cost / privacy notes

- Each daily-mode guess (valid or invalid) is one Firestore write. Free tier (20K writes/day) covers a few hundred daily players easily.
- Practice mode is **not** logged to keep write volume bounded — a single player could otherwise generate hundreds of guesses per session.
- The `session_id` is a per-device anonymous UUID stored in `localStorage('seven_sevens_session_id')`. It rolls over if a player clears site data and is shared across the two daily variants on the same device.
- `nickname` is captured from `localStorage('seven_sevens_nickname')` (the same value the player chose at score-submission time). For brand-new players who have never submitted, `nickname` will be `null` until they finish their first daily and submit.
