# Chess Repertoire Dashboard

A personal, Arabic (Egyptian dialect), right-to-left study dashboard for a chess improvement plan: openings, tactics, strategy and endgames, with a daily routine, spaced repetition and a rating goal linked to chess.com.

- **Live site:** https://ahmedsamy66.github.io/Chess-Repertoire/
- **Hosting:** GitHub Pages, from the `main` branch, root folder.
- **Stack:** one static HTML file with inline CSS and vanilla JavaScript. No framework, no build step, no backend, no dependencies.

> **For AI agents:** this README describes the whole project. You should not need to read `index.html` to understand it. Read the code only when you are changing behaviour. To change content (lines, puzzles, lessons, texts), edit `chess.json` only.

---

## 1. Repository layout

| File | Purpose |
|---|---|
| `index.html` | The entire app: markup, CSS, JS, SVG icon sprite, and three chess piece sets embedded as base64 SVG. About 230 KB. |
| `chess.json` | All content. The page fetches it at start-up. This is the file to edit for content changes. |
| `README.md` | This document. |
| `.nojekyll` | Tells GitHub Pages to serve files as-is. |

The page **must be served over HTTP(S)** (GitHub Pages, or any static server such as `python -m http.server`). Opened as `file://`, browsers block `fetch("chess.json")` and the page shows an error message telling the user to open the site link.

---

## 2. What the user sees

All UI text is Egyptian Arabic. The document is `lang="ar" dir="rtl"`; boards and move lists are forced `dir="ltr"`.

### Top bar (sticky)
Brand, page navigation, a **rating chip** (current chess.com rating; click = refresh), a **light/dark toggle**, and a **Settings** button. On screens ≤760px the page navigation moves to a **fixed bottom tab bar** with icons.

### Pages (hash routing: `#today`, `#openings`, `#tactics`, `#strategy`, `#endgames`)
1. **Today (`#today`)**, the home page:
   - Hero with `meta.title` / `meta.intro` and a **goal card**: current rating → target, a progress bar, points left, and a sparkline of recent rated games from chess.com with the target as a dashed line.
   - Four **stat tiles**: day streak, reviews due, items learned / total, minutes done today.
   - **Daily routine** checklist (`meta.routine`). It resets every day. Completing every step adds today to the streak.
   - **Puzzle of the day**: deterministic by date, preferring unsolved puzzles. Its button jumps to the puzzle in test mode.
   - **Due for review**: items whose spaced-repetition date has passed.
   - **Most-missed moves**: from test-mode mistakes.
   - **Progress** per section.
2. **Openings (`#openings`)**:
   - A **colour switch** (White / Black). It remembers the last repertoire used per colour.
   - A **repertoire dropdown** listing repertoires of that colour, with done/total and minutes.
   - The study component for that repertoire's lines.
   - Below it: "plans" cards and a "golden rule" box.
   - Lines after the first show where they branch from line 1 (computed automatically).
3. **Tactics (`#tactics`)**: a collapsible "method" card (`tactics.method` + `tactics.themes`), then the study component over `tactics.puzzles`.
4. **Strategy (`#strategy`)**: the study component over `strategy.lessons`.
5. **Endgames (`#endgames`)**: the study component over `endgames.positions`.

### The study component (shared by all four study pages)
- **Item dropdown**: shows "item N of M" and lists every item with a done ✓, a "due" badge and a missed-moves count. It has prev/next arrow buttons beside it.
- **Board**:
  - Highlights the last move and draws an arrow for it (can be turned off), with an animated piece slide.
  - Coordinates are shown. A flip button is available.
  - Swiping left or right on the board steps through moves (touch and mouse).
  - **Right-click drawing**, like Lichess: drag = arrow (knight moves draw an L-shape), click = circle.
    - Colours: default green, Shift = red, Alt = blue, Ctrl/Meta = yellow.
    - Redrawing the same shape in the same colour removes it.
    - Left click clears all drawings. Drawings are cleared when the position changes.
