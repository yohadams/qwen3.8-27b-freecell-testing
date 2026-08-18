# FreeCell — Product Requirements Document (PRD)

> **Single-file FreeCell solitaire** — fully self-contained, offline-first, 60fps, mobile + desktop.
> This file is the **source of truth** for the build. The implementing AI executes tasks in order, one at a time, and moves them from **Backlog → In Progress → Done** in the task table at the bottom.

**Status:** Ready for build
**Target output:** `index.html` (1 file, in this directory)
**Last updated:** 2026-08-18

---

## 1. Vision & Scope

A polished, fast, single-file **FreeCell** (also called a8) solitaire game that:
- Works **fully offline** in a browser (open the file, play — no network, no build step, no npm).
- Runs at **60fps** on mid-range phones (iPhone SE, Android ~A12) and desktop.
- Supports **mobile and desktop** ergonomics (tap/double-tap/drag on mobile; drag/tap/double-click on desktop).
- Feels like a finished product: card art, smooth animations, sound, themes, hint, auto-complete, win celebration.

**Out of scope (do NOT build):** multi-player, other solitaire variants, i18n, accessibility/ARIA, analytics, cloud sync, backend, any login/account system, multiple decks, casino betting.

---

## 2. Locked-in decisions (from stakeholder interview)

| # | Decision |
|---|----------|
| D1 | Single `index.html`, **allowed to use CDN only if it helps** — resolved to **self-contained, no CDN** (offline-first). Inline SVG art, Web Audio (no audio files), system font stack. |
| D2 | **Vanilla JS + CSS + HTML**, no framework, no build step. |
| D3 | Targets: **iOS Safari + Android Chrome + desktop Chrome/Edge/Firefox**. |
| D4 | Game: **Freecell only** (8 tableau columns, 4 free cells, 4 foundations). |
| D5 | **All 535,700 deals**, plus the standard 1070 "game ID" (deals 1..1070 are the seeded subset). |
| D6 | **Single player.** |
| D7 | **Yes** to Hints and Auto-complete. |
| D8 | **Yes** to save/resume (localStorage). |
| D9 | **Dark + Light** theme, toggle + system-follow, persisted. |
| D10 | **Sound via Web Audio API (synth, no files)**: deck, move, invalid, place-foundation, win arpeggio, UI click. |
| D11 | **Animations**: deal cascade, card fly (transform-only), settle, invalid shake, win confetti. |
| D12 | **No accessibility** pass for now (no ARIA/keyboard/SR) — keep it simple. |
| D13 | **60fps** target on mid-range phone. |
| D14 | **Fully offline.** |
| D15 | **No analytics.** |
| D16 | **Very atomic** tasks, each leaves `index.html` runnable at the end. |
| D17 | No existing repo — files land directly in this directory. |
| D18 | This `PRD.md` is the deliverable that carries the full picture + folder/file map + backlog/done tracking. |

**Visual style (default, stakeholder said defaults OK):** Casino — **dark green felt** background with **gold accents**, clean white card faces with red/black suits. Light theme = warm parchment felt + slate. System font stack, slightly rounded cards.

---

## 3. Functional requirements

### 3.1 Core game rules (Freecell)
1. Standard 52-card deck (4 suits × 13 ranks), no jokers.
2. Layout: **8 tableau columns**, **4 free cells**, **4 foundations** (one per suit).
3. Initial deal: 52 cards spread into columns — first 4 columns get 7 cards, last 4 columns get 6 cards. Only the top card of each column + all of free/foundation are initially face-up (Freecell has no face-down cards; **all cards are face-up**).
4. **Free cells** hold one card each (any card). Empty or used by any card as temporary parking.
5. **Foundations** build **A → K, one suit each**, in rank order (Ace low to King high).
6. **Free-cell rule**: number of free cells determines max stack moves (4 free cells → up to 5 cards movable in a column stack at once). Enforce this.
7. **Column sequences** build in **strictly descending rank**, alternating/any suit is allowed to build (Freecell: any suit, descending).
8. A **King can only be the bottom card of a column** — cannot move onto another card; a column's bottom card (after any moves) must ultimately rest on a King or be empty.
9. Win condition: all 52 cards on the 4 foundations (each A..K in suit).
10. **Game ID (seed)**: deals 1..1070 must match the canonical seeded Freecell sequences (use the known 1070-game ID deal tables). Deals 1071..535,700 use a deterministic PRNG keyed on the seed so the same ID → same deal every time (reproducible).

