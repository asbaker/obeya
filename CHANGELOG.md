# Changelog

What changed in each release of obeya. Versions follow [semver](https://semver.org); while obeya is 0.x, a minor release can change what a command prints, and says so under **Changed**.

## [0.4.0] - 2026-12-02

Asking on several frames at once, and links that open where you want them. Update both: `npm update -g obeya` and `npx skills update obeya`.

### Added

- `obeya wait <page> --frame a,b,c` outlines every frame listed, e.g. one frame per decision in a round; before, it took one frame. When several waits are open on a page, all their frames are outlined.
- Cmd/Ctrl+click on a canvas link (to a page, an element or a doc) opens it in a new browser tab and leaves this one where it is: on the link icon, in the link popup and while presenting. A link made on another port opens on this server.

### Fixed

- The wait outlines trailed the drawing by a step while you panned or zoomed; they now move with the view.
- The page button counted only drawings, so with `.md` docs in the folder it showed fewer pages than the picker it opens. Both now count drawings and docs.

## [0.3.0] - 2026-11-17

Drawings that look the part, and docs beside them. Your agent picks a look for who it's for, pins numbered review notes, uses new fonts, and writes Markdown docs you can edit in the tab. obeya now also tells you when a newer version is out. Update both: `npm update -g obeya` and `npx skills update obeya`.

### Added

- Markdown docs: `.md` files in the pages folder show in the page picker and open in the tab, linked both ways with drawings (`?page=<doc.md>#<heading>`, GitHub's heading anchors). Edit (or Cmd/Ctrl+E) opens an editor with a preview side by side; your edits save as you type. When your agent writes the file, its lines merge into the editor and light up; if you both changed the same lines, it asks Load theirs or Keep mine. "+ New doc" in the picker, and a Kind choice (Drawing or Doc) in New page.
- Looks: `--style sketch|clean|hifi` on `patch`, `mermaid` and `library insert` puts down a look's strokes and fonts under the patch's own `defaults`; colours stay the agent's. `--skill design`, `--skill sketch`, `--skill clean` and `--skill hifi` tell the agent how each look should read; it picks one for the audience (rough for a working session, hifi for a sign-off).
- Numbered pins: a `pins` key in a patch turns review notes into numbered pins on their elements' corners, with the notes laid out beside them, so the person can answer "2: yes". Sending the same `id` again replaces the set.
- Fonts: Inter, Inter Bold, Source Serif, Barlow Condensed and Caveat ship with obeya. Patches name fonts in `fontFamily` (`"Inter"`) instead of Excalidraw's numbers.
- `--skill components`: the parts drawings are made of.
- Update notices: once a day obeya asks the npm registry for its latest version (nothing about you is sent; `OBEYA_NO_UPDATE_CHECK=1` turns it off). When a newer one is out, `obeya --skill` opens with it, and the canvas shows a dot on the menu and the headline, the update command and a release-notes link in About obeya. After you update, the next command replaces a server still running the old version, and open tabs reload.

### Changed

- `obeya status` may include `update: {to, headline}` (only when a newer obeya is out).
- A patch that creates the same id twice is refused.
- A new shape that fills its frame is locked as the frame's background, so dragging what's on top doesn't move it.
- New error codes: `unknown_style`, `doc_changed`.

### Fixed

- Dark mode: obeya's dialogs (pages, new page, rename, export, About) stayed light; they now follow Excalidraw's theme, and the theme you chose is kept across reloads.
- A new element placed only by layout (no `x`/`y`) ended up without a position.
- Rewording text, the stacking of a redrawn frame, and deletes lost after a crash.
- `lint`'s contrast check now sees colours with transparency and what shows through a clear box.
- The guide said `stack` moves things; it only sets what's drawn on top.

## [0.2.1] - 2026-11-13

Fixes for `obeya wait`. Update both: `npm update -g obeya` and `npx skills update obeya`.

### Fixed

- Agents asked in chat instead of waiting on the page while iterating with you. The guide now tells them to wait after every round of changes.
- The wait banner covered the toolbar's More tools (⋮) menu. Excalidraw's menus now open over it.
- With six or more obeya tabs open in one browser, saves and Done stopped reaching the server and `obeya wait` never returned (browsers allow six connections to one server). Older tabs now pause and say so; click one to resume, with your edits kept. A command that starts the server waits a few seconds for your open tabs to reconnect instead of opening another one.

## [0.2.0] - 2026-11-12

Cheaper for agents. An agent now learns obeya in about 3k tokens instead of 6.5k, and every command prints only what it acts on. New: ask the person for something on a page and wait for their answer, Mermaid diagrams as editable elements, and text checks that replace most screenshots.

Update both: `npm update -g obeya` and `npx skills update obeya`.

### Added

- `obeya wait <page> --ask "…"`: ask the person for something on a page. The page shows a banner with your ask and a Done button; when they press it, you get their changes.
- `obeya mermaid <page> --file <x.mmd> --id <prefix>`: flowchart, sequence, class, state, ER, gantt, quadrant and timeline diagrams as editable elements, converted in the browser. Run it again with the same `--id` to update the diagram in place.
- Text checks in `obeya lint`: `unframed`, `misrouted-arrow`, `stray`, `empty-frame`, `crowded-frame`, `small-text` and `contrast`.
- `obeya describe <page> --layout`: a frame as rows in reading order, with sizes, gaps and what sits inside what.
- `obeya shot --around <id,…>`: a screenshot of a few elements. Screenshots are capped at 1568 px unless `--scale` is given.
- `defaults` in a patch: a page's base style per element type.
- `obeya --skill <topic>` and `obeya --skill all`. Every error carries a one-line `hint`.
- In the browser: Back and Forward move between pages, picker rows open in a new tab, and long folder names in the page pill shrink to a letter (`a / b / page`).

### Changed

If you read obeya's JSON from a script, check these.

- Output is one compact JSON line, `{"result":…}` or `{"error":{code, message, hint}}`, without the `id`. A success with nothing to report prints nothing (`stop`, `show`).
- `patch` prints `{rev, created, changed, warnings, fixes}`; `created` and `changed` are counts. `--verbose` is gone.
- `changes` reads since your last read and only the person's edits by default (`--since last --source user`). Text the person added or reworded comes in full.
- `status` prints `{running, url, browsers}`. `lint` findings and patch warnings carry numbers instead of a `message`, with `fixes` once per rule. `get --frame` drops `frame` on each element, `pages` drops `rev`, and `shot` prints `{width, height}`.
- `get --full` leaves out deleted elements, default values and editor bookkeeping (250 KB → 39 KB on a busy page).
- `obeya --skill` prints a short core; the rest is in topics. `--help` screens give usage, flags and output only.
- A new element that lies wholly inside a frame joins it, as when the person drops it there.

### Fixed

- Re-applying a skeleton to reword a label keeps the element's frame, group, colours, link and customData.
- A frame created without children keeps its box.
- `lint` finds overlaps across a frame's edge, and boxes stacked on each other.
- The guide writes links between pages as `?page=…`, so they don't break when a folder's port changes.
- `npx skills add asbaker/obeya` installs only the skill, not the source folder.

## [0.1.0] - 2026-11-09

First release.

- A shared Excalidraw canvas in your browser, served on 127.0.0.1 only. Pages are `.excalidraw` files in any folder, with subfolders.
- A CLI that prints JSON: `patch`, `changes` (with what each mark points at), `describe`, `get`, `lint`, `shot`, `export` (PNG, SVG, PDF, a one-file HTML deck), `library`, `rename`, `band`.
- Layout directives in patches: `place`, `align`, `distribute`, `grid`, `stack`.
- Components and icons from the public Excalidraw libraries; local images in patches.
- Present mode, links between frames and pages, clickable prototypes.
- New and delete pages from the browser. Files changed on disk show up without a reload. Tabs reconnect after a server restart.
- The skill (`npx skills add asbaker/obeya`), `obeya --skill`, and an `INSTALL.md` an agent can follow.

[0.4.0]: https://github.com/asbaker/obeya/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/asbaker/obeya/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/asbaker/obeya/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/asbaker/obeya/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/asbaker/obeya/releases/tag/v0.1.0