- **Controls**: first / prev / play-pause (autoplay every 1.3s) / next / last / flip, plus a progress bar, a ply counter and a "side to move" pill.
- **Comment box**: the note for the current move, or the item intro at ply 0, or test feedback.
- **Panel**: title, tags (theme, level, result), idea, bullet points, a **mode switch**, the move list (click a move to jump to it), and actions: hint (test mode only), mark as done, open the position in Lichess analysis, and copy the moves.
- **Modes**:
  - `test`: "solve it yourself". The user plays their side by click-click or drag-and-drop; the board auto-plays the opponent's replies (~650ms).
    - A wrong move: red squares, a sound, it is recorded as a "weak" move, and the hint square is highlighted from the 2nd try.
    - After 3 wrong tries, the correct move is played and the line continues.
    - Finishing updates spaced repetition (§4). A perfect run marks the item done and shows confetti.
    - Future moves are hidden as `•••`.
  - `hide`: "guess the next one". Browse mode with future moves hidden.
  - `browse`: "explanation". Free navigation with full notes.
- **Default modes**:
  - Openings: `browse`, with modes [browse, hide, test].
  - Tactics: `test`, with modes [test, browse].
  - Strategy and Endgames: `test`, with modes [test, hide, browse].
- **Keyboard** (when not typing): ←/→ step, Home/End, F flip, Space play/pause. In an open dropdown: ↑/↓, Enter, Esc.

