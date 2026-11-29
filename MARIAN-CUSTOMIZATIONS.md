# Marian Vectorcraft: customizations

What this fork (`bantjes/vectorcraft`, branch `emma-custom`) changes from community VectorCraft
(`storytold/vectorcraft`), so it can be rebuilt on a fresh upstream if ever needed.

- **Forked from:** upstream commit `e6d84c9d60` (27 Oct 2026).
- **Rust:** pinned in `rust-toolchain.toml`.
- **Build:** `VECTORCRAFT_BUILD_SHA=$(git rev-parse --short HEAD) cargo xtask bundle` makes
  `dist/Marian Vectorcraft.app`.
- **Install:** quit the app, then copy the build over `/Applications/Marian Vectorcraft.app` with
  `ditto`.
- **Settings:** `~/Library/Application Support/Marian Vectorcraft/`.

Most behaviour changes are switched on by the app at startup (`apps/vectorcraft/src/main.rs`), so
the libraries' own tests keep upstream's defaults. Read `main.rs` first when porting.

## Removed (the first changes, 27 Oct 2026)
- AI assistant connector (MCP), the command-line app (`vectorcraft-cli`) and the `--control`
  remote-control port: nothing outside the app can drive it.
- Automatic update checker (Help › Check for Updates, and the `craft-update` library).
- Discord button and community links (app bar, Home, About, App and Help menus).
- Image Trace: menu, panel, Trace buttons and commands. Files holding an Image Trace object
  still open; it becomes a plain group.
- Printing: File › Print, Print Presets and Show Print Tiling.
- Affinity import, DXF and EMF/WMF: trying one gives a message pointing to PDF or SVG.
- The Navigator panel.

## Identity and look
- First called "VectorCraft Emma", now "Marian Vectorcraft". Bundle ID `ai.storyteller.vectorcraft.emma`, its own settings
  folder (copied once from VectorCraft Emma or VectorCraft), and a golden-yellow pen icon.
- Golden colour scheme by default: gold frame, tabs and toolbar, pale-gold panels, black
  lettering, green current tool (Golden Toolbar preference).
- The surround of the artboard is 51 grey (`#333333`), as in Marian PhotoCraft.

## Toolbar and Closet
- Window › Closet: tools, panels and menu items can be put in the Closet (hidden, one click to
  restore) or the Basement (further away). Nothing is deleted: put-away tools leave the toolbar,
  the All Tools drawer and their keys; panels leave the Window menu and the dock; menu items leave
  their menus.
- The starting sort puts rarely used tools and panels, and the Photoshop-style raster effects, in
  the Closet, and unused ones in the Basement.
- Toolbar order:
  - Pen sits under the selection tools.
  - Polygon and Shaper join the Rectangle flyout.
  - Join sits with Scissors.
  - Measure is with the navigation tools.
- The Closet and the Basement have door and stairs icons, and a Closet door button sits on the
  toolbar.
- The Closet opens wide enough for each name beside its buttons.
- Tools always drag from the toolbar to a new place, or onto Closet and Basement doors that
  appear beside it during the drag. Moves are saved at once.
- Polygon, Star, Flare and Libraries start in the Closet.
- New tools: Triangle, and Dimension (next to Measure).

## Panels
- Option panels (Character, Paragraph, Stroke…) open at full height in flyouts and floating
  windows.
- The Glyphs panel opens tall, up to 12 rows.
- Layers panel:
  - Only Create New Layer and Delete Layer at the bottom.
  - Layers is the front panel by default.
  - Documents open with layers closed.
  - Rows open and close only from the panel menu (no disclosure triangle).
- Color Settings… and Assign Profile… show Separations Preview, scrolled to Color Settings.

## Type and fonts
- New type starts in Surveyor Text Book, 11 pt on 14 pt leading, then uses the font, style, size
  and leading last applied (until quit).
- Font styles list Regular and Italic first, then each weight with its italic.
- Font lists update live when fonts are switched on or off (macOS fonts-changed notification,
  0.5 s settle).
- Font menus have no script, kind or technology filters. Noto families are hidden unless
  searched for. The menu is at least 440 pt wide.
- Selected type alone shows no bounding box and no task bar.
- Size, leading and tracking up/down buttons step to whole numbers (14.4 → 15 or 14).

## Selection and transforms
- Direct Selection: a marquee across a segment selects the anchors at both of its ends.
- Group Selection: a marquee selects each object it touches, whole.
- Rotate opens on 90°, then on the last angle. Scale, Reflect and Shear reopen on their last
  values.
- The grid and Snap to Grid follow the ruler origin.
- Each document has its own grid: Preferences › Guides & Grid › Grid shows and changes the active
  document's grid (and the one new documents start with), not every open document's.
- Scale: a link button right of Horizontal and Vertical replaces Uniform; while linked, a number
  typed in either goes in both.
- Shape dialogs (Rectangle, Ellipse, Triangle, Rounded Rectangle) list Width before Height.
- Outline Stroke leaves only the outline (Expand still keeps the fill).
- Object › Path › Nodes at Extrema.

## Files, export and clipboard
- New documents save as PDF by default, and every New Document preset (Home's quick-start sizes
  too) starts in RGB on a white background.
- Export As lists TIFF, PNG, JPEG, PDF and SVG first, and remembers the last format.
- Long drop-down lists show a scroll bar.
- File › Export › Export As TIFF… goes straight to the file, then the TIFF options.
- The RGB working space starts as Wide Gamut RGB (1998 primaries), the same colour space as Adobe
  RGB (1998).
- Copy on macOS puts PDF, SVG and PNG on the clipboard, not SVG code as text, so InDesign pastes
  art.
- Cmd-V and its variants paste art, pictures and PDFs when the macOS menu bar takes the shortcut
  (it gives the window no key-up for a Command chord, so the menu reports the release).

## Community fixes brought in by hand
- Outline Stroke huge-width panic.
- The guard restores every document's undo history.
- Pathfinder holes that touch at a point.
- Pathfinder Outline keeps opacity and blend mode.
- Stroke popup values commit on close.
- Save PDF asks before replacing a lossy original.
- Group Selection marquee (#8047).
