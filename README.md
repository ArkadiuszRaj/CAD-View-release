<p align="center">
  <img src="cad-viewer.svg" width="112" alt="CAD View">
</p>

<h1 align="center">CAD View</h1>

<p align="center">DWG and DXF drawings: pan, zoom, layers, measuring, markup and a vector PDF</p>

DWG and DXF viewer: pan, zoom, layers, measuring, markup, and a vector PDF of the current
view, the whole drawing or its sheets. A PDF
itself (its pages, bookmarks, markup saved into it) is opened by
[PDF View](https://github.com/ArkadiuszRaj/PDF-View), which was the PDF part of this one.

## Installing

The packages are on the [latest release](https://github.com/ArkadiuszRaj/CAD-View-release/releases/latest); the SHA-256 of every file is in its notes.

| system | file | how |
|--------|------|-----|
| Windows 10/11 | `cad-viewer-<version>-win64-setup.exe` | run it: installed for you, no administrator rights; the Start menu; "Open with" of `.dwg` and `.dxf`. Not signed: SmartScreen asks once, **More info → Run anyway** |
| Windows, portable | `cad-viewer-<version>-win64.zip` | unzip anywhere, run `cad-viewer.exe` |
| Debian, Ubuntu | `cad-viewer_<version>_amd64.deb` | `sudo apt install ./cad-viewer_<version>_amd64.deb`; the menu entry, `cad-viewer` on the command line |
| any Linux | `cad-viewer-<version>-x86_64.AppImage` | `chmod +x` and run it |
| macOS (Apple silicon) | `cad-viewer-<version>-macos-arm64.zip` | CAD View.app: drag it into Applications; not signed by Apple, so the first time System Settings › Privacy & Security › Open Anyway. For the Terminal: `…-macos-arm64.tar.gz` with `./install.sh` |

The manual as PDF:
[CAD-View-manual.pdf](https://github.com/ArkadiuszRaj/CAD-View-release/releases/latest/download/CAD-View-manual.pdf),
[CAD-View-podrecznik.pdf](https://github.com/ArkadiuszRaj/CAD-View-release/releases/latest/download/CAD-View-podrecznik.pdf).

## Updates

CAD View looks for a newer release by itself and offers it at the bottom right: **Upgrade** fetches it, checks it against the SHA-256 of the release and installs it, **Start the new version** opens the same files in it. **Later** and **Skip this version** keep it as it is. The server fetches it, not the browser (it is not in the browser's downloads). On Windows the installer can replace the files only once the application is closed, so right after the fetch it closes (its other windows too, asked if open), runs `setup.exe /S` and opens the new version; its steps in `%LOCALAPPDATA%\cad-viewer\cad-viewer-upgrade.log`.

## Running it

```sh
cad-viewer drawing.dwg          # opens the browser on the drawing
cad-viewer --app drawing.dwg    # in a window of its own (Edge, Chrome, Chromium; else the browser)
cad-viewer                      # opens the browser; files are opened from the page (or dropped on it)
cad-viewer plan.dxf --no-open   # only the server: open the printed address yourself
```

## Using it

<p align="center">
  <img src="img/window.png" width="720" alt="CAD View with a drawing and its View panel">
</p>

The whole manual is in the program: **Help › Manual** (F1) opens it in the Help panel, in English
or Polish, with its pictures. In short:

- **the menu bar**: File (open, the recent drawings, PDF and print, import / export of the
  markup, close), Edit (undo, redo, copy the value, delete the mark, edit the text, find),
  View (whole drawing, zoom, turn, Model / Layout, black and white, the grid, the panels, the
  theme, the language, full screen), Tools (the tools of the palette, finish the measurement,
  the colour, the width), Help (the manual, the keys, about); every command is in a menu, a
  greyed one says why;
- **the toolbar**: open, PDF and print · whole drawing, turn left / right, zoom in / out ·
  Model / Layout · find; nothing in it comes or goes, a button only greys out;
- **the tool row** under it, a whole row that comes and goes: the colours, widths, undo / redo /
  delete of the tool, and the find field (Ctrl+F);
- **the palette** at the left: select, pan, zoom window · distance, area, point, origin · pen,
  highlighter, line, cross, arrow, rectangle, filled rectangle, cloud, text; the key in the
  tooltip;
- **the rail** at the right: the panels **Notes** (the markup, its comments, done), **View**
  (black and white, the snapping grid, the layers with a filter) and **Help** (the manual);
- **the status bar**: the model or layout and the sheets found (buttons with a list), the
  cursor's coordinates, the last measurement, what is not drawn.

The measurements and the markup stay on the drawing and are saved as you go, next to the
drawing (`plan.dwg.markup.json`) or in the data folder; the drawing itself is never changed.
**File › Save as PDF or print…** (Ctrl+P) writes a vector PDF of the view, the whole drawing or
its sheets, fitted to A4–A0 or at a scale. A PDF of several pages has a bookmark for each
(the sheet's name, the notes page), so it opens with a table of contents.

By touch (a tablet, the touch screen of a laptop): targets of 44 px, a finger held on a button
shows its tooltip, two fingers pan and pinch, the measuring and drawing tools work above the
finger at a crosshair, a held finger ends a measurement, a double tap fits; on a narrow window
the panel lies over the drawing and the menus fold into ☰.

The window follows the interface manifest of the family of Start View (version 2.1). 
The shared code of the window (`src/view-shell/shell/`) and of the update
(`src/view-shell/upgrade/`) is the git submodule `src/view-shell` (the View-Shell repository)
and is not changed here: fixes and additions go to View-Shell, then the submodule is moved
(`git -C src/view-shell pull && git add src/view-shell`); after a clone `git submodule update
--init` (make does it). The interface manifest is there too,
`src/view-shell/docs/manifest-interfejsu.md`.

## What is drawn

Model space and the paper space layouts with blocks expanded (nested, arrays, mirrored,
ByLayer/ByBlock colours, linetypes and lineweights, layer 0 inheritance, true colour):
LINE, (LW)POLYLINE with bulges, CIRCLE, ARC, ELLIPSE, SPLINE (NURBS or fit points),
SOLID/TRACE, 3DFACE (outline), HATCH (solid fill; pattern hatches as a light tint of
their area), TEXT/ATTRIB with alignment, MTEXT (formatting dropped, paragraphs and
wrapping kept), LEADER, MULTILEADER (lines, arrow, dogleg, text), and DIMENSION/table
blocks. Linetypes: the LTYPE patterns × LTSCALE × the entity's and the inserts' scale
(dots and dashes; continuous where a pattern is under 3 pixels on screen); lineweights:
on screen one pixel up to 0.25 mm and wider above, in the PDF in mm.

Not drawn (listed in the status bar with counts): POINT, XLINE, RAY, MLINE, WIPEOUT,
IMAGE, OLE objects, TOLERANCE, 3D solids/regions/meshes; the shapes and texts inside
complex linetypes.

## Licence

Copyright © 2026 Arkadiusz Raj (hijax_pl).

GPL-3.0 ([LICENSE](LICENSE)): LibreDWG, libredwg-web and dxf-json, built into the client, are GPL-3.0;
jsPDF is MIT.
DejaVu Sans is under the Bitstream Vera / DejaVu licence.
The components of other authors in a package, with their licences: THIRD-PARTY-NOTICES.txt beside LICENSE.

The packages hold LibreDWG and dxf-json (GPL-3.0): the corresponding source of the whole program is given on request to the author (https://github.com/ArkadiuszRaj) — the licences of these libraries ask for it.

