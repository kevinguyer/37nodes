# 37nodes

*Infinite depth. Zero chaos.*

A local-first, single-file outliner in the spirit of Workflowy. One HTML file,
no dependencies, no server, no network — your outline lives in your browser's
built-in database (IndexedDB) and never leaves your machine.

**To use it:** open [37nodes.html](37nodes.html) in any modern browser
(double-clicking the file works — it runs fine from `file://`).

See [PRD.md](PRD.md) for the full product requirements.

> Data saved under the old `holon:*` and `holarchy:*` storage keys (this
> app's earlier names), or under the localStorage key earlier 37nodes builds
> used, is migrated automatically on first load.

## Features

- A **guided tour** on first run — a spotlight walkthrough of the real UI,
  about a minute long, re-launchable any time from **☰ → Take the guided
  tour** (or the Help Center). `←`/`→` step, `Esc` leaves.
- The top-bar **tagline rotates every minute**, each new line arriving as a
  cipher decode that scrambles, slows and settles. Add your own to the
  `TAGLINES` list in `src/js/13-tagline.js`.
- Infinitely nested outline; every item has a one-line title and an optional
  **markdown note** (edit raw, renders when you click away)
- **Zoom** into any node (click its bullet) with breadcrumbs back out; zoom is
  in the URL hash, so browser back/forward navigate your zoom history
- A **Help Center** (☰ → Help…): topic pages, search, a keyboard reference
  (`?` opens it right there) and a **What's new** list that lights a dot on ☰
  until you've read it. Content is plain markdown in `src/help/`
- Full **keyboard operation** — press `?` in the app for the reference
- Live **search/filter** (`Ctrl+F`) with a small query language: several words
  ANDed, `"phrases"`, `-exclude`, `#tags`, `is:starred`, `is:done`, and
  `acme > #urgent` to search inside matches, `links:"Title"` (`Alt+L`) for
  an item and everything linked to or from it. Shift+click a tag chip to add it; ☆ saves a search (kept in this browser, not
  in exports) and the box remembers recent ones
- **Jump palette** (`Ctrl+K`): fuzzy-match any item's title and zoom straight
  to it from anywhere (`Alt+K` goes to it without zooming). Type `Parent/Child` to pick between same-named items,
  and with **Hide completed** on (`Alt+C`) finished items are left out
- **Mirror to…** (`Alt+Shift+M`, or the ≡ menu): the same picker, but it leaves
  the item where it is and puts a live mirror of it inside the one you pick
- **Move to…** (`Alt+M`, or the ≡ menu): the same fuzzy search, but the item
  you pick is the *destination* — the current item (and everything under it)
  is filed inside it, in one undo step, with the cursor following it there
  (or staying put: `Shift+Enter`, or the *After Move / Mirror to…* menu setting)
- **#tags**: `#word` tokens in titles render as clickable chips — click one to
  filter by that exact tag, click it again to clear
- **[[Internal links]]**: `[[Some title]]` in a title or note links to the item
  with that title (case-insensitive) — click to zoom there; unresolved links
  show as visibly broken until a matching item exists
- **Link autocomplete**: typing `[[` closes the brackets for you and opens a
  fuzzy-matched list of item titles at the caret — `Enter`/`Tab` inserts the
  exact title, so links land right instead of being retyped from memory
- **Tag autocomplete**: typing `#` offers the tags you already use, most-used
  first, so a vocabulary stays a vocabulary instead of drifting into `#todo`,
  `#todos` and `#to-do`. No match, no popup — a `#` is usually just a `#`
- **Info panel** (the ◨ button in the top bar, or `Alt+I`): a side strip that
  follows the caret, in collapsible sections — **this item** (what links
  here, where it's mirrored, when it changed), **zoomed into** (the same for
  the item you're zoomed into, while the caret is elsewhere in it),
  **starred**, and **tags**. Drag its left edge to make it wider; double-click
  the edge to reset
- **Starred items** (`Alt+S`, the ≡ menu, or the ☆ in the panel): a ★ marks the
  item at the right edge of its row — or beside the title when you're zoomed
  into it — and the panel keeps every starred item one click away wherever it
  lives
- **Tag index**: the panel lists every tag in view with a count — click one to
  filter by it, click it again to clear
- **Checklist progress**: parents show a subtle `3/7` count once any direct
  child is checked off
- The jump palette opens onto your **recently edited** items — `Ctrl+K`,
  `Enter` gets you back to where you last worked
- **Undo/redo** (~200 steps), drag-and-drop, complete/hide-completed
- **Export/import**: JSON (lossless backup) and Markdown; multi-line paste
  becomes structure; `Ctrl+Shift+C` copies a subtree as markdown
- **Themes** (all CSS-variable driven): nordic (the default), light, dark,
  e-ink, parchment, evergreen — plus three terminal tributes: green CRT,
  IBM 5151 sepia, and Wyse 60 white phosphor, complete with glow and scanlines
- **Wide layout** (☰ menu): the default is a fixed ~700px reading column; the
  toggle lets the outline follow the window instead (86% of its width, capped
  at 1400px), so a large display isn't mostly margin
- Handles 20,000-node outlines (keyed DOM reconciliation, on-demand
  contenteditable, `content-visibility` pruning)

## Data safety

Everything is stored in IndexedDB (database `37nodes`, store `doc`, one
record) — no practical size ceiling, unlike the ~5 MB localStorage quota of
earlier builds. Saved and exported payloads carry a `schemaVersion`; when the
data format changes, older payloads are migrated forward automatically on
load and on import. The one-time move off localStorage leaves your last
localStorage-era document frozen under the `37nodes:doc:pre-idb` key as an
extra safety net. Where IndexedDB is unavailable (some private modes), the
app falls back to localStorage transparently.

Browsers can still evict site data — use **☰ → Export JSON** for real
backups. If a save ever fails, a small toast appears with a one-click export.
Opening the outline in two tabs at once raises a warning banner (last write
wins between tabs, so it's best to use one).

The ☰ menu shows how long it's been since your last JSON export, and a
**backup reminder** (default: 14 days, configurable, 0 = off) raises a gentle
toast when you're overdue — so backups don't slip through the cracks.

**File mirroring** (Chromium browsers): **☰ → Mirror to a file on disk…**
picks a JSON file once, then keeps it continuously up to date on every save
via the File System Access API — a live backup that survives cleared browser
data, still with zero network. After a browser restart you may need to click
**Resume** once (the browser re-asks permission to write). While a mirror is
active the backup reminder stays quiet.

## Development

[CLAUDE.md](CLAUDE.md) is the architecture orientation — build pipeline, data
and storage layout, the store event bus, and the traps that aren't obvious from
reading one file. Start there before changing anything.

Source lives in `src/` and is concatenated into the single shippable file:

```
src/shell.html      page skeleton (CSS/JS injection markers)
src/app.css         tokens, themes, components
src/js/01-util.js   helpers, caret utilities, outline-text parsing
src/js/02-markdown.js  safe markdown subset → DOM renderer (no innerHTML)
src/js/02b-idb.js   shared IndexedDB plumbing (doc + kv stores)
src/js/03-store.js  document state, ops-based undo, persistence, schema migrations
src/js/04-view.js   incremental keyed rendering, notes, search filter
src/js/04b-query.js the search language (pure parser + matcher)
src/js/05-search.js search box wiring
src/js/06-keyboard.js  keyboard model + editing events
src/js/07-dnd.js    drag & drop
src/js/08-io.js     export/import/clipboard
src/js/09-main.js   storage migration, prefs, themes, zoom/hash, menu, boot
src/js/10-palette.js   Ctrl+K fuzzy jump palette
src/js/11-linkauto.js  [[link]] autocomplete
src/js/12-tour.js   first-run guided tour (spotlight + callout card)
src/js/13-tagline.js   rotating top-bar tagline, cipher-decode reveal
src/js/18-help.js   Help Center (content in src/help/*.md, bundled at build)
src/js/19-saved.js  saved and recent searches (preferences, not the document)
```

The logo is one traced `<path>` inside the `#logo-mark` symbol in
`src/shell.html`, drawn in `currentColor` so every theme re-inks it. The
favicon is generated from that same path at boot, so there is only ever one
copy of the mark in the file. `37nodes_logo_huge_raw.png` is the master
artwork it was vectorised from; the build does not read it.

Tests: the search language is a pure module and has a Node test file —
`node tests/query.test.js`. Everything else is verified in the browser.

Build (PowerShell):

```powershell
.\build.ps1   # writes 37nodes.html and index.html (identical)
```

Every build bumps the counter in `build-number.txt` and stamps it, with the
build date, into the `__BUILD__` / `__BUILT__` markers in `src/shell.html` —
the result shows at the bottom of the ☰ menu, so you can tell at a glance
which build a given copy of the file is.
