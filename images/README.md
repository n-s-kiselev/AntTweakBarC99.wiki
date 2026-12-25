# Wiki figures

Files marked *(real capture)* below are screenshots of the library; every other file is still a **blank placeholder** (a gray panel with a diagonal
cross). Replace each one with a real screenshot or drawing, keeping the **same filename** — the wiki
pages reference these names directly, so no page edits are needed after substitution.

Sizes below are the placeholder dimensions and are only a hint about the intended shape
(`960×540` = full window, `960×360` = wide annotated diagram, `640×240` = small UI crop).
Replacements may be any size; PNG is expected.

Reference material already in the source repository that you may want to crop or redraw from:
`docs/rotoslider.png`, `docs/rotoslider0.png` (full-desktop captures of a RotoSlider drag),
`docs/NewRotoslider.svg`, `docs/New_Roto_Slider.pdf` (the reworked RotoSlider design drawings),
`docs/For_tasks.svg`.

## Home

| File | Size | Intended content |
|---|---|---|
| `home-hero.png` | 1611×1269 | The `Advanced_c99_glfw` window: Main (RotoSlider active, a full-width button and text), Lights, Graph (XY plot and color picker) and the help bar, over the 3D scene (real capture) |
| `home-feature-rotoslider.png` | 682×702 | The reworked RotoSlider mid-drag on the Green value of `Advanced_c99_glfw`: ring, bound ticks, arc and handle (real capture) |
| `home-feature-alignment.png` | 560×360 | A bar with default left-aligned rows (Width, Height), `align_right` rows (Red, Green, Blue) and `full_width` widgets (a button and a multiline text field) (real capture) |

## Getting-Started

| File | Size | Intended content |
|---|---|---|
| `getting-started-first-bar.png` | 1280×1024 | The window of the page's first-bar program, compiled from the page as is: one `Settings` bar over the `Background` color (real capture) |

## Widget-Gallery-and-RotoSlider

| File | Size | Intended content |
|---|---|---|
| `widget-bool-checkbox.png` | 480×157 | A `TW_TYPE_BOOL32` row showing the checkbox in both states (real capture) |
| `widget-numeric-slider.png` | 640×186 | Numeric rows: the value field, and the `-`/`+` and RotoSlider buttons of the hovered row (real capture) |
| `widget-color-picker.png` | 520×302 | A `TW_TYPE_COLOR3F`/`COLOR32` row with the color picker expanded (real capture) |
| `widget-quaternion-ball.png` | 520×331 | A `TW_TYPE_QUAT4F` row with the rotation ball widget open (real capture) |
| `widget-direction-arrow.png` | 520×302 | A `TW_TYPE_DIR3F` row with the direction arrow widget open (real capture) |
| `widget-enum-popup.png` | 520×192 | An enum row with its selection popup list open (real capture) |
| `widget-button-separator.png` | 520×157 | A button row and a separator row together (real capture) |
| `widget-string-editinplace.png` | 520×140 | A `TW_TYPE_CDSTRING` row during edit-in-place, caret visible (real capture) |
| `widget-multiline-text.png` | 520×244 | A multiline text widget (`lines=N`) with its scrollbar (real capture) |
| `widget-plotxy.png` | 514×394 | A `TW_TYPE_PLOTXY` widget showing a Lissajous figure (real capture) |
| `widget-colorpicker.png` | 514×636 | Two `TW_TYPE_COLORPICKER` widgets, without and with alpha (real capture) |
| `widget-group-nesting.png` | 520×273 | Two levels of nested groups, one open and one folded, showing indentation (real capture) |
| `widget-struct-summary.png` | 520×215 | A struct group folded, showing its summary string, and expanded below (real capture) |
| `widget-help-bar.png` | 1168×400 | A bar and the help bar listing its `help` texts and shortcuts (real capture) |
| `rotoslider-anatomy.png` | 572×592 | The RotoSlider mid-drag on "Light booster" in `Shapes_glfw`: ring, bound ticks, arc, line and handle; an annotated drawing may replace it (real capture) |
| `rotoslider-interaction.png` | 2270×465 | Three frames of one drag on the Green value: the start (0.45), turned toward max (0.79, violet arc), then back below the start (0.33, yellow arc) (real capture) |

## Variable-Parameters-Reference

| File | Size | Intended content |
|---|---|---|
| `params-label-alignment.png` | 1032×157 | Two identical bars, default left-aligned labels vs `align_right=true`; the over-long label keeps its start vs its end (real capture) |
| `params-value-alignment.png` | 1384×215 | Three identical bars with `valuealign=left`, `center` and `right`: a float, an integer, a string, an enum and a checkbox (real capture) |
| `params-full-width.png` | 1032×215 | The same multiline `Notes` (`lines=4`) in two columns vs with `full_width=true`, next to an `align_right` row (real capture) |
| `params-min-max-step.png` | 540×215 | Numeric rows: `Zoom` hovered with its `-`/`+`/RotoSlider buttons, a `hexa` integer, values at min and at max in their colors, a read-only value (real capture) |
| `params-multiline-lines.png` | 600×244 | The same string as a single-line field and with `lines=5` (real capture) |

## Bar-Parameters-Reference

| File | Size | Intended content |
|---|---|---|
| `bar-anatomy.png` | 1340×560 | Annotated bar: title bar, `F`/`S` buttons, iconify button, label and value columns, hovered row with its −/+/RotoSlider buttons, open and folded groups, separator, scrollbar, resize corners, shortcut-key line (real capture, labels drawn in Inkscape) |
| `bar-position-size.png` | 660×440 | A bar in a small window, annotated with the `position` offsets and the `size` dimensions (real capture) |
| `bar-colors-alpha.png` | 1192×205 | Three bars over colored stripes: the default color at the default `alpha=64`, `color` with `alpha=200`, a pale color with `text=dark` (real capture) |
| `bar-iconified.png` | 520×320 | A normal bar and an iconified one: its icon at the bottom left, hovered to show its title, above the help bar icon (real capture) |

## Widgets-and-Layout (internals)

| File | Size | Intended content |
|---|---|---|
| `layout-columns-anatomy.png` | 960×360 | Geometry drawing: `m_VarX0` / `m_VarX1` / `m_VarX2`, label vs value column, group indent, the 3-space gap |
| `layout-hierarchy-rows.png` | 960×360 | How a nested variable tree flattens into `m_HierTags` rows with levels and sub-lines |

## Rendering-and-Text (internals)

| File | Size | Intended content |
|---|---|---|
| `rendering-font-atlas.png` | 960×360 | A `CTexFont` glyph atlas with UV coordinates and `m_CharWidth` advance annotated |

## Integration guides

| File | Size | Intended content |
|---|---|---|
| `integration-glfw3-result.png` | 1280×1024 | The `Triangle_glfw` example window, the smallest complete GLFW3 integration (real capture) |
| `integration-sdl3-result.png` | 1280×1024 | The `Triangle_sdl` example window, the smallest complete SDL3 integration (real capture) |
