# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

QGIS Light is a **QGIS plugin** (Python / PyQt) that replaces QGIS's full interface
with a stripped-down one — fewer toolbars, panels, and processing algorithms —
aimed at non-technical users (secondary education, citizen science). It does not
add GIS functionality; it hides and regroups existing QGIS UI elements.

The deployable plugin is the folder `src/qgis-light/` (not the repo root).
`metadata.txt` lists upstream as `ITC-CRIB/qgis-light`; this clone
(`johnzastrow/qgis-light`) is a fork.

## Development workflow

There is **no build system, no test suite, and no linter** — it is a plain QGIS
plugin loaded by the QGIS Python runtime.

To run/test changes, the plugin must execute inside QGIS:

- Place (or symlink) `src/qgis-light/` into the active QGIS profile's plugin
  directory so it appears as `.../python/plugins/qgis-light/`. On Windows that is
  typically `%APPDATA%\QGIS\QGIS3\profiles\<profile>\python\plugins\` (QGIS 4
  uses a `QGIS4` folder).
- Enable "QGIS Light" in Plugins → Manage and Install Plugins.
- After editing code, reload via the **Plugin Reloader** plugin or restart QGIS.
- Runtime diagnostics go to the QGIS Log Messages panel under the **"QGIS Light"**
  tab (see `QGISLightPlugin.log`); user-facing notices use the message bar.

Releasing a new version means bumping `version=` in `src/qgis-light/metadata.txt`.
The plugin depends on two other QGIS plugins at runtime: **QuickMapServices** and
**DataPlotly** (declared in `metadata.txt` and referenced from `config.json`).

### Qt5 / Qt6 compatibility

The plugin supports **QGIS 3.22+ and QGIS 4.x from a single codebase** — QGIS 3
runs Qt 5 / PyQt5, QGIS 4 runs Qt 6 / PyQt6. Code changes must work on both:

- Always use fully-scoped Qt enum names (`Qt.ToolBarArea.TopToolBarArea`, not
  `Qt.TopToolBarArea`) — PyQt6 requires it and PyQt5 5.15 accepts it.
- Route the two known API differences through the existing `QGISLightPlugin`
  helpers: `associatedObjects()` (Qt6 renamed `QAction.associatedWidgets()`) and
  `toEnum()` (`QgsSettings` returns Qt enums natively under Qt6 but as plain
  integers under Qt5).

## Architecture

The plugin is **declarative and config-driven**. `src/qgis-light/qgis_light.py`
(class `QGISLightPlugin`) is an interpreter; `src/qgis-light/config.json` is the
spec describing the simplified UI. Changing the simplified interface usually
means editing `config.json`, not the Python.

**Lifecycle.** QGIS calls `classFactory(iface)` in `__init__.py`, which returns a
`QGISLightPlugin`. QGIS then calls `initGui()` (adds the green toggle button to
the file toolbar and View menu) and `unload()` on teardown.

**Enable / disable, not install / uninstall.** Simplification is a toggleable
state, persisted in `QgsSettings` under `qgislight/`:
- `qgislight/enabled` — `"true"` when simplified mode is active.
- `qgislight/toolbars`, `qgislight/panels` — the *original* layout captured by
  `enable(store=True)` so `disable()` → `restoreLayout()` can put everything back.

`enable()` hides the menu bar and all existing toolbars, then builds the toolbars
defined in `config.json`. Crucially, when `enabled` is already set, `initGui()`
defers `enable()` to the `mainwindow.initializationCompleted` signal — this is so
toolbars/panels created by *other* plugins exist before they are hidden or
referenced.

**Token resolution is the core mechanism.** `config.json` references existing
QGIS UI elements by string tokens; `getItems()` resolves a token to live Qt
objects and `addItems()` recursively places them into a toolbar/menu:
- `parent:identifier` — finds a child widget named `parent`, then an action
  inside it matched by object name / text / tooltip (`findAction`, recursive
  through `QWidgetAction` and submenus).
- trailing `*` (wildcard) — expands to the action's whole dropdown menu/children.
- `section:Label` — a separator with a heading.
- `algorithms:<group>` — builds a dropdown `QToolButton` from an `algorithms`
  group in `config.json`.
- a processing algorithm id (e.g. `native:buffer`) — wrapped in a `QAction` that
  opens the algorithm dialog.
- `mActionDisableQGISLight` — synthetic action that exits simplified mode.
- a nested JSON array of tokens — grouped into a single dropdown button, first
  item shown as default.

### config.json sections

- **toolbars** — the simplified toolbars to create, each with `title`, `area`
  (`top`/`bottom`/`left`/`right`), and an `items` list of tokens.
- **algorithms** — named groups (`raster`, `vector`) of processing algorithm ids,
  rendered as dropdown buttons; referenced from `toolbars` via `algorithms:<name>`.
- **panels** — panels to keep, valued `"<state>:<area>"` where state is `fixed`
  (visible, undockable) or `hidden`. Panels not listed here are hidden entirely.
- **providers** — `data_sources` and `data_items` allowlists; providers not
  listed are removed (requires a QGIS restart to undo).
- **statusbar** — status-bar widget object names mapped to `false` to hide them.