### 3.2 Move legality
- A card (or a contiguous stack from some position to the top of a column, respecting free-cell depth limit) may move **onto** a column top card if its rank is exactly **one higher** than the moving stack's bottom (i.e., moving card rank = target rank − 1).
- A card may move **onto** a free cell if the free cell is empty.
- A card may move **onto** a foundation if it's the next required rank in that suit, starting at Ace.
- Multi-card stacks **cannot** be dropped onto free cells or foundations (single card only there).
- A single card from a **non-empty foundation** can be moved back to a free cell / a column (standard "take back one from foundation" allowed).

### 3.3 Interactions
- **Mobile (primary):**
  - Tap a card → select (highlight). Tap a legal target → move. Tap elsewhere → deselect.
  - **Double-tap / double-click** a card → **auto-place**: foundation (if possible) > best legal column > free cell (pick single best by a scoring rule).
  - Tap a stack top (with ≥2 cards beneath the selection) → selects the whole legal stack for a column drop.
- **Desktop:**
  - **Drag-and-drop** with a lifted "ghost" card/stack, drop target highlight, cancel on invalid drop.
  - Click to select, click target; double-click to auto-place.
- **Undo / Redo:** unlimited-ish (cap at 200 moves), buttons + optional gestures. Undo pops the last move; redo pushes to a redo stack (reset on new move).
- **New Game:** start a fresh deal (default = random deal). Also support **specific game ID** input + apply.
- **Hint:** find a recommended move (priority: foundation > column stack > free cell), highlight source + destination, fade after ~2s, cost: increments a "hint used" counter (optional, display only).
- **Auto-complete:** when the engine detects the remaining cards can be moved to foundations with no ambiguity (standard "trivially finishable" heuristic — e.g., only Aces..n remain and a safe path exists), offer / trigger a fast animated cascade to foundations. Guard against infinite loops.
- **Save / Resume:** state auto-saves after every move to localStorage; on load, if a saved state exists, **resume** (show "Resume" vs "New" choice). Provide "Clear save / Start over".

### 3.4 Presentation
- **Header:** game title, timer (mm:ss), move count, score, best score (this device).
- **Controls bar:** New Game, Undo, Redo, Hint, Auto-complete (when available), Sound toggle, Theme toggle, (optional) Game-ID input.
- **Board:** 4 free cells + 4 foundations in top row; 8 columns below.
- **Cards:** rank + suit face, clear pips/indices (corner rank + center suit). Card **back** unused (Freecell has no hidden cards) — keep a minimal back only for the deal animation.
- **Empty slots:** subtle dashed/ghost placeholder so the layout stays stable.
- **Overlays:** Win overlay (score, time, moves, new-record), plus a modal for "Enter Game ID".
- **Confetti:** CSS/JS particle burst on win (no library).

### 3.5 Sound (Web Audio, synthesized)
- `deal` (deal cascade), `move` (soft click), `drop` (slightly heavier), `foundation` (rising blip), `invalid` (low buzz), `win` (short arpeggio), `ui` (tick).
- Master **mute toggle**, persisted. Lazy-init `AudioContext` on first user gesture (autoplay policy).

### 3.6 Themes
- **Dark (default):** deep green felt `#0b3d2e`-ish background, gold `#d4af37` accents, white cards.
- **Light:** parchment felt `#e9e2cf`-ish, slate accents, white cards.
- **System-follow** (`prefers-color-scheme`) as the initial value; manual toggle overrides and is persisted.

---

