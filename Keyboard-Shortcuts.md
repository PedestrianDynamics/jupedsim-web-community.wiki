# Keyboard Shortcuts

This page lists every keyboard shortcut recognized by the Web-Based JuPedSim
canvas editor. Shortcuts are organized in two layers:

- **Global mode keys** fire whenever you are *not* mid-drawing a polygon and
  no input field is focused.
- **Drawing-context keys** fire only while you are placing vertices in a
  polygon (walkable boundary or obstacle).

The two layers never collide: `P` means "snap perpendicular to last
segment" while drawing, and "toggle pan mode" outside drawing.

## Global mode keys

| Key | Action |
| --- | --- |
| `S` | Select mode |
| `M` | Move mode (click-drag elements) |
| `R` | Rotate mode (click element, rotate with mouse) |
| `E` | Erase mode (click element to remove) |
| `P` | Toggle pan mode (hold the cursor in pan style until pressed again) |
| `D` | Distance measurement mode |
| `Z` then `A` | Zoom Auto (fit all geometry) |
| `Z` then `W` | Zoom Window (drag a rectangle) |
| `Z` then `V` | Zoom Previous (restore the last view) |
| `Space` (held) | Temporary pan while held |
| `Arrow keys` | Pan viewport (accelerates on rapid repeats) |
| `Home` or `H` | Recenter viewport |
| `Esc` | Clear selection / cancel current mode → Select |
| `Delete` / `Backspace` | Delete current selection |
| `Shift+P` | Toggle perf overlay |
| `Ctrl/Cmd+C` | Copy current selection |
| `Ctrl/Cmd+V` | Paste |
| `Ctrl/Cmd+Z` | Undo |
| `Ctrl/Cmd+Shift+Z` or `Ctrl/Cmd+Y` | Redo |
| `Ctrl/Cmd+A` | Select every drawable element |

## Drawing-context keys

These fire only while you are placing vertices in a polygon
(walkable boundary or obstacle). Once you finish or cancel the polygon, the
global keys above take over again.

| Key | Action |
| --- | --- |
| `Click` | Place a vertex |
| `X` | Lock to X axis |
| `Y` | Lock to Y axis |
| `P` | Snap perpendicular to last segment (requires ≥2 vertices) |
| `C` | Close polygon (requires ≥3 vertices) |
| `0`–`9`, `.`, `-` | Type a dimension in meters |
| `Enter` | Commit dimension |
| `Backspace` | Edit dimension input |
| `Esc` | Drop preview segment, then cancel polygon |
| `Ctrl/Cmd+Z` | Remove last placed vertex |

## Notes

- `S` is **not** bound to "save". Saving is click-only via the toolbar.
- Shortcuts are inert while focus is in a text input, textarea, or
  contenteditable element — typing in the chatbot or an editor modal will
  never accidentally switch tools.
- Shortcuts are inert during simulation playback. Use the playback controls
  in the simulation panel.

## Source of truth

This page mirrors
[`docs/keyboard-schema.md`](https://github.com/PedestrianDynamics/Web-Based-Jupedsim/blob/main/docs/keyboard-schema.md)
in the main repository. Edits should be made there first; this page is
synced manually.
