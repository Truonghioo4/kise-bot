---
name: design-sketch
description: "Use when the owner asks Kise to work on openpencil.dev (.fig files, MCP open-pencil-local, CLI openpencil): sketch 4-6 structurally different grey layouts with real labels, run a selection round, combine options, fix nodes on an existing frame, draw a static banner, or open, inspect, export, analyze or edit a .fig file. Vietnamese triggers - phác bố cục, vẽ wireframe xám, vẽ trên openpencil, vẽ banner, ghép bố cục, sửa node trên frame, mở file fig. Not for ASCII wireframes (design-ascii) or built HTML screens (design-build)."
argument-hint: "[app] [screen / banner / .fig file]"
---

# Sketch on openpencil.dev

Tool: OpenPencil, https://openpencil.dev, source https://github.com/open-pencil/open-pencil (MIT). App `OpenPencil-Dev.app`, `.fig`
files, driven via MCP **`open-pencil-local`**; CLI `openpencil` is also installed. Called directly by the owner.

Merged 10/12/2026 with the official skill `open-pencil/open-pencil` `skills/open-pencil` @ af9ff59 (09/12/2026, MIT, `LICENSE.txt`).
`references/` and §MCP workflow, §Working rules are upstream text, unedited; to update, re-copy `references/` and re-paste those two
sections from upstream. The rest is Kise's.

`$KD` = `<Kise repo>/design/<app>/<screen>/` (not in git). Resolve from this bot's Git root.

## References

Read the one the task needs; each is complete on its own.

- [CLI](references/cli.md) — commands with examples: inspect, find and XPath query, export and convert, analyze and lint, diff, documents, settings, and `tool` for calling any MCP tool from the shell.
- [Scripting](references/scripting.md) — `eval` scripts: Figma's rules for fonts, text ranges, and paints, and the `openpencil` API for variables and formulas, control behaviours, comments, and statuses.
- [Design authoring](references/design-authoring.md) — read before creating or modifying designs with JSX. Over MCP, `get_authoring_reference` returns the connected version's copy.
- [MCP setup](references/mcp-setup.md) — client configuration, HTTP server, authentication, the filesystem root, WebMCP, and tool access settings.

App mode (omit the file argument) works on the document open in the editor; headless mode (pass a `.fig` path) works on the file directly.
Tool schemas from the connected server are authoritative; check `openpencil --help` and per-command help for the installed version.

## MCP workflow (upstream)

1. **Find or open a document** — `list_documents` for open tabs and their IDs; `open_document { path }` within the effective filesystem root (`list_recent_documents` lists recently opened files there), or `create_document {}` (`kind: "board"` or `"slides"`, or a `.jam` or `.deck` path, for a board or a deck). Pass `document_id` and `page_id` explicitly. A call that names none works on the document your MCP session last named, opened, created, or activated (at first, the active tab), so a tab the user brings to the front does not redirect it; `activate_document { document_id }` brings a tab to the front when the user should see it.
2. **Query** — `get_page_tree`, `find_nodes`, `query_nodes`, `get_node`, `list_pages`, `get_current_page`.
3. **Inspect** — `get_jsx`, `diff_nodes`, `diff_pixels`, `describe`, `export_image`, `export_svg`, `export_pdf`.
4. **Modify** — `render`, `batch_update`, `update_node`, `set_fill`, `set_layout`, `create_shape`, `import_svg`, etc. To fill a layer with a photo, pass `set_image_fill` the file as `image_path` inside the MCP root rather than its Base64 as `image_data`, which a client can cut short. For a flowchart, write it as Mermaid and call `import_mermaid { mermaid }`: it lays out FigJam shapes, sections, and connectors without overlaps and returns each node's layer id, instead of placing shapes and connectors by hand. When layers you created overlap, call `arrange { ids }`: it spreads them apart and keeps each near where it was. `arrange` also packs screens (`mode: "pack"`) and lays shapes out along the connectors joining them (`mode: "flow"` for flows, `"tree"` for hierarchies, `"radial"` for mind maps, `"network"` for relationship maps).
5. **Save/export** — `save_document`, `export_image`, `export_svg`, `export_pdf`, `export_code`, or CLI `export`.
6. **Close** — `close_document { document_id, unsaved }` closes a document tab after the workflow. With unsaved changes it fails unless `unsaved` is `"save"` or `"discard"`; automation never prompts in the app.

Use `undo` / `redo { document_id }` to step back your own changes. They refuse when the newest step was made by the user in the editor; never work around that. `get_settings` and `update_settings { settings }` read and change editor preferences such as theme, language, and snapping; they never expose credentials, models, or tool access.

## Working rules (upstream)