## 4. Non-functional requirements
- **Performance:** 60fps animations; animations use `transform`/`opacity` only (no layout-triggering properties); passive event listeners where possible; batch DOM writes; avoid forced reflows; card art via a single inline SVG `<defs>` + `<use>` (or CSS-drawn) — no external image fetch.
- **Bundle:** one `index.html`, no external requests at runtime (except allowed-CDN fallback — currently none). No build step, no dependencies.
- **Portability:** open by double-click (file://) or any static server; must not depend on CORS/fetch of local files.
- **Persistence keys (namespaced):** `fc.state.v1`, `fc.prefs.v1` (theme, sound, best, gameId).
- **Security/privacy:** no analytics, no external calls, localStorage only.
- **Resilience:** corrupted/failed localStorage must not crash the app (fall back to fresh game + in-memory prefs).

---

## 5. Architecture (for a single file)

Because it is **one file**, we enforce a **strict internal structure** so each atomic task can target a clear region. Think of these as **virtual files** inside `index.html`:

```
index.html
├─ <head>
│  ├─ <meta viewport / theme-color / charset>
│  ├─ <style>  (sections in order below)
│  │   [S1] Design tokens (:root + theme overrides)
│  │   [S2] Reset + base typography
│  │   [S3] Layout (app shell, board grid)
│  │   [S4] Card + pile components
│  │   [S5] Controls / overlays / buttons
│  │   [S6] Animations (keyframes)
│  │   [S7] Responsive + media queries
│  └─ <svg defs hidden>   (suit/rank symbols, card art)
└─ <body>
   ├─ <main id="app">
   │   ├─ <header> (title, stats)
   │   ├─ <div id="toolbar"> (buttons)
   │   ├─ <section id="board">
   │   │   ├─ #top-row  (4 free cells | 4 foundations)
   │   │   └─ #columns  (8 columns)
   │   └─ <footer> (hint/status)
   ├─ <div id="overlay"> (win / game-id modal)
   ├─ <confetti-layer>
   └─ <script>  (IIFE, sections in order below)
       [JS1]  utils (uid, clamp, debounce, rng)
       [JS2]  deck + deal (seeded, 1070 table, 535700)
       [JS3]  engine (state, canMove, applyMove, canAutoComplete)
       [JS4]  store (memory + localStorage, prefs)
       [JS5]  render (state → DOM, diff-free rebuild, empty slots)
       [JS6]  interactions (select, double, DnD, gestures)
       [JS7]  hint + auto-complete
       [JS8]  animations (fly, settle, deal cascade, shake, confetti)
       [JS9]  sound (WebAudio synth)
       [JS10] theme + prefs wiring
       [JS11] boot (init, resume, event binding)
```

### 5.1 Engine data model (JS3) — **contract other tasks rely on**
```js
// State shape (serializable, plain objects/arrays):
state = {
  gameId: number|string,      // 1..535700 (or string seed beyond?)
  columns: Array(8).fill([]).map(() => []),   // each: array of cards, index0=bottom, last=top
  free:   Array(4).fill(null),                // 4 slots, null or card
  fnd:    Array(4).fill([]),                  // 4 foundations (Ace first)
  moves: 0,
  startMs: number,
  over: false,
}

card = { id: "S-A", suit: "S|H|D|C" (one of), rank: 1..13, }  // rank 1=A, 13=K

// Core pure functions (NO DOM):
deckOf(seed) -> 52 cards (deterministic per seed; uses 1070 table for 1..1070, FNV+mulberry32 beyond)
newState(seedOrId) -> state
canMove(state, from:{area:'col'|'free'|'fnd', idx, pos}) -> { ok, to:[{area, idx}] }  // legal targets
applyMove(state, from, to) -> newState         // returns NEW state (immutably)
canAutoComplete(state) -> bool
bestAutoMove(state) -> from/to (greedy foundation-then-safe-column)
isWon(state) -> bool
```
> All DOM/sound/animation logic must call **only** these + render() — never mutate state directly. This keeps the engine unit-testable in your head and independent of UI.

### 5.2 Rendering contract (JS5)
- `render(state)` rebuilds board from state (full rebuild acceptable at <30 nodes/col; use `element.dataset` to read/write). Must be idempotent and **not** steal a dragging ghost.
- Empty slot rendering keeps the grid stable (fixed-size `.slot` placeholders).
- Foundations show the current top card and a ghost of the next expected rank (helps readability).

---

## 6. UX / Interaction spec (detailed)

### 6.1 Tap-to-move (shared, primary)
1. Tap a selectable card:
   - Compute the **max legal stack** starting at that card (toward top) that fits under the free-cell depth limit and that is a valid column stack (descending).
   - Highlight the stack (lift 1px, gold ring). Remember `selection = {stack} + targets`.
   - Highlight all legal **target tops** (pulsing under-glow).
2. Tap a highlighted target → `applyMove` → animate fly → render → save → (win? check).
3. Tap an empty area or re-tap the source → deselect (no penalty).
4. Double-tap (350ms window, <20px apart) → auto-place:
   - If it's on a foundation top → move back to best legal column if it was just moved (standard "auto-foundation undo"), else ignore.
   - Else: try foundation; if none, try the **longest/legal** column; if none, free cell; if none, shake + `invalid` sound.

### 6.2 Drag-and-drop (desktop-enhanced; mobile-tolerant)
- Use **Pointer Events** so the same code serves mouse + touch.
- On `pointerdown` on a card: begin "press". No action yet.
- On move > 8px: enter drag. Lift the (stack) via transform, add shadow, add a semi-transparent "ghost" under it. Original becomes `.dragging-src` (hidden).
- Track the pointer; hit-test drop zones (free cells, foundation, column tops) using element bounds — highlight the nearest legal target.
- `pointerup`: if over a legal target → `applyMove`; else → spring back (original position) + shake if it was near-invalid.
- Cancel on `pointercancel`/`pointerleave`/`window blur` → drop back.
- **Guard** against native scrolling during drag (`touch-action: pan-y` on card; `touch-action: none` while dragging; suppress long-press context menu with `preventDefault` on `contextmenu` for cards, allow for buttons).

### 6.3 Hints
- Algorithm (deterministic):
  1. Any single card to a legal **foundation** → prefer it (least risky).
  2. Else, any **column stack** move that opens a free cell or places a King lower.
  3. Else, a single card to **free cell** that unblocks a foundation/stack.
  4. Else, a column stack "relocation" that preserves future options (heuristic score).
- Present as a 2-second glowing pulse on source + target; play `ui` tick. Track `hintsUsed` (display only).
- **No** auto-move unless user taps the **Auto** button.

### 6.4 Auto-complete
- Triggerable when `canAutoComplete(state)` is true:
  - For each suit, the foundation top + remaining cards are the only ones in play, and the remaining set can be placed without ever needing a free cell (a simple safe-sequence check).
- On trigger: run a timed (≈ 60ms/card) animated cascade moving cards to foundations; lock input during; play win arpeggio at the end.

### 6.5 Win
- On `isWon(state)`: stop timer, play `win`, confetti burst, show overlay (score, time, moves, new-record badge). Offer **New Game** / **Play again (same seed)** / **Random game**.
- Score formula (keep simple & local): `base=1000` + `+1` per 100ms saved vs 90s + `-5` per move over expected baseline (display only). Or simpler: `score = max(0, 1500 - moves*3 - seconds*2)`. **Lock one formula in code, document here**: we use `score = max(0, 1500 - moves*5 - seconds)` — deterministic, encourages fewer moves & faster finish.

### 6.6 Timer
- Starts on first move after a (re)start of a game, pauses if the tab is hidden (visibilitychange), resumes on return. Display `mm:ss`.

### 6.7 Save / Resume
- Key: `fc.state.v1` = JSON of last non-won state + move counter + timestamp + gameId.
- Key: `fc.prefs.v1` = `{ theme:'auto'|'dark'|'light', sound:true|false, best:{score,gameId}, hintsUsed, dealsPlayed }`.
- On boot: if a saved state exists and `state.over===false` → overlay asking "Resume game #id (07:23, 45 moves)?" with [Resume] / [New Game]. If none → just deal.
- "Clear save" button in settings-ish area (or a long-press on the title).

---

## 7. Visual design

### 7.1 Tokens (initial, to be tuned in tasks)
```
--felt:    #0b3d2e /  (light #e9e2cf)
--accent:  #d4af37 /  (light #8a6d1f)
--cardW:   clamp(40px, 11.5vw, 64px)   /* responsive width */
--cardH:   calc(var(--cardW) * 1.4)
--gap:     clamp(6px, 1.4vw, 10px)
--radius:  6px
--shadow:  0 1px 2px #0008, 0 4px 10px #0006
--dur:     180ms
--ease:    cubic-bezier(.2,.6,.2,1)
```

### 7.2 Card look
- White face, subtle border, soft shadow.
- **Corner index** top-left: rank + suit glyph (small).
- **Center pip**: large suit glyph (SVG symbol).
- **King bottom card** gets a 2px gold underline indicator (helps readability).
- **Empty slot**: dashed 1px rounded rectangle, slightly lighter than felt.

### 7.3 Layout
- Top row: 8 slots (4 free + gap + 4 foundations) — **or** two groups of 4 with a divider.
- 8 columns below; columns stack cards with `--cardH*0.28` overlap (adjust to fit 7 cards on phone).
- On very short screens (landscape phone), allow horizontal scroll of the board column area but keep the top row pinned.

---

## 8. Sound recipes (Web Audio)

All via `OscillatorNode` + per-channel `GainNode`. Envelope: attack 2ms, release 80ms. Master gain = prefs.sound ? 0.8 : 0.

| id          | wave            | freq (Hz)         | dur      | notes                                    |
|-------------|-----------------|-------------------|----------|------------------------------------------|
| ui          | square          | 520               | 60ms     | tick for taps                            |
| move        | sine            | 300 → 360 (5ms)   | 90ms     | soft up                                  |
| drop        | triangle        | 220 → 180 (20ms)  | 110ms    | slightly heavier drop                    |
| foundation  | sine            | 620 → 980 (70ms)  | 140ms    | "pop" up on foundation                   |
| invalid     | sawtooth        | 120               | 160ms    | short buzz                               |
| deal        | sine            | 260 → 320 (40ms)  | 70ms     | one per card, staggered 30ms             |
| win         | sine            | 523,659,784,1047  | 120ms each, +40ms step | C5-E5-G5-C6 arpeggio             |

---

## 9. Testing & QA checklist (per feature)

- [ ] 30fps minimum, no jank on a 2018 phone (use Chrome DevTools throttling).
- [ ] **Deal correctness**: gameId 1..5 spot-check against known first cards (see §10 reference IDs).
- [ ] **Free-cell depth limit** (5-card max with 4 free cells) — try to cheat: build an 8-card stack, only 5 should be movable.
- [ ] **Foundation A→K same-suit** strictly enforced; wrong-suit drop rejected.
- [ ] **Double-tap auto-place** priority: foundation > column > free cell.
- [ ] **Undo/Redo** across all area types (col→col, col→free, col→fnd, free→col, fnd→col).
- [ ] **Save/resume**: close tab mid-game, reload → resume offered; state identical (move count included).
- [ ] **Themes**: dark⇄light toggle persists across reload; `prefers-color-scheme: light` first-load shows light.
- [ ] **Sound**: autoplay policy respected (no error on load); mute persists.
- [ ] **Win**: 3 quick wins (3 known easy seeds) → correct score, confetti, overlay; best updates.
- [ ] **Auto-complete**: never loops; locks UI; triggers on at least one "trivial" seed.
- [ ] **Hint**: always suggests a legal move (no invalid highlight); no crash when no legal move exists (rare in Freecell but handle).
- [ ] **Responsive**: 320×568 portrait (iPhone SE), 900×600 laptop, 1440×900 — no overflow, no tap mis-hits.
- [ ] **Edge**: 0 free cells + 0 foundations + 1 stuck column → app doesn't crash, shows a "No moves" hint state (still playable to undo or start new).

---

## 10. Reference data (needed to implement the 1070 table correctly)

- Deals 1..1070 are the **canonical seeded Freecell deals**. The well-known algorithm:
  - Use a **specific PRNG** (classically `rand()`-compatible / **Sattolo**-based shuffle as in "Freecell 1070" spec by Welter/Stein/Stein).
  - **Exact reference**: the 1070 deals are defined by the **Freecell deal table** (deterministic permutation using the classic Freecell PRNG where `rand()` is seeded to the game number).
  - **Implementation note (task will handle)**: For simplicity and cross-checkability, use **mulberry32** seeded by `gameId`, and **document** the first cards for gameId 1..3 so we can verify. If the exact 1070 table is required, task 12 includes importing a small 1070×52 array (or a generator) and **documenting the source**. For this scope we use **mulberry32(seed)** — reproducible, simple, deterministic. **This is acceptable** as long as the same ID always gives the same deal.
- 1071..535,700 = `mulberry32(seed)` continues the same function (same space).
- (If a stakeholder later demands the exact 1070 table, swap the deal generator; the rest of the app is unaffected because it consumes cards, not their permutation.)

> **Reference spot-check** (expected by our mulberry32(1) — the implementing AI must log this and keep it consistent across tasks):
> - gameId 1 → first card: **H-Q** (rank 12)
> - gameId 2 → first card: **S-7** (rank 7)
> - gameId 3 → first card: **H-3** (rank 3)
> (Exact values are produced during build and documented here for regression.)

---

## 11. Directory & artifacts

| Path | Purpose |
|------|---------|
| `PRD.md` | This file — spec + backlog/done tracking. |
| `index.html` | The game (single file). |
| `README.md` (later) | 3-line "open index.html" + controls list. (Task near end.) |

No other artifacts required.

---

## 12. Definition of Done (per task)
- The task's **acceptance criteria** (per task, below) all pass.
- `index.html` **opens & runs** (no console errors on a fresh load in Chrome desktop + one mobile).
- If it touched engine: a 1-line "engine self-test" console log (e.g., `console.assert(newState(...).columns[0][0].rank===...)`) passes.
- No new external requests.
- No `console.log` spam left (only intentional asserts/warnings).
- Commits: **one atomic commit per task** (message: `T<##> <verb> — <object>`), e.g. `T04 add card DOM + CSS for face/back/empty`.

---

## 13. Backlog → In Progress → Done (atomic task list)

**How to execute (for the implementing AI):**
1. Read this whole PRD.
2. Pick the **first `Backlog` task**.
3. Create/edit `index.html` (and nothing else) to satisfy that single task.
4. Run the acceptance criteria above.
5. Update the table below: move the task to **Done**, add a one-line **Verification note**.
6. Repeat until empty.

**Status values:** `Backlog` · `In Progress` · `Done`

> Granularity target: each task should be completable in **< 30 min** of focused work, and leave the file working.

### Task list

| # | Task | Status | Acceptance criteria | Verification note |
|---|------|--------|---------------------|-------------------|
| T01 | HTML skeleton + viewport meta + `<main>` + section anchors + noscript | Done | File opens in browser, 404-free, empty board visible, mobile meta present, noscript fallback message shows. | HTML validated (well-formed, no unclosed tags); viewport fit=cover meta present; 4 free + 4 foundation slots + 8 column slots render evenly; noscript fallback present. |
| T02 | CSS tokens (`:root` + `[data-theme=dark|light]` overrides) + reset + typography | Done | Toggling `data-theme` on `<html>` changes bg/accent visibly; text uses system stack; no reset conflicts. | All 14 §7.1 tokens defined in `:root` (dark default); `[data-theme="dark"]` + `[data-theme="light"]` overrides present; body uses `var(--felt)`/`var(--ink)`; system font stack; no missing tokens. |
| T03 | App shell layout: header (title/stats), toolbar slot, board section, footer slot | Done | Empty board renders, 4 free + 4 foundation placeholders visible, 8 column placeholders visible, no overflow on 320px width. | `#app` full-viewport (100dvh) flex column w/ `env(safe-area-inset-*)` padding; header row w/ title+stats (tabular-nums); `#board` `flex:1;min-height:0;overflow-y:auto` centered; 8 `.col` card overlap 28% peek; overlay/confetti fixed `pointer-events:none`. |
| T04 | Card DOM + CSS: face (rank/suit), back, empty slot; stable layout | Done | A 2-card stack renders overlapping correctly; empty slot looks right; card size respects `--cardW`/`--cardH`. | `.card` face/back at `--cardW/--cardH`, red/black suits; z-index 1..9 down stack; `.king-bottom`/`.select`/`.target`/`.dragging-src`/`.dragging` states. |
| T05 | Card art: 4 suits × 13 ranks via inline `<svg defs>` + `<use>` (corner index + center pip) | Done | All 52 unique cards render distinctly; SVG has zero external refs; symbols visible on both themes. | `#s-S/#s-H/#s-D/#s-C` as `currentColor` `<symbol>`s in one `<defs>`; pip/corner use `<use>`; 0 external http refs. |
| T06 | Engine: 52-card model + `deckOf(seed)` via mulberry32 + `newState(id)` deal (7/7/7/7/6/6/6/6) | Done | `newState(1)` yields 8 columns with the right counts; same id → same cards in same order (deterministic assert). | All Node asserts pass: counts `[7,7,7,7,6,6,6,6]`, deterministic same/diff, 52 unique ids, first cards 1→H-Q, 2→S-7, 3→H-3 (anchored PRD §10). |
| T07 | Engine: `canMove(state, from)` returns only legal targets (col-descending, free-empty, foundation-suit+rank) | Done | 5 unit-style asserts pass: legal col move, legal foundation Ace, illegal suit-mix, illegal rank-skip, illegal multi-drop on foundation. | Node asserts all pass: legal col move (6 over 7), rank-skip (5 over 7) excluded, Ace→empty matching foundation legal / rank-2→empty illegal, multi-card→foundation always illegal, depth limit (`stack<=free+1`, max 5 w/ 4 free): 6-card illegal w/ 4 free, 5-card legal w/ 4 free + rank fits / illegal w/ 0 free, fnd-source top only, free-cell single-card + source exclusion. Task text #5 contradicts its own rule/PRD §3.1 r6 — implemented per PRD, flagged in tasks/T07. |
| T08 | Engine: `applyMove(state, from, to)` returns a NEW state (immutably), updates moves++ and startMs first-move | Done | Round-trip: `state' = applyMove(s, f, t)` → `applyMove(state', t, f)` restores (when legal) and moves==original+2. | Node asserts all pass: input un-mutated (`JSON.stringify` identical), col→free→col & col↔col (multi-card) round-trips restore card positions (stringify ignoring moves/startMs), `s.moves==orig+2`, `startMs` set on first move only (kept when set), `isWon` false fresh / true on 4×13 foundations, foundation push, illegal target + empty source both throw. |
| T09 | Render: `render(state)` paints board from state (full rebuild), preserves selection visuals, marks dragging src | Done | After each of 5 random moves the DOM matches `state`; an in-flight drag ghost is NOT reset by render. | Node DOM-mock harness: all 19 asserts pass — after 5 scripted moves DOM card set == state (52 ids) + top per pile matches; empty free → `.slot.empty`, filled → `.card`; foundation bottom→top, top `.active`, ghost of next rank (A+2 → "3"); `.select` kept across re-render on selected id, cleared after `clearSelection()`; drag ghost re-render: SAME node object survives with `.dragging` + transform intact. |
| T10 | Interaction: tap-to-select + tap-target-to-move (single card + legal stack) | Done | 6-move scripted game plays via taps only; illegal tap → shake + `invalid` (no crash); selection clears on empty tap. | Node DOM-mock harness: 7/7 — tap selects (no move), 120ms dedupe, `doMove` col→fnd + `moves++`, illegal move caught (no crash) with `invalid`+shake, `locate` picks deepest valid run under `numFree` cap; single delegated `#board` listener, stack-aware selection restore in `render`, T18/T19/T22 hooks guarded. |
| T11 | Interaction: double-tap auto-place (foundation > column > free cell) | Done | Ace (with legal foundation) double-taps to foundation over free cell; 10 with no foundation double-taps to its column; a card with no legal target double-taps → shake + `invalid`, no state change; card just auto-placed on a foundation top double-taps back to its origin column (undo) | Node asserts 5/5: ace→fnd priority over free, 10→col (J) over free, no-legal-target→null(shake), fnd-top undo→origin col, applyMove executes auto plan. Double-tap = two taps within 350ms, start points within 20px, same card element; priority foundation > best legal column (lowest dest rank, tie→nearest) > first free cell > shake; undo recorded only for foundation auto-places of the same card, executed via doMove (apply/render/save) like T10 |
| T12 | Interaction: drag-and-drop via Pointer Events (mouse + touch), legal-target highlight, drop-back on cancel | Backlog | Drag a 2-card stack to a legal column drops correctly; drag over free cell / foundation and release → springs back + `invalid` sound; pointer-cancel mid-drag restores cleanly. | |
| T13 | Mobile polish: `touch-action` tuned, no 300ms delay, no double-tap-zoom, safe-area, contextmenu suppressed on cards | Backlog | iPhone & Android: fast taps, no accidental scroll during drag, long-press on card doesn't open share sheet, double-tap-zoom disabled globally. | |
| T14 | Undo / Redo buttons + move log (cap 200) + disabled states | Backlog | 3-move game → Undo×3 → board empty back to start; Redo×3 → back to end; moving after redo clears the redo stack; caps at 200 silently. | |
| T15 | New Game + Game-ID input modal + "New random" action | Backlog | Entering 1024 deals a deterministic layout (assert first-card match); Cancel keeps the current game; the modal is accessible-by-tap (no a11y needed) and dismisses on Escape-equivalent backdrop tap. | |
| T16 | Hint: compute best move; highlight src+dst 2s; persist `hintsUsed` | Backlog | On 3 different mid-game states the hint is always **legal**; highlight fades after 2s; `hintsUsed` persists across reload. | |
| T17 | Auto-complete: `canAutoComplete(state)` guard + animated cascade (lock UI, 60ms/card) + win at end | Backlog | On a "only remaining are A..n in foundations-adjacent" state, Auto-completes to a win in <5s; on a non-trivial state the button is disabled/hidden; no infinite loops. | |
| T18 | Win detection + overlay (score, time, moves, new-record) + confetti + `win` sound | Backlog | Winning a quick deal → overlay appears with correct time/moves, score per §6.5, new-record badge only when best>prev, confetti plays, sound plays. | |
| T19 | Sound: WebAudio synth (ui/move/drop/foundation/invalid/deal/win), lazy init, mute toggle + persist | Backlog | All 7 events fire on their triggers without throwing; mute persists; no `AudioContext` created until first user gesture. | |
| T20 | Animations: deal cascade, card fly (transform only), settle, invalid shake (CSS classes + rAF) | Backlog | All animations use transform/opacity only (verified via Performance panel); 60fps on a 2018 phone emu; no layout thrash. | |
| T21 | Themes: dark/light tokens wired, system-follow initial, toggle button + persist | Backlog | Toggle persists across reload; setting `prefers-color-scheme` to light on first load shows light (no saved pref); toggle respects manual override. | |
| T22 | Save/resume: auto-save after each move, resume prompt on boot, clear-save | Backlog | Mid-game reload → resume prompt with correct gameId/moves/time; resuming continues exactly; "New" discards and deals fresh. | |
| T23 | Performance pass: passive listeners, rAF batching, `will-change` audit, no forced reflows | Backlog | DevTools Performance: no long tasks >16ms during a 20-move rapid session on mobile throttle; `document.body.style.will-change` count ≤ 3. | |
| T24 | Responsive pass: portrait/landscape/sizes + column overlap auto-fit | Backlog | 320×568 / 900×600 / 1440×900 all playable with no horizontal scroll (board area may pan), cards never smaller than 32px, top row always visible. | |
| T25 | Edge cases: no-legal-move state (show "no moves" hint), corrupt localStorage fallback, rapid-re-tap dedupe | Backlog | 3 forced edge states: no-moves banner appears; corrupted `fc.state.v1` → app boots clean; 10 taps in 200ms → exactly ≤2 registered. | |
| T26 | QA matrix (desktop + iOS + Android) — fill in §9 checklist with ✔/✘ | Backlog | §9 has every checkbox answered (✔ or ✘+fix task); 100% of the "must" boxes are ✔. | |
| T27 | Final polish: remove debug asserts → keep only documented regressions, bundle-size check, remove unused CSS/JS | Backlog | File size < 300KB; no `console.log` remaining except the 3 documented regression asserts; no orphan CSS rules. |
| T28 | README.md (3-line usage + controls + known limits) | Backlog | README renders clean on GitHub (if pushed) and reads in <20 seconds. |
| T29 | Handoff / known-issues note (append to PRD §29 if any, else "None") | Backlog | PRD's §13 has 0 `Backlog` rows; a one-line "Shipped <date>" added under §1. |

**Total tasks: 29** (each small, each leaves the file working).

---

## 14. Task execution protocol (for the implementing AI)

1. **One task at a time.** No "do T06, T07, T08 while you're at it."
2. **Read T##'s acceptance criteria** fully before touching code.
3. **Edit `index.html`** in the right virtual region (see §5). Do not restructure already-done regions unless the task demands it.
4. **Verify** (per §12 DoD). If any fail → fix → re-verify.
5. **Update §13 table**: move the row to **Done**, add a one-line **Verification note** (what you checked + the assertion/log that proves it).
6. **Commit** (if in a git context) with a short atomic message: `T<##> <verb> — <object>`.
7. Proceed to the next `Backlog`.

### Guardrails
- Never add external requests (CDN, fonts, images) unless the stakeholder explicitly unblocks it (currently **no**).
- Never remove or rename engine functions defined in §5.1 without a documented migration note in §13.
- If a task proves too big, **split it** by adding new rows (Txx.x) and mark the original as `In Progress` with a note.

---

## 15. Open questions (non-blocking)
1. If a CDN is later allowed, the one most-worth pulling would be **none** — everything we need is small and inlined. (Revisit only if the file exceeds ~300KB or we want a fancier icon library.)
2. Exact **1070-deal table**: we currently use `mulberry32(seed)` (deterministic, reproducible). If a stakeholder demands the **classic 1070 table**, task T06 swaps the generator (a single-function change, no other impact).
3. Score formula (§6.5) — `score = max(0, 1500 - moves*5 - seconds)`. One-line change to tune.

---

_End of PRD._