### Settings dialog
- chess.com username and rating mode (rapid / blitz / bullet).
- Board colours: wood / green / blue / stone.
- Piece set: cburnett / merida / california.
- Scheme: auto / light / dark.
- Last-move arrows on/off, and sounds on/off. Sounds are synthesised with WebAudio; there are no audio files.
- Data tools: **download** the current data as `chess.json`, **upload** a JSON file (validated, then saved in `localStorage` and used instead of the site's file on that device), and **reset** to the site's `chess.json`.

---

## 3. `chess.json` schema

Every text field may mix Arabic with chess notation. The app automatically wraps SAN moves and squares in LTR-isolated spans, so write naturally, e.g. `"الفيل يطلع على f4 قبل e3"`.

```jsonc
{
  "meta": {
    "title": "string",            // hero title, also used in <title> and the brand subtitle
    "intro": "string",
    "goal": { "from": 1423, "to": 1800, "note": "string" },  // rating goal; "from" is used until chess.com answers
    "routineTitle": "string",
    "routine": [ { "minutes": 10, "label": "string", "hot": true } ],  // hot = highlighted
    "homework": "string"
  },
  "pages": [ { "id": "openings", "label": "الافتتاحيات" } ],  // labels only; ids must be openings|tactics|strategy|endgames (the "today" page is built in)

  "openings": {
    "intro": "string",
    "repertoires": [{
      "id": "london",              // stable id, used in progress keys
      "orientation": "w",          // "w" or "b": the side the user plays (board orientation and test-mode side)
      "tabTitle": "بالأبيض — لندن سيستم",  // a leading "بالأبيض —" / "بالأسود —" is stripped in the dropdown
      "tabSub": "string", "minutes": 10,
      "title": "string", "sub": "string",
      "plansTitle": "string", "plans": [ { "title": "string", "text": "string" } ],
      "goldenLabel": "string", "goldenText": "string",
      "lines": [{
        "name": "string",          // also part of the progress key; renaming resets that line's progress
        "intro": "string",
        "moves": [ Move ]           // always from the standard start position
      }]
    }]
  },

  "tactics": {
    "title": "string", "intro": "string",
    "method": { "title": "string", "steps": [ { "title": "string", "text": "string" } ] },
    "themes": [ { "name": "string", "cue": "string" } ],
    "puzzles": [ Item & { "theme": "string", "level": "string", "hint": "string" } ]
  },
  "strategy": { "title": "string", "intro": "string",
                "lessons":   [ Item & { "idea": "string", "points": ["string"] } ] },
  "endgames": { "title": "string", "intro": "string",
                "positions": [ Item & { "idea": "string", "points": ["string"], "result": "string" } ] }
}

// Item (tactics / strategy / endgames):
{ "id": "kebab-id",            // stable; part of progress keys
  "title": "string", "intro": "string",
  "fen": "full 6-field FEN",    // starting position
  "orientation": "w" | "b",     // the user's side in test mode
  "moves": [ Move ] }

// Move:
{ "san": "Nf3",                 // displayed text; must match the move
  "uci": "g1f3",                // what the engine applies; promotions add a piece letter: "b7b8q"
  "note": "string",             // the comment shown after this move
  "arrows": ["e2e4"],           // optional extra green arrows shown at this ply
  "circles": ["e5"] }           // optional green circles shown at this ply
```

**Rules that matter:**
- In test mode, moves alternate sides starting from the FEN's side to move. The user plays the plies whose colour equals `orientation`, and the app plays the others. A lesson may therefore start with an opponent move (the app plays it automatically).
- Every `uci` must be **legal**. On load and on upload, the app validates the structure and replays every line with its own legality checker, and rejects the file with an Arabic error naming the bad move. A failed site load shows an error screen instead of the dashboard.
- Keep `san` consistent with `uci` (the app displays SAN but checks UCI).
- **Chess correctness is the author's job.** Verify new content with an engine (for example Stockfish or python-chess) before committing. Earlier versions contained lessons that hung pieces.

---

## 4. Persistence (`localStorage`, prefix `chessdash:`)

Everything is per browser and per device. There is no account or sync.

| Key | Content |
|---|---|
| `settings` | `{username, mode, arrows, sound, theme, pieces, scheme}` |
| `done` | `{ progressKey: timestamp }`, items marked or completed |
| `srs` | `{ progressKey: {box, due, last} }`, spaced repetition. Box intervals in days: `[0,1,3,7,14,30]`. A perfect test moves up one box; any mistake resets to box 0. |
| `weak` | `{ progressKey: { plyIndex: {n, san} } }`, missed moves. `n` drops by 1 for each later run that gets that ply right. |
| `pos` | Last item per page (and ply, for openings), restored on load |
| `page` | Last page |
| `repByColor` | `{w: repId, b: repId}` |
| `routine` | `{date, done:[stepIndex]}` for today |
| `streakDays` | `["YYYY-MM-DD", …]`, days the whole routine was done (last 120 kept) |
| `rating:<user>` | Cached chess.com ratings `{at, rapid, blitz, bullet}` |
| `hist:<user>:<mode>` | `[[timestampMs, rating], …]`, the last ≤80 rated games, for the sparkline |
| `data`, `dataMeta` | Uploaded `chess.json` override and `{name, at}` |
| `tacticsFold` | Open/closed state of the tactics method card |

**Progress keys:**
- Openings: `op:<repertoire.id>/<line.name>`.
- Other sections: `<section>:<item.id>`, where section is `tactics`, `strategy` or `endgames`.

Changing an `id` or a line `name` orphans its progress.

---

## 5. External services

- **chess.com public API**, with no auth:
  - `/pub/player/<user>/stats` for the current rating.
  - `/pub/player/<user>/games/archives` and then the last 3 monthly archives, for the rating history.
  - Called on load and on rating-chip click, with timeouts. Failures show an Arabic status line and keep the cached values.
- **Google Fonts**, for Cairo. Falls back to system fonts.
- **Lichess**: outbound links only (`/analysis/<FEN>`).

---

## 6. Code map (`index.html`)

The single `<script>` is organised top to bottom:

1. **Constants and helpers**:
   - `PAGES`, `START_FEN`, `MODES`, `BOX_DAYS`.
   - `$`, `esc`, `icon(name)` (uses the `#i-*` SVG sprite), `rich(text)` (escape + LTR-isolate chess notation), `toast`, `store`.
2. **Settings and theme**: `applyTheme`. It sets `data-board`, `data-pieces`, `data-scheme` and `data-dark` on `<html>`; CSS custom properties do the rest.
3. **Progress and sound**: `isDone`, `setDone`, `recordWeak`, `opKey`, `sfx`, `confetti`.
4. **Chess engine** (minimal, no library):
   - `parseFen`, `applyUci`, `boardAt`, `colorAt`, `moveLabel`, `fenAt`, `lichessUrl`.
   - Legality: `canGo` (pseudo-legal, including castling and en passant), `inCheck`, `stepMove`, `legalTargets`, `badMoveIndex`.
   - It does not detect mate or stalemate and does not generate SAN; it only validates and applies the authored moves.
5. **Board rendering**:
   - `boardHtml`: 64 `.sq` divs, with pieces as `.pc.<color><type>` background images.
   - `arrowsHtml` (last-move arrow plus authored arrows and circles), `userDrawSvg` (right-click drawings), `animateLast`.
6. **`Study(options)`**: the reusable study component.
   - Options: `{key, el, modes, defaultMode, noun, revealOnLeave, onProgress, posExtra}`.
   - It returns `{setItems, select, render, stopAll, step, home, end, flip, togglePlay}`.
   - It owns the dropdown picker, test mode, pointer input (drag, click, swipe, right-click drawing) and rendering.
   - Items it receives are normalised objects: `{id,title,chipSub,fen,moves,orientation,intro,panelTitle,panelSub,points,theme,level,result,hint,doneKey,branchAt,testIntro}`.
7. **Pages**:
   - `allItems`, `dueItems`, `renderNav` (top nav and bottom tab bar), `setPage`.
   - Openings: `openingItems`, `renderRepTabs`, `setRep`, `renderOpeningExtras`.
   - Today: `renderToday`, `renderStats`, `puzzleOfDay`, `jumpTo`, routine and streak.
8. **Rating**: `refreshRating`, `renderGoal`, `renderSpark`.
9. **Settings dialog and data**: `validate(data)`, `applyData(data, source)`, `buildAll()`. `buildAll` rebuilds every page and creates the four `Study` instances.
10. **Keyboard** handler and **`init()`**:
    - `init` uses the stored uploaded `data` if it is valid.
    - Otherwise it uses `fetch("chess.json", {cache:"no-cache"})`.
    - Otherwise it shows an error.

**CSS:**
- It uses design tokens on `:root` (`--bg`, `--surface*`, `--ink`, `--muted`, `--accent*`, `--red`, `--amber`, `--blue`, `--sq-light`, `--sq-dark`, …), with dark values under `prefers-color-scheme` and `html[data-scheme]`.
- Breakpoints: 900px (study layout stacks), 760px (bottom tab bar), 620px (compact mobile).
- `prefers-reduced-motion` disables animations.

---

## 7. Making changes

- **Content**: edit `chess.json`, validate the chess, commit. GitHub Pages redeploys in about 1–2 minutes. Users who uploaded a file must press "رجّع الأصلية" (reset) in Settings to see the site's file.
- **UI or behaviour**: edit `index.html` directly. It is the source of truth, and there is no build step.
- **Pieces**: the three sets are long base64 `background-image` rules at the top of the `<style>` block. Do not reformat them.
- **Test locally**: run `python3 -m http.server` in the repo, then open `http://localhost:8000/`. Check desktop and a ~390px mobile width, in light and dark mode.
- **Conventions**:
  - Keep all user-facing text in Egyptian Arabic.
  - Keep the app dependency-free and single-file.
  - Preserve the `localStorage` keys and progress-key formats (§4) so users keep their progress.

---

## 8. Credits

Piece sets from the Lichess project: **cburnett** and **merida** (GPLv2+), **california** (CC BY-SA 4.0).