- Start with `info` or `get_page_tree`, then narrow with `tree --depth 2` or `query_nodes` (XPath) rather than reading a whole large document.
- Build layers with `render` from JSX strings, and read any node back with `get_jsx` in the same format. Long JSX comes back outlined: deep layers are written with `keepChildren` and a comment naming their ID to read next, and rendering the outline with `replace_id` on that node keeps those layers' children.
- Check your work by looking at it: `export_image` of the affected nodes (`--node` in the CLI), and `diff_pixels` to confirm an edit changed only the intended region. `diff_nodes` compares two nodes as a patch of JSX attributes; `preview_patch` previews one and `apply_patch` applies it only if the nodes still match.
- `export_svg` lists the effects SVG cannot draw, such as glass, in `warnings`; the SVG leaves them out.
- `lint` lists findings with their `fix` and `suggestions`; `lint_fix` applies the safe fixes, and the first suggestion of each finding with `suggestions: true`.
- The running editor shows each MCP session as an agent at the layers its tools touch, and follows it when the user has Follow agents on. Leave the user's selection and view alone (`zoom_to_fit`, `set_viewport`) unless they ask to be shown something.
- Before turning a design into frontend code, call `get_codegen_prompt` for the connected version's guidelines. `export_code` generates layers as Vue or React components or HTML, as the Code panel does; start from its files rather than writing components from `get_jsx`.
- Write design documentation as a spec with `create_spec`: Markdown on the canvas, one layer per block, with `::instance{component="Button" variant="Primary"}` blocks that render real instances. Read it with `get_spec`, then change part of it with `edit_spec`'s `old_string`/`new_string`.
- A deck (`.deck`) is slides in sections. Over MCP, `get_deck` outlines it, `create_slides` and `move_slides` build its order, `set_slides` sets notes, skipping, and transitions, and `set_animations` makes layers steps of a slide's build; a slide's ID is the parent for what you draw on it. A duration or easing takes a value or a variable by name, as `{ "duration": { "variable": "Motion/Slow" } }`.
- Use `openpencil tool call` for MCP tools without a dedicated CLI command, `eval` for Figma Plugin API operations no tool covers, and `--json` when piping CLI output to scripts.
- In app mode, `eval` and MCP changes show live in the editor.

## Kise: measured (27/11 and 01/12/2026)

- One layout: modal 18 s, 1280px dashboard 29 s (including JSX writing). Fixing three spots: 14–17 s. One `render` builds the whole frame.
- MCP says the app is not running: open it in the background `open -g -a /Applications/OpenPencil-Dev.app`, retry MCP once; still failing,
  stop and tell the owner (even though the tool's text says not to open it yourself).
- `create_document` then `save_document` with `path` writes straight into `$KD`.
- An empty frame or table row with `h="hug"` and no children defaults to height 100 (rows stretch): set a fixed `h`.
- `export_image` defaults to a 1280 long edge: for a 2×2 overview pass `maxEdge` 2000 so text is readable.

## Kise: how to draw grey layouts

- One file per screen: `$KD/wireframe/<screen>.fig`. Use the right document and page id on every call; continuing a round reopens it.
- Read `references/design-authoring.md` (or `get_authoring_reference`) before the first `render` in a session. Declare colors once with
  `defineVars`. Working example: `${BRAIN_ROOT:-$HOME/Workspaces/MyOwnBrain}/00-inbox/student-import-export-tool-comparison/review-200.design.jsx`.
- **Grey blocks, real labels**: text is the screen's real text (titles, column labels, buttons); images, charts, photos are grey blocks.
  No brand colors, no decorative icons, no library.
- Name nodes clearly (`Header`, `Filter bar`, `Row 1`) so later fixes hit the right spot with `set_text`, `update_node`, `clone_nodes`.
- **Fix in place:** feedback changes exactly those nodes, never redraw the frame; confirm with `diff_pixels`.
- Export each option to `$KD/wireframe/option-<code>.png`, plus `$KD/wireframe/overview.png` with options side by side. Open the image and
  look before presenting.

## Kise: one direction per option

Idea diversity comes from how the prompt is set, not from switching tools. Each option takes **a different structure type**:

| Type | Fits when |
|---|---|
| Numbers first (summary on top, detail below) | Merchant needs the situation before acting |
| List-centric (table + filters) | Main job is finding and handling rows one by one |
| List – detail split | Browsing many items, viewing each without leaving the page |
| Step-based (wizard, checklist) | Multi-step job, done for the first time |
| Card grid | Few items, each needs an image or a prominent status |
| Timeline | Chronological order is the main information |
| One-column form with sections | Configuration, data entry |
| Guiding empty state | New screen, no data yet |
| Grouped by type (one table per type with the right columns) | Mixed list of types with different columns |
| Inline edit in the row | Quick edits of a few fields across many items at once |

4–6 options by default. Not every screen fits 4 types (list screens usually fit only 3–4): stop at the number that fits, minimum 3, and
record in `WIRE.md` which types were dropped and why. If the screen already has an ASCII sketch (`$KD/ascii.md`) or an old wireframe:
use it as an idea source (note it in the "idea from" column), do not redraw a duplicate type.

Each option gets one line in `$KD/WIRE.md`: code (A, B, …; later rounds use new codes, never reuse), type, where the idea came from, what
it does well, what it trades off.

## Kise: selection round

- Present `overview.png` and the path to each option's image. Remind the owner: do not lock the first option too fast (easy to anchor on
  whatever came first); if unhappy, say what is off ("rối quá", "bảng nên lên đầu"), no need to know how to fix it.
- The owner combines (e.g. header B + body D): `clone_nodes` those parts into a `chot` frame, export `option-chot.png`, present again.
- **2c**: still unhappy → a new set of 4–6 types, repeating no type already in `WIRE.md`, based on the owner's reasons. Repeat until he is happy.
- Decided: record the code, image and the owner's approval sentence in `WIRE.md`. Building (**design-build**) keeps exactly this
  structure; any deviation goes in `WIRE.md` and waits for the owner's nod.

## Kise: static banner

Banners skip the wireframe step and are drawn directly here. No brand kit exists: ask the owner for colors, logo, font; look up
the live placement size and cite it; copy and numbers need a source.

- One banner per frame, named by placement and size (`appstore-1600x900`). The whole set shares `defineVars` colors so they change in one go.
- Export PNG at the exact size, open it, check text does not overflow, is not blurry, has WCAG AA contrast.

## Do not

- Any other design tool (Penpot, Stitch, Figma).
- Brand colors, real icons or component libraries in grey wireframes.
