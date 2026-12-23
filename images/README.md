# Wiki figures

Every file in this directory except `widget-plotxy.png` is currently a **blank placeholder** (a grey panel with a diagonal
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
| `home-hero.png` | 960×540 | One attractive full-window shot of an example (e.g. `Advanced_c99_glfw`) with several bars open — the page's lead image |
| `home-feature-rotoslider.png` | 960×360 | The reworked RotoSlider mid-drag, showing the contrast rings and comet-tail arc |
| `home-feature-alignment.png` | 960×360 | A bar demonstrating `align_right` and `full_width` next to default left-aligned rows |

## Getting-Started

| File | Size | Intended content |
|---|---|---|
| `getting-started-first-bar.png` | 960×540 | The result of the page's ~20-line first-bar program: a small window with one bar |

## Widget-Gallery-and-RotoSlider

| File | Size | Intended content |
|---|---|---|
| `widget-bool-checkbox.png` | 640×240 | A `TW_TYPE_BOOL32` row showing the checkbox in both states |
| `widget-numeric-slider.png` | 640×240 | A float row with its slider, `-`/`+` buttons and the value field |
| `widget-color-picker.png` | 640×240 | A `TW_TYPE_COLOR3F`/`COLOR32` row with the colour picker expanded |
| `widget-quaternion-ball.png` | 640×240 | A `TW_TYPE_QUAT4F` row with the rotation ball widget open |
| `widget-direction-arrow.png` | 640×240 | A `TW_TYPE_DIR3F` row with the direction arrow widget open |
| `widget-enum-popup.png` | 640×240 | An enum row with its selection popup list open |
| `widget-button-separator.png` | 640×240 | A button row and a separator row together |
| `widget-string-editinplace.png` | 640×240 | A `TW_TYPE_CDSTRING` row during edit-in-place, caret visible |
| `widget-multiline-text.png` | 640×240 | A multiline text widget (`lines=N`) with its scrollbar |
| `widget-plotxy.png` | 560×430 | A `TW_TYPE_PLOTXY` widget showing a Lissajous figure (a real capture of `Advanced_c99_glfw`, not a placeholder) |
| `widget-group-nesting.png` | 640×240 | Two levels of nested groups, one open and one folded, showing indentation |
| `widget-struct-summary.png` | 640×240 | A struct group folded, showing its summary string, and expanded below |
| `widget-help-bar.png` | 640×240 | The help bar showing wrapped help text for a hovered variable |
| `rotoslider-anatomy.png` | 960×360 | Annotated drawing of the RotoSlider: centre, rings, comet tail, sweep arc, hidden cursor |
| `rotoslider-interaction.png` | 960×360 | Sequence strip: press → drag past 180° → release, showing arc direction tracking |

## Variable-Parameters-Reference

| File | Size | Intended content |
|---|---|---|
| `params-label-alignment.png` | 640×240 | Same bar twice: default left-aligned vs `align_right=true`, including an over-long label showing the ellipsis flipping side |
| `params-full-width.png` | 640×240 | A `full_width=true` row spanning label+value width vs a normal two-column row |
| `params-min-max-step.png` | 640×240 | A numeric row annotated with the effect of `min`, `max`, `step`, `precision` |
| `params-multiline-lines.png` | 640×240 | The same string variable with `lines=1` and `lines=5` |

## Bar-Parameters-Reference

| File | Size | Intended content |
|---|---|---|
| `bar-anatomy.png` | 960×360 | Annotated bar: title bar, fold/iconify buttons, label column, value column, scrollbar, resize grip |
| `bar-position-size.png` | 640×240 | Effect of `position` and `size` on a bar |
| `bar-colors-alpha.png` | 640×240 | The same bar with different `color`/`alpha`/`text` settings |
| `bar-iconified.png` | 640×240 | A bar in normal and iconified state |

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
| `integration-glfw3-result.png` | 960×540 | The finished minimal GLFW3 integration app from the guide |
| `integration-sdl3-result.png` | 960×540 | The finished minimal SDL3 integration app from the guide |
