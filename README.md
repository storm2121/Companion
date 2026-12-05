# Companion

A calm, focus-friendly note-taking workspace for university students with two visual modes: a classic **freeform block canvas** (draggable, resizable rich-text and image blocks that snap to their neighbours) and a **Room** mode featuring an interactive **Blender-rendered study desk** where courses sit as physical books you can open, stack, and rearrange by day or candlelight.

Built with React 19, Vite 7, TipTap/ProseMirror, Blender static compositing, and Firebase (Auth, Firestore, Storage, Cloud Functions).

> **Live:** https://companion-c4a42.web.app — sign-in is restricted to a single university
> email domain (`@aui.ma`), so the deployment is not open for public sign-up.

![Companion interactive study desk at night](docs/screenshots/desk-night.png)

---

## Screenshots

| Study desk (Daylight & drag outlines) | Opened course book |
|---|---|
| ![Study desk in daylight with drag outlines](docs/screenshots/desk-day.png) | ![Opened course book on stand](docs/screenshots/desk-book-open.png) |

| Note editor (Daylight + TipTap blocks) | Note editor (Night / Lamplight) |
|---|---|
| ![Note editor in daylight](docs/screenshots/note-editor-day.png) | ![Note editor in night mode](docs/screenshots/note-editor-night.png) |

---

## What's interesting in here

**Interactive Blender-rendered study desk with no 3D at runtime.** Instead of shipping a heavy runtime WebGL scene, the desk composites pre-rendered Blender WebP layers across day, night, lamp on/off, and two candle positions. Eighteen book spots (three stacks of five, a near stack of two, and one flat book) support drag, keyboard, and menu reordering with undo and live drop-target outlines. At rest the page does about 2 ms of work a second, and a first visit downloads about 5 MB (cached locally afterward).
→ [`app/src/room/TableDesk.jsx`](app/src/room/TableDesk.jsx) · [`app/src/room/DeskHome.jsx`](app/src/room/DeskHome.jsx) · [`app/src/room/components/desk/TableStage.jsx`](app/src/room/components/desk/TableStage.jsx)

**Dual-mode architecture with strict lazy-loading boundaries.** Classic canvas (`NoteEditor`) and Room/Desk (`RoomLayout`, `RoomHomeDoor`, `DeskHome`) live in separate lazy-loaded route trees behind `RoomLoadBoundary` and `DeskBoundary`. Until the desk is switched on, none of its code or imagery is downloaded; phones and tablets get a lighter flow layout instead of the rendered table, and any load error falls back cleanly to Papers Home.
→ [`app/src/designModes.js`](app/src/designModes.js) · [`app/src/App.jsx`](app/src/App.jsx) · [`app/src/room/RoomHomeDoor.jsx`](app/src/room/RoomHomeDoor.jsx)

**Delta persistence for a block canvas.** Note content is stored as a block *map*
(`{ [blockId]: block }`) plus an `order` array, not an array of blocks. A single keystroke
saves as a per-block field-path delta instead of rewriting the whole note, and the previous
snapshot is diffed in the client before any write goes out. Legacy array-shaped notes are
migrated to the map schema on read.
→ [`app/src/services/library.js`](app/src/services/library.js)

**Magnet snapping with live alignment guides.** Blocks snap to neighbouring edges, centres,
and a consistent gutter while dragging. The guides are drawn by mutating ref'd DOM nodes
directly inside the drag handler — routing them through React state would re-render the whole
editor on every mousemove.
→ [`app/src/pages/NoteEditor.jsx`](app/src/pages/NoteEditor.jsx)

**An LLM feature with a real trust boundary.** "Sage" rewrites and re-lays-out a note. The
provider key never reaches the browser — the client calls a Cloud Function that:

- validates every inbound block (id regex, type allowlist, geometry clamps, length caps);
- replaces image values with a placeholder so private Storage download URLs are never sent to
  the provider;
- routes free-text student input through a sanitizer and an explicit trust rule, so note
  content can't hijack the system prompt;
- re-validates the model's output — the model cannot invent, duplicate, or retype an image
  block, and all geometry is re-clamped server-side;
- enforces a per-user daily quota in a collection the client cannot write to at all.

The model never places blocks. It reads the note and tags each block with one of 8 roles
(lead, concept, steps, example, caveat, formula, terms, summary) and the block it belongs to.
A deterministic layout engine turns those roles into a page, and the browser measures rendered
heights, since only it has the fonts. An earlier prompt asked the model for coordinates it
cannot measure.
→ [`app/functions/index.js`](app/functions/index.js) ·
[`app/src/services/sageLayout.js`](app/src/services/sageLayout.js)

**Security rules as the actual boundary.** Firestore and Storage both default-deny and scope
every path to the authenticated UID; Storage additionally enforces content-type allowlists and
per-prefix size caps. Deletion runs server-side through authenticated callables that remove the
Storage prefix *before* the Firestore documents, so a partial failure can't strand
bearer-URL-accessible images. Hosting ships a CSP and the usual hardening headers.
→ [`app/firestore.rules`](app/firestore.rules) · [`app/storage.rules`](app/storage.rules) ·
[`app/firebase.json`](app/firebase.json)

**Two OKLCH themes** — Daylight and Lamplight — driven by a single `data-theme` attribute, with
the palettes living entirely in CSS custom properties.

---

## Stack

| Area | Choice |
|---|---|
| UI | React 19, react-router-dom 7, Motion |
| Build | Vite 7 |
| Editor | TipTap 2 (ProseMirror) — custom font-size mark, tables, task lists, KaTeX |
| Canvas | react-rnd |
| Desk Visuals | Blender pre-rendered WebP layers (static compositing) |
| Backend | Firebase 12 — Auth, Firestore, Storage, Cloud Functions (Node 24) |
| Tests | `node --test` unit tests + Firebase rules tests on the emulators (236 unit tests) |
| Lint | ESLint 9 (flat config), clean baseline |

---

No license is attached: the code is published to be read, not reused.
