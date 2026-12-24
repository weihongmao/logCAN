# CAN Log Analyzer

**A lightweight offline CAN log analysis tool with BLF/ASC support. Open a log → decode with DBC → plot curves → analyze faults, all inside one window — no more shuttling data between tools.**

[中文](README_zh.md) · [日本語](README_ja.md)

## Why use it

- **Lightweight**: a small desktop tool. No CANoe/CANalyzer suite to install — download and run.
- **Fast**: parsing is tuned for large BLF/ASC files, so big logs open without stalling the UI.
- **One-window workflow**: log loading, DBC decoding, signal curves and fault analysis all happen in the same window; no switching between tools.
- **Easy to start**: drop in a log, pick the DBC, start analyzing. No CAPL scripts, no complicated project setup.
- **Fully offline**: everything is processed locally; no network required — suits test benches, road tests and after-sales sites.
- **Rich analysis**: message list, signal tree, hex view and trend chart, linked on one screen.

## Who it is for

- Test engineers who need a quick look at a BLF/ASC log
- After-sales diagnosticians troubleshooting J1939 DM1 fault codes
- Developers who don't want to launch a whole CANoe just to read one log file

## Contents

1. [Tool Overview](#1-tool-overview)
2. [Installation and Launch](#2-installation-and-launch)
3. [Five-Minute Quick Start](#3-five-minute-quick-start)
4. [UI Overview and Layouts](#4-ui-overview-and-layouts)
5. [Opening Logs](#5-opening-logs)
6. [Loading DBC and the Match Check](#6-loading-dbc-and-the-match-check)
7. [Message List](#7-message-list)
8. [Signal Tree and Dictionary Tree](#8-signal-tree-and-dictionary-tree)
9. [Hex View](#9-hex-view)
10. [Trend Chart](#10-trend-chart)
11. [Linking: Messages and Waveforms](#11-linking-messages-and-waveforms)
12. [CSV Export](#12-csv-export)
13. [Settings](#13-settings)
14. [Keyboard Shortcuts](#14-keyboard-shortcuts)
15. [FAQ](#15-faq)


## Contact
- Email: weihm1980@126.com
- QQ: 2960851886

---

## 1. Tool Overview

### 1.1 What it does

| Capability | Description |
|---|---|
| Open logs | Vector `.blf` (binary) and `.asc` (text); one file at a time |
| Browse messages | Table showing time, ID, type (STD/EXT/FD/EXT-FD), direction, actual byte count and data for every frame |
| Decode with DBC | After loading a `.dbc`, the list shows the message name plus up to 3 signal values; open a single frame to see all signals |
| Structure browsing | Signal tree (signals that actually occur in the log) + dictionary tree (everything the DBC defines) |
| Hex view | Hex and ASCII side by side, colored per signal, with a frame around signals that cross rows |
| Trend chart | Signal curves, multiple plots, shared Y axes, rubber-band zoom, time marks, digital lanes, playback |
| Export | Message list to CSV; trend chart to PNG / CSV |

### 1.2 What it does not do (read this first and save yourself a detour)

- **One log at a time**: no multi-file comparison, no multi-channel overlay.
- **No transmission**: offline analysis only — no live connection, no cyclic statistics, no bus load.
- **No `.trc` / `.gz`**: only `.asc` and `.blf` are accepted.
- **No printing, no batch reports.**

---

## 2. Installation and Launch

1. Double-click the installer (`logCan_setup_*` or the matching build). The program always installs to `C:\logCAN` and also creates a desktop shortcut.
2. Double-click `logCAN.exe`.
3. The first launch shows the default **layout A**, all four panels empty, waiting for a file.

The window opens maximized. Its title stays fixed and does not follow the name of the opened file.

![UseQThread1-tuya](imagelib/init0.png)

---

## 3. Five-Minute Quick Start

The shortest path — four steps to your first curve:

1. **Open a log**: `Ctrl+O` → choose `07_big_100k.asc` (or any `.asc` / `.blf`).
   Progress is shown in the overlay above the message list; once reading finishes, the table has data.
2. **Load a DBC**: `Ctrl+D` → choose `10_full_features.dbc`.
   The status bar shows `DBC loaded: 10_full_features.dbc (7 messages / … signals)` and a green "DBC match check passed" banner appears at the top of the message list.
3. **Look at signals**: click any row in the message list → the hex view on the left shows that frame's bytes and the signal tree jumps to the owning message.
4. **Plot a curve**: double-click a signal in the signal tree → a curve appears in the trend chart.

![UseQThread1-tuya](imagelib/init1.png)

---

## 4. UI Overview and Layouts

### 4.1 The four panels

| Panel | Purpose | Empty-state text |
|---|---|---|
| Signal tree / Dictionary tree | One tab group, switched on demand. The signal tree answers "which signals are in this log", the dictionary tree answers "what does the DBC define" | `No DBC loaded` / `No log opened` |
| Message list | Main work area; every frame lives here | `No log opened yet` |
| Hex view | Hex and ASCII of the selected frame, colored per signal | `No message selected` |
| Trend chart | Signal curves, marks, playback | `Add a signal` |

### 4.2 Four layouts: three built-in plus your own

The tool ships with three layouts **A / B / C** plus a **user** slot you can reshape freely:

| Layout | Structure | Good for |
|---|---|---|
| **A** (default) | Left column: signal/dictionary tree tab on top, hex view below; right column: message list (2 parts) on top, trend chart (1 part) below; left width 300 | Message-centric, curves on the side |
| **B** | Same left/right split as A, but the right column is swapped: trend chart on top (2 parts), message list below (1 part) | Curve-centric |
| **C** | Three columns: left = dictionary tree (300), middle = message list (top 2 : bottom 1 trend chart), right = signal tree on top / hex view below (width 200) | Wide screens, messages and signals side by side |
| **user** | Whatever shape you dragged, split and merged into | The way you like it |

How to switch:

- Three toolbar buttons `Layout A` / `Layout B` / `Layout C`, mutually exclusive;
- Shortcuts `Ctrl+1` / `Ctrl+2` / `Ctrl+3`;
- While you are on the user layout none of the three buttons is checked — that is normal: your current shape does not belong to any template.

**A/B/C are read-only templates**: no amount of dragging pollutes them, and they do not depend on any external JSON file (they are generated by the program).
**The user slot is saved on exit**: after dragging splitters, splitting tabs or pulling out a floating window, just close the window — next launch looks the same.

To go back to the factory state: `Ctrl+L` (or View menu → `Reset to default layout`); the status bar reports `Default layout restored`.

![UseQThread1-tuya](imagelib/layout_b.png)

![UseQThread1-tuya](imagelib/layout_d.png)

### 4.3 `Ctrl+Tab`: message list and trend chart, vertical split ⇄ same tab group

Want the table to take the full height while reading messages, then the chart to take the full height while reading curves? Press `Ctrl+Tab`:

- **Vertical split** → **both become one tab group** (only one visible at a time);
- Press again → back to the vertical split.

Two rules to remember:

1. This only touches the **message list + trend chart pair**; the signal tree and hex view are unaffected.
2. After switching, the current layout is recorded as **user** (all three layout buttons unchecked). This is intentional — a temporary tweak must not pollute the built-in templates.

If the message list and trend chart are not in the same container (for example you dragged the trend chart into its own floating window), the tool reports `Message list and trend chart are not in the same container; cannot switch`.

![UseQThread1-tuya](imagelib/layout_switch1.png) 
![UseQThread1-tuya](imagelib/layout_switch2.png)

### 4.4 Showing and hiding panels

The View menu has five checkable items: signal tree, dictionary tree, hex view, waveform, message list.

- Uncheck → the panel closes; check again → it is recreated (its content is rebuilt; trend chart curves are not restored).
- The message list can be closed too, but then you can no longer work from the table, so it is usually not a good idea.

---

## 5. Opening Logs

### 5.1 Four ways to open

| Way | Action |
|---|---|
| Menu | File → Open log… |
| Toolbar | Click `Open log` |
| Shortcut | `Ctrl+O` |
| Drag and drop | Drop an `.asc` / `.blf` anywhere onto the main window |

File → Recent files also keeps the last 5 entries; click one to reopen it.

### 5.2 What you see while loading

1. The message list is covered by an overlay showing a progress bar and `Parsing messages… N frames read`;
2. The overlay has a **Cancel** button so you can abort at any time;
3. When reading finishes the overlay disappears and the left part of the status bar shows `file name · size · N frames · first time – last time s`.

### 5.3 Load failures

| Symptom | Cause |
|---|---|
| Dialog `Cannot open file`, text "file does not exist" | Broken path |
| Dialog `Unsupported format` | You dropped a `.trc` / `.gz` / something else |
| Dialog `Parsing failed` | Corrupted or malformed file (for example a truncated `.blf`) |

The error dialog has a "Copy error information" button so you can paste the details to someone else for triage (truncated BLF files usually come from an interrupted copy).

---

## 6. Loading DBC and the Match Check

### 6.1 Loading

`Ctrl+D`, or File → Load DBC…, or drop a `.dbc` onto the window.

- **DBC loading is synchronous**, so a large file (for example the 274 KB `ThinkCity.dbc` with 501 messages) freezes the UI briefly. That is expected.
- After loading, the right part of the status bar shows `DBC: file name · M1 v0.1` and the middle part shows in blue `DBC loaded: … (N messages / M signals)`.
- **Encoding**: the file is first read as UTF-8, then with the system encoding (GBK on Chinese Windows), and finally with Latin-1 as a fallback. Chinese comments therefore work in almost all cases; mojibake means the file fell through to the last fallback — the structure still parses, only the comment text is garbled.

### 6.2 The match check: this banner matters

After both a log and a DBC are loaded, a banner appears at the top of the message list telling you whether this DBC can actually decode this log:

| Banner color | Text | Meaning |
|---|---|---|
| Green | `DBC match check passed: N frames / M IDs all covered by definitions` | Every frame ID in the log is defined in the DBC; decoding is reliable |
| Yellow | `DBC match check: N IDs undefined (M frames), K IDs with DLC inconsistent with the definition` | Some IDs are not defined, or the defined length does not match the actual byte count. Hover to see the first 8 concrete IDs |
| Yellow (no DBC) | `No DBC loaded, signal decoding unavailable` | No DBC yet; the banner has a `Load DBC` button |

The yellow banner has a `Change DBC` button on the right that loads another file and re-runs the check. Both green and yellow banners can be dismissed with `×`.

Note: the check runs once over the **whole log** and does not follow your search or filter conditions.
![UseQThread1-tuya](imagelib/tracewin_banner.png)

### 6.3 What to do when the DBC has problems

- On **error-level** diagnostics a `DBC diagnostics` dialog opens automatically, listing line number, severity and original text for every problem, so you can go straight to the file.
- Warnings alone do not interrupt you, but a `N warnings` badge appears in the right part of the status bar; File → DBC diagnostics… reopens the list at any time (the item is greyed out when there is nothing to show).

![UseQThread1-tuya](imagelib/dbc_issue.png)

---

## 7. Message List

### 7.1 What the columns mean

| Column | Content | Note |
|---|---|---|
| `#` | Original frame index, starting at 1 | **Unchanged** by sorting or filtering; always the frame's position in the file |
| `Time` | Relative seconds or `HH:mm:ss.mmm` | Double-click the header to toggle relative/absolute |
| `ID` | Hexadecimal ID | Extended frames shown in 29-bit form |
| `Type` | `STD` / `EXT` / `FD` / `EXT/FD` | Only these four; there is no separate "remote frame" or "error frame" |
| `Dir` | `Rx` / `Tx` / `—` | `—` when the log records no direction |
| `DLC` | **Actual data byte count** | Not the length declared in the DBC. Declared 8 but only 3 present → shows 3 |
| `Data` | First 8 bytes, space-separated uppercase hex | Double-click for the full data in frame details |
| `Message` | Message name from the DBC | Empty when undefined, and the whole row fades (50% opacity) |
| `Decoded signals` | Up to 3 `name=value` pairs, separated by `; ` | Shows `…+N` when there are more; the full set is in frame details |

### 7.2 Sorting and time mode

- Click the `#` / `Time` / `ID` headers to sort, click again to reverse; the default is ascending time.
- Clicking any other header reports that the column is not sortable.
- **Double-click the `Time` header** to switch between relative and absolute time. This only affects the message list; the trend chart X axis is switched from its own context menu.

### 7.3 Search and filtering

The filter bar has two rows; the first is always visible, the second expands via `Advanced`.

![UseQThread1-tuya](imagelib/search1.png)

First row:

- **Search box**: matches the hex or decimal text of the ID, and the "message name + signal name" substring. Takes effect 150 ms after typing, or immediately on Enter. `Ctrl+F` focuses it.
- **Hit count**: how many rows currently match.
- **Clear all**: clears every condition in one go. (The tooltip mentions `Esc`, but `Esc` in fact only clears the selection, not the filter.)

Second row (advanced):

| Condition | Usage |
|---|---|
| ID | Comma-separated values: `0x1A0, 0x455`; the last digit accepts `?` as a wildcard: `29?` matches decimal 291 (i.e. `0x123`); plain decimal IDs also work |
| Direction | `Rx` / `Tx` / All |
| Start / End time | Enter as `HH:MM:SS.mmm`; the shorter `MM:SS` is accepted too |
| Only DBC-defined | Show only messages defined in the DBC |

All conditions are combined with **AND**, every change applies immediately, and there is no "Apply" button.

When nothing matches, an overlay reading `No matching messages` covers the table.

**F3 for the next hit**: with text in the search box, `F3` wraps around from the current row to the next match; if nothing matches you get a message.

### 7.4 Status line

A grey line under the table, in one of three forms:

- With a selection: `3 rows selected · showing 120 / 1200 total · 0.000 – 12.345 s`
- With a filter: `showing 120 / 1200 total · 0.000 – 12.345 s`
- Neither: `1200 total · 0.000 – 12.345 s`

The time span is always the **whole log**, first frame to last frame, and does not narrow with filtering. It follows the relative/absolute time setting.

### 7.5 Context menu

Right-clicking any row acts on **the row under the cursor** (if that row was not selected, it is selected first).

| Item | Purpose |
|---|---|
| Copy message ID | `0x1A0` for standard frames, 8 digits for extended frames: `0x18FF50E5` |
| Copy data bytes | As `AA BB CC`; greyed out for remote frames without a data area |
| Copy row(s) / Copy N selected rows | Tab-separated, one row per line, identical to what the table shows (including the decoded signals column) |
| Copy frame details | A multi-line plain-text block: index/time/ID/type/direction/message name/comment/all signal values/raw data |
| Show only this ID (0x1A0) | Same as typing that ID into the ID filter and applying it |
| Clear ID filter | Clears only the ID condition, keeping the others |
| Export whole row… / Export N selected rows… | Opens the export dialog with the range preselected |
| Add to trend chart ▸ | Submenu: `All signals (N)` plus one entry per signal of that message |
| Add mark at this time | Inserts a time mark at the current frame (all plots stay in sync) |
| Clear all marks | Removes every mark added in this session and resets the numbering |

![UseQThread1-tuya](imagelib/tracewin_context.png)

### 7.6 Frame details popup

Double-click a row, or press `Enter` / `F2`, to open a popup roughly 430 px wide (clicking outside closes it):

- Index, time (6 decimals), ID, type, direction, actual byte count
- Message name, DBC-declared DLC, transmitting node
- DBC comment, message attributes
- **All** signal values (multiplexed signals that are not active show `—`)
- The complete raw data, 8 bytes per line

Text in the popup can be selected and copied directly.

![UseQThread1-tuya](imagelib/frame_detail.png)

### 7.7 Table tips

- `Ctrl+wheel` zooms the font (8–14) and the value is written to the settings.
- `Ctrl+A` selects all, `Esc` clears the selection (not the filter).
- Zebra striping (light tint on odd rows) is **always on, with no switch**. Rows with undefined IDs fade out as a whole, so "not covered by the DBC" is visible at a glance.
- Every 100th, 200th… row number is drawn bold, which makes counting rows easier.
- **Drag a row onto the filter bar** to fill the ID filter with that row's ID automatically.

---

## 8. Signal Tree and Dictionary Tree

They share one tab group, switched at the top. Understanding the difference is key to understanding the tool:

| | **Signal tree** | **Dictionary tree** |
|---|---|---|
| Data source | DBC definitions **∩** messages that actually occur in the log | The full DBC definition, independent of the log |
| Question it answers | "Which signals are in this log?" | "What exactly does this DBC define?" |
| Can add curves | Yes (double-click / drag / context menu) | No (read-only) |
| Search box | `Search signal name…` | `Search message / signal…` |
| Selection | Multi-select (drag several signals at once) | Single row |

Tree structure:

![UseQThread1-tuya](imagelib/signal_dictionary_tree.png)

Signal nodes have distinct icons: **a signal with a `VAL_` table counts as a digital value** (step / lane display), **without a value table it counts as analog** (continuous curve). A 1-bit boolean without a value table is still treated as analog.

### 8.1 What you can do in the signal tree

| Action | Result |
|---|---|
| Double-click a signal | Adds it to the trend chart (no duplicate if already there) |
| Select several signals and drag to the trend chart | Added one by one |
| Right-click a signal | `Add to waveform panel` / `Copy signal name` / `Copy signal key` (as `0x1A0:EngineSpeed`) |
| Right-click a message node | `Copy message name` / `Filter this message in the message list` / `Copy message ID` |
| Right-click an info or attribute row | `Copy this content` |
| Double-click a message node | Only expands/collapses, it does **not** filter the message list |
| Single-click a message node | Selection only, **no** filtering (use the context menu to filter) |

The signal tree's summary line shows `N messages · M signals`.

---

## 9. Hex View

Select any row in the message list and the hex view shows that frame immediately.

### 9.1 Display rules

- 8 bytes per line; the offset on the left is 4-digit uppercase hex: `0000`, `0008`, `0010`…
- The `0`–`7` header is the byte position within the line.
- The rightmost `ASCII` column shows the character for byte values 32–126 and `.` otherwise. It mainly helps to recognize string payloads (VIN, version numbers, serial numbers) at a glance.
- A 64-byte CAN FD frame occupies 8 lines.
- **Signal coloring**: with a DBC loaded and the ID defined, bytes belonging to a signal get a light background (an 8-color palette, cycling); all bytes of one signal share the same color.
- Hovering or selecting a byte draws a border and highlight; selecting a signal draws a **2 px black frame** around its byte range.

### 9.2 Frames around cross-line signals

When a signal crosses a line boundary (for example start bit in byte 6, length 24 bits), the rule is: **each line gets its own complete rectangle**.

Visually the two rectangles sit side by side at the line boundary with a narrow gap, so they look like two separate frames rather than one connected outline. This is intentional.

![UseQThread1-tuya](imagelib/hexview1.png)

### 9.3 Bottom info line

| Situation | Display |
|---|---|
| Nothing selected or hovered | `0x600 · 64 bytes in total` |
| Hovering or clicking a byte | `Byte 3 = 0xA5 · signal EngineSpeed = 1234.5 (bit 16\|16)` |
| Dragging over a range of bytes | `6 bytes selected (offset 2)` |

---

## 10. Trend Chart

The trend chart is the densest part of the tool; read this whole section once before you start.

### 10.1 Window structure

Three layers from top to bottom:

1. **Toolbar** (three groups):
   - Left: `Play/Pause/Stop`, `Recolor`, `Fit Y axis`, `Auto scale` (checkable), `Zoom out`, `Zoom to initial`, `Edit view name`, `Snapshot`, `New plot`
   - Middle: `1x` / `2x` / `4x` / `8x`
   - Right: `Start time:` / `Duration:` (filled during playback), `Playback mode` (currently fixed), `Time` (pick a time range)
2. **Plot area**: can be split vertically into several plots (each is an independent chart with its own draggable splitter). Each plot has a 14 px vertical strip at its left edge with two small buttons: close (×) and time mode (currently inactive).
3. **Bottom tabs**: `Marks` / `Navigation`, defaulting to `Navigation`.

With several plots, **only the topmost one draws the X axis ticks**; the others share the same time window.

**The legend is not a separate widget** but a translucent list floating in the top-left corner of the plot area. Its structure matters:

- A top-level item = one exclusive Y axis;
- Indented children = they **share the Y axis of their parent**.

![UseQThread1-tuya](imagelib/analyzer1.png)

### 10.2 How to add curves

Three entry points, all equivalent:

1. **Double-click a signal in the signal tree** (most common);
2. Signal tree context menu → `Add to waveform panel`;
3. Message list context menu → `Add to trend chart ▸ All signals` (adds every signal of that message at once).

You can also **drag a signal tree node onto a specific plot** to add it to that plot.

Rules:

- Prefer an empty plot (one without any curve); only create a new plot when there is none;
- There is **no limit** on the number of curves (only memory and the plot count limit you);
- When the first curve is added the X axis shows the whole log; later additions keep the current viewport.

### 10.3 How to remove curves

Three ways, ordered by usefulness:

| Way | Action | Scope |
|---|---|---|
| **Plot area context menu → Remove signal ▸** | First item `Remove all` deletes every curve in **this plot**; below the separator each curve is listed, click to remove | This plot |
| Legend item context menu → Remove signal | Removes that one curve | Single curve |
| Right-click a Y axis → Remove axis | Removes all curves on that axis (including children sharing it) | The whole axis |

![UseQThread1-tuya](imagelib/trendchart_context.png)

### 10.4 Zoom and pan

| Where | Effect |
|---|---|
| Drag with the left button inside the plot area | **Rubber-band zoom**: all plots switch their X axis to the selection, Y axes scale proportionally to the vertical extent |
| Drag outside the plot area (axes, margins) | **Pans** the X axis; the cursor turns into a hand |
| Wheel over the time axis area | **Zooms the X axis** around the mouse position |
| Wheel inside the plot area | No reaction (by design) |
| Wheel over the left Y axis area | No reaction |

- A selection narrower than **0.05 s** is ignored and nothing happens — use the wheel first to zoom into a very narrow region.
- Selections are ignored while playback is running.
- `Zoom out` steps back level by level; `Zoom to initial` returns to the whole log.
- With toolbar `Auto scale` checked, every repaint fits the Y range automatically; `Fit Y axis` then has no effect.

### 10.5 Shared Y axes

Scenario: two curves with wildly different units (one 0–7000 rpm, one 0–100%) each get their own Y axis, and one of them is flattened into a straight line. The fix is to let them **share one axis**.

**Create a share**: drag one legend item **onto another legend item** and drop → the dragged one becomes a child and follows the parent's Y range.

**Remove a share**: drag the child **out of the legend tree** (anywhere outside the tree) and drop → it becomes top-level again with its own axis.
**Share across plots**: drag the child **out of the legend tree** (onto another plot) and drop → it becomes top-level again with its own axis.
**When sharing is not allowed**: a digital signal cannot host others — dropping onto one reports `Cannot attach to a digital signal`; digital signals cannot be attached to each other either.

**Curve visibility and color** are not in the legend but in the table on the `Marks` tab at the bottom — the checkbox in column 1 shows/hides a curve, the swatch in column 2 changes its color. This is currently the only place to toggle curve visibility.

![UseQThread1-tuya](imagelib/analyzer2.png)

### 10.6 Time marks

Three sources:

1. Plot area context menu → `Add mark` (at the current mouse X position);
2. Message list context menu → `Add mark at this time` (at that frame's time);
3. **Multi-selecting a range** in the message list → two marks are placed at both ends automatically, and the `Marks` tab shows statistics for that range.

Rules and limits:

- At most **20 marks**; beyond that you get `At most 20 marks, please clear some first (right-click → Clear all marks)`.
- Colors cycle through 4, so adjacent marks always differ; the 5th matches the 1st and is told apart by its number.
- Marks are synchronized across all plots; dragging one moves the others.
- Marks are **only drawn while the `Marks` tab is selected**; switching to `Navigation` hides them.
- If the mark's time is outside the current view, the view is panned there first, so it never gets added invisibly.
- `Clear all marks` removes them all and resets the numbering.

![UseQThread1-tuya](imagelib/timetickline1.png)

### 10.7 Digital lanes

Digital signals (those with a `VAL_` table) are not drawn as continuous curves but as **lanes**:

- Each digital signal occupies one horizontal lane, stacked from the bottom of the plot area upwards;
- Lanes are separated by dotted lines (drawn in the middle of the gap between two lanes, not along an edge);
- State values are drawn as colored blocks inside the lane, connected by a step line;
- Lane height depends on the number of states: 2 states (boolean) = 20 px; 3–8 states = 12 px each (max 44 px); more than 8 states are compressed into a 40 px band;
- The digital area takes at most **60%** of the plot height; beyond that all lanes are scaled down proportionally (minimum 10 px);
- The Y axis of digital signals is hidden — no ticks to worry about, just read the shapes;
- Hiding a digital signal moves the lanes below it up to fill the gap.

![UseQThread1-tuya](imagelib/digital1.png)

### 10.8 Playback

| Button | Effect |
|---|---|
| `Play` (becomes `Resume` after a pause) | Advances the view over time |
| `Pause` | Stops where it is |
| `Stop` | Ends playback |
| `1/2/4/8x` | Playback speed |

- Once playback starts, `Start time:` and `Duration:` in the top right show the interval.
- Rubber-band zoom and drag panning are disabled during playback (so they don't fight the playback view).
- The `Playback mode` dropdown is currently fixed and cannot be switched to online mode.

### 10.9 Screenshots and data export

| Entry | Output |
|---|---|
| Plot area context menu → `Snapshot` | PNG of **the current plot only** (default name `plot_YYYYMMDD_HHMMSS.png`) |
| Right-click a Y axis → `Save image` | PNG of that plot |
| Right-click a Y axis → `Export data` | CSV of the curves on that axis |
| Toolbar `Snapshot` | You type a path which is treated as a **directory**: it is created, one `screenshot_<timestamp>.png` is saved, then one `plot_N.csv` per plot |

---

## 11. Linking: Messages and Waveforms

What is already wired up (safe to rely on):

| Your action | What happens |
|---|---|
| Single-click a row in the message list | The hex view shows that frame; the signal tree jumps to the owning message; **all plots flash an orange vertical line** at that time (2 flashes, then it disappears after 800 ms) |
| Multi-select a range in the message list (Shift/Ctrl) | Two red marks are placed at both ends of the range, and the `Marks` tab shows statistics for it |
| Double-click a signal / add via context menu | The curve appears in the trend chart |
| Signal tree context menu → "Filter this message in the message list" | The message list is filtered to that ID |
| Message list context menu → "Show only this ID" | Same result (done inside the list) |
| Switch log / re-parse | Message list, hex view, signal tree and trend chart all refresh together (trend chart curves are cleared) |

## 12. CSV Export

### 12.1 Entry points

`Ctrl+E`, File/Analysis → Export current view…, the toolbar `Export` button, or the message list context menu `Export whole row…` / `Export N selected rows…`.

### 12.2 Options

| Option | Values | Default |
|---|---|---|
| Range | Whole log / Current filter result / Selected rows only | "Current filter result" when a filter is active, otherwise "Whole log"; entering from the context menu with a multi-selection chooses "Selected rows only" |
| Content | Raw frames only / Raw frames + signal values / Signal values only | Raw frames + signal values |
| Time format | Absolute `HH:mm:ss.zzz` / Relative (seconds, 6 decimals) | Absolute |
| Encoding | UTF-8 (with BOM) / GBK | UTF-8 with BOM |
| Separator | Comma / Semicolon / Tab | Comma |

The output path defaults to the log's directory and name: `demo.blf` → `demo_signals.csv`.

![UseQThread1-tuya](imagelib/tracewin_export1.png)

### 12.3 Columns and behaviour

- The header always starts with `#,Time`; unless "signal values only" is selected it continues with `ID,Type,Direction,DLC,Data,Message`, and signal columns are appended last.
- When signal names collide, the message name is prefixed automatically to tell them apart.
- Signal columns are grouped per message; a row only fills the columns of its own message, the others stay empty.
- Enumerated signals are written as enum text, numeric signals as physical values (without units).
- Export shows a progress bar and can be cancelled; **cancelling leaves no half-written file** and does not touch the original (atomic write).
- "Open file" and "Open containing folder" become available only after the export finishes.

> To make Excel open the file by double-click without mojibake, keep the default UTF-8 with BOM. GBK is for old Excel versions or specific downstream systems.

---

## 13. Settings

`Ctrl+,`. Note: **there is no OK/Cancel — changes apply immediately**; the only button at the bottom is Close.

| Page | Item | Description |
|---|---|---|
| Appearance | Theme | Light / dark. The trend chart plot area stays light, so it will not look uniform in dark mode |
| Appearance | Monospace font, size 8–14 | Affects the message table and hex view. "Follow system" still ends up on Consolas |
| Appearance | Table row height | Compact 20 / Standard 22 / Roomy 26 |
| Appearance | Show grid lines | Message table only |
| Data | Show absolute time by default | Applies to both the message table and the trend chart |
| Data | Time precision | Milliseconds (3) / microseconds (6); the trend chart always uses milliseconds for absolute time |
| Data | Large file policy | Load directly / Ask before loading / Refuse to load (applies above 2 GB) |
| Language | Simplified Chinese / English | Written to the settings, **takes effect after a restart** |

---

## 14. Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+O` | Open log |
| `F5` | Re-parse the current log (filter conditions are kept) |
| `Ctrl+D` | Load DBC |
| `Ctrl+E` | Export current view |
| `Ctrl+,` | Open settings |
| `Ctrl+F` | Focus the search box |
| `F3` | Jump to the next search hit |
| `Ctrl+A` | Select all message rows |
| `Ctrl+C` | Copy the current frame |
| `Esc` | Clear the selection (not the filter) |
| `F2` / `Enter` | Open frame details |
| `F1` | Open the built-in usage guide (older text; this document is authoritative) |
| `Ctrl+L` | Reset to the default layout (A) |
| `Ctrl+1` / `Ctrl+2` / `Ctrl+3` | Switch to layout A / B / C |
| `Ctrl+Tab` | Toggle message list and trend chart between "vertical split ⇄ same tab group" |
| `Ctrl+wheel` | Message table font zoom 8–14 |

**Not wired up**: `←/→`, `+/-`, `0`, `Delete` in the trend chart do nothing, and `Insert/Delete` in the message list do nothing either (use the context menu to add or remove curves).

---

## 15. FAQ

**Q: I opened a log but the table is empty. Why?**
A: Three possibilities: (1) the file really contains no valid frames (try `05_empty.asc`); (2) loading was cancelled; (3) filter conditions are left over — click `Clear all` in the filter bar.

**Q: Why do some rows look faded with an empty signals column?**
A: The message ID of that row is not defined in the DBC (or no DBC is loaded yet). Undefined rows are drawn at 50% opacity on purpose as a visual hint. After loading a DBC the yellow banner tells you how many IDs are undefined.

**Q: The DLC column shows 3 but the DBC says 8 — is that a bug?**
A: No. The `DLC` column shows the **actual data byte count**, not the value declared in the DBC. Such mismatches are counted as "DLC inconsistent with the definition" by the yellow banner.

**Q: I added a curve but see nothing in the trend chart.**
A: Check in order: (1) is the curve hidden? See the checkbox in column 1 of the `Marks` tab; (2) is the Y range not covering the data? Click `Fit Y axis` or check `Auto scale`; (3) has the time window wandered into a region without data? Click `Zoom to initial`.

**Q: Why do the two curves use different colors than the hex view?**
A: Known behaviour. The hex view picks from an 8-color table by the signal's index in the DBC, while the trend chart picks from a 20-color pool by insertion order; the two rules differ, so the same signal usually has different colors on each side.

**Q: Rubber-band zoom does nothing.**
A: Two reasons: (1) the span is under 0.05 s and is ignored; (2) playback is running. Try the wheel over the time axis area instead.

**Q: The curve disappeared while I was dragging the legend.**
A: Dropping **inside the legend tree, on empty space** is treated as a delete. To remove a share, drag **outside the legend tree** before releasing.

**Q: After restarting, the layout is still there but all curves are gone.**
A: By design. The layout (splitters, docking, tabs) is saved into the user slot, but curve sets, Y axis settings and marks **are not saved**.

**Q: Chinese comments in the DBC are mojibake.**
A: The file is neither UTF-8 nor in the system encoding, so it fell through to the Latin-1 fallback. The structure still works, only the comment text is garbled. Re-save the file as UTF-8 in Notepad and load it again.

**Q: Loading a large file is slow / the UI freezes.**
A: Log parsing runs on a background thread and you can watch the progress while it works. But **DBC parsing is synchronous**, so a few hundred KB DBC freezes briefly. 100k frames take about 0.15 s and 1M frames about 1.5 s (Release build, reference values).

**Q: Why does the built-in guide (F1) differ from the actual UI?**
A: The built-in text is older (it still says "hex view on the right", BLF not yet supported, etc.). This document is authoritative.

**Q: What are "测试1" and "测试2" in the context menu?**
A: Debug leftovers from development; clicking them only shows `Just test`. Ignore them in normal use.

