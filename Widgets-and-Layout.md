# Widgets and Layout

**Purpose:** how a bar's variable tree becomes rows, columns and pixels — the flattening pass, the
column geometry, label and value fitting, the layout parameters (`full_width`, `align_right`,
`align_left`, `valuealign`), multiline text, scrolling, and popups.

**Source covered:** `src/TwBar.c` (`CTwBar_Update`, `CTwBar_BrowseHierarchy`,
`CTwBar_ComputeLabelsWidth`, `CTwBar_ComputeValuesWidth`, `CTwBar_RowWidgetX0`,
`CTwBar_ListLabels`, `CTwBar_Draw`), `src/TwBar.h`.

## The pipeline

Layout runs in `CTwBar_Update()`, which is invoked when the bar is marked out of date
(`CTwBar_NotUpToDate()`) and before drawing:

```mermaid
flowchart TD
    A["CTwBar_Update()"]
    B["CTwBar_UpdateColors()<br/><i>rebuild the 45 color fields</i>"]
    C["clamp position and size<br/><i>m_Contained, minimum width/height</i>"]
    D["column geometry<br/><i>m_VarX0 / m_VarX1 / m_VarX2, m_VarY0..Y2</i>"]
    E["CTwBar_BrowseHierarchy()<br/><i>visible tree → m_HierTags rows</i>"]
    F["if valueswidth=fit:<br/>CTwBar_ComputeValuesWidth()<br/><i>then re-derive m_VarX1</i>"]
    G["CTwBar_ListLabels() / CTwBar_ListValues()<br/><i>build the row strings</i>"]
    H["ITwGraph BuildText into<br/>m_LabelsTextObj / m_ValuesTextObj"]
    I["resolve m_Layout<br/><i>TwBarLayout: content bounds, row height</i>"]
    J["CTwBar_Draw()<br/><i>backgrounds, widgets, text, handles</i>"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
```

Font-derived visual metrics are **not** recomputed here: they live in the bar's style context
(`m_Style`), resolved once at bar creation and on font change. See [[Style-and-Theming]].

## Step 1 — flattening the tree into rows

Drawing never walks the variable tree. `CTwBar_BrowseHierarchy()` recursively walks it once and
emits a flat `CHierTag` per displayed row into `CTwBar.m_HierTags`:

```c
typedef struct CHierTag {
    CTwVar *m_Var;
    int     m_Level;    /* nesting depth, drives indentation */
    bool    m_Closing;  /* last row of a group */
    int     m_SubLine;  /* 0 normally; 0..N-1 for a multiline atom */
} CHierTag;
```

Rules the walk applies:

- The root group itself emits no row; it resets the counter and starts at level `-1`, so top-level
  variables land at level 0.
- A group only recurses into its children when `m_Open` is true — a folded group contributes one row.
- Invisible variables (`m_Visible == false`) are skipped entirely.
- Only rows within `[_First, _Last]` are emitted — this is how vertical scrolling works: `m_FirstLine`
  selects the window of rows, so scrolling re-runs the walk rather than moving pixels.
- A **multiline** atom reserves `m_NbLines` consecutive tags, all pointing at the same `m_Var`, told
  apart by `m_SubLine`.
- The last emitted tag of a group is marked `m_Closing`, which the hierarchy-handle drawing uses.

Afterwards `m_NbHierLines` holds the total row count and `m_NbDisplayedLines` the visible count.

![Tree to rows](images/layout-hierarchy-rows.png)

## Step 2 — the column geometry

Three X coordinates, all relative to `m_PosX`, define the bar's columns (set in `CTwBar_Update()`):

```text
m_PosX
  │
  ├── m_VarX0 ──────────────── m_VarX1 ───────────────── m_VarX2 ──┐
  │   │                        │                         │         │
  │   │      LABEL COLUMN      │      VALUE COLUMN       │  right  │
  │   │  (indent + label text) │  (value text, sliders,  │  margin │
  │   │                        │   buttons, color bars)  │         │
```

![Column anatomy](images/layout-columns-anatomy.png)

| Field | Normal bar | Popup list (`m_IsPopupList`) |
|---|---|---|
| `m_VarX0` | `m_Font->m_CharHeight + m_Sep` | `2` |
| `m_VarX2` | `m_Width - m_Font->m_CharHeight - m_Sep - 2` | same |
| `m_VarX1` | `m_VarX2 - m_ValuesWidth` | `m_VarX2` (no value column) |

Two clamps always follow: the label column keeps at least 32 px (`m_VarX1 >= m_VarX0 + 32`) and
`m_VarX1` never exceeds `m_VarX2`. The vertical counterparts `m_VarY0`/`m_VarY1`/`m_VarY2` bound the
row area below the title bar.

The insets those expressions use now come from the style context —
`content_left_inset_px`, `content_right_inset_px`, `content_top_inset_px` and
`content_bottom_inset_px`, defaulting to `h+1`, `h+3`, `h+9` and `h+3` for a font of height `h`.

### `TwBarLayout` — the shared derived bounds

A second, smaller structure is resolved at the end of `CTwBar_Update()` and stored as
`CTwBar.m_Layout`. Its purpose is to give drawing and hit testing one shared source for row
positions instead of each rederiving them:

```c
typedef struct TwBarLayout {
    int content_x0, content_x1;   /* half-open */
    int content_y0, content_y1;   /* half-open */
    int row_height_px;            /* m_CharHeight + m_LineSep */
    int visible_row_count;
} TwBarLayout;
```

Unlike the `m_Var*` fields it is in **absolute screen coordinates** (it folds in `m_PosX`/`m_PosY`)
and its bounds are **half-open**; the inclusive endpoints the renderer wants are formed at the call
site. Four helpers consume it:

| Helper | Purpose |
|---|---|
| `CTwBar_LayoutRowY(bar, line)` | top Y of a row — `content_y0 + line*row_height_px` |
| `CTwBar_LayoutRowAtY(bar, y)` | the inverse, for hit testing |
| `CTwBar_MultilineBlockY(bar, line, *y0, *y1)` | half-open Y span of a multiline block, clamped |
| `CTwBar_MultilineBlockYForAtom(bar, atom, *y0, *y1)` | same, addressed by atom |

Row highlighting, pointer hit testing, keyboard activation, RotoSlider activation and enum popup
anchoring all go through these.

> [!NOTE]
> `TwBarLayout` is **derived from, not a replacement for**, `m_VarX0/X1/X2` and `m_VarY0/Y1/Y2`,
> which are still computed first and still used by the large majority of the code (~167 references
> versus ~10 for `m_Layout`). Treat it as a partial migration in progress.
>
> Only `content_y0`, `content_y1` and `row_height_px` currently have readers; `content_x0`,
> `content_x1` and `visible_row_count` are populated but not yet consumed anywhere.

## Step 3 — fitting the columns

Two functions measure content in font pixels by summing `m_CharWidth[c]` per character.

**`CTwBar_ComputeLabelsWidth()`** walks `m_HierTags` and returns the widest
`indent + label text + 3 spaces`, where `indent = m_Level * group_indent_px` and the step comes from
the bar's style context (`m_Style.geometry.group_indent_step_px`, default
`max(m_CharHeight - 6, 4)`) — the same spacing the hierarchy handles are drawn in. The
three-space margin is what visually separates the label column from the value column. Custom-type
rows are excluded. A variable with an empty `m_Label` falls back to its `m_Name`.

**`CTwBar_ComputeValuesWidth()`** walks the same rows, renders each atom with
`CTwVarAtom_ValueToString()`, and returns the widest value plus a two-space margin.

```c
/* CTwBar_ComputeValuesWidth — full_width atoms are deliberately skipped */
if( Atom->m_Base.m_FullWidth )
    continue;
```

Both are only consulted when the bar asks for automatic fitting: `m_ValuesWidth == VALUES_WIDTH_FIT`
(the sentinel `-5555`, set by `valueswidth=fit`). `CTwBar_Update()` then recomputes the width, floors
it at `2 * m_CharHeight` so the increment/decrement buttons still fit, caps it against the available
width, and re-derives `m_VarX1`. Double-clicking the column separator also triggers a one-shot fit
using these two functions.

## Step 4 — where a row's widget starts

```c
static inline int CTwBar_RowWidgetX0(const CTwBar *_Bar, const CTwVar *_Var, int _Level)
{
    if( _Var->m_FullWidth )
    {
        int group_indent_px = _Bar->m_Style.geometry.group_indent_step_px;
        return _Bar->m_PosX + _Bar->m_VarX0 + _Level*group_indent_px;
    }
    return _Bar->m_PosX + _Bar->m_VarX1;
}
```

This one function is the whole of `full_width`'s layout effect: an ordinary row's widget starts at
the value column (`m_VarX1`); a `full_width` row's widget starts at the **label** column instead,
still indented by its nesting level. Every widget kind goes through it, so the parameter widens
buttons, separators, multiline text and custom widgets uniformly.

## The layout parameters

| Parameter | Stored in | Effect |
|---|---|---|
| `full_width` | `CTwVar.m_FullWidth` | Widget spans label + value width; the row draws no separate label (a button centers its caption on its rect), and the atom is excluded from value-column fitting |
| `align_right` | `CTwVar.m_AlignRight = true` | Label is right-aligned inside the label column; over-long labels keep their **end** and get a leading ellipsis |
| `align_left` | `CTwVar.m_AlignRight = false` | The default; over-long labels keep their **start** and get a trailing ellipsis |
| `valuealign` | `CTwVar.m_ValueAlign`, an `ETwTextAlign` (`TW_ALIGN_AUTO` until set) | Places a value's text left, centered or right in the value column. Unset, an enum list is centered and everything else is left-aligned (`CTwVar_ValueAlign()`). A value clipped with `..` already fills the column and does not move |

The bar parameters `labelalign` and `valuealign` copy one setting to every variable already in the
bar.

![Label alignment](images/params-label-alignment.png)

![Value alignment](images/params-value-alignment.png)

### How right alignment is achieved

Every row is drawn through a single fixed-position `DrawText()` call, so per-row alignment cannot be
expressed as a coordinate — it has to live in the string. `CTwBar_ListLabels()` therefore **left-pads
the label with spaces** until its right edge lands on the label column's boundary, which is
`label_width_limit_px - 3*space_glyph_width_px`: the same limit the left-aligned path clips against, minus the same
three-space gap `CTwBar_ComputeLabelsWidth()` adds past the longest label. Reserving that gap is what
stops a right-aligned label touching the value column.

Truncation is direction-aware, and this is the visible difference between the two modes:

```text
align_left   (default)    Very long label name th..
align_right               ..e that will not fit
```

Values are aligned the same way, in the string: `CTwBar_ListValues()` prepends the padding computed
by `TwAppendAlignPadding()` to a value that fits, so the value column keeps its single `DrawText()`
call. Buttons, custom types and multiline text are not drawn as one line of text and keep their
place.

The left-aligned path scans forward and appends dots; the right-aligned path is its mirror image —
it scans backward from the end of the label, keeps the trailing characters that fit alongside the
ellipsis, and emits the dots first. A `ClipBypass` condition (`m_DontClip`, or a `full_width`
multiline atom) skips truncation entirely for content that was already wrapped.

## Multiline text

A string atom configured with `lines=N` (N ≥ 2), and the help bar's own read-only
`TW_TYPE_HELP_ATOM`/`TW_TYPE_HELP_GRP` blocks, become multi-row widgets. State lives in
`CTwVal.m_Multiline` (`CTwMultilineVal`):

| Field | Meaning |
|---|---|
| `m_NbLines` | visible rows; 0 means an ordinary single-line widget |
| `m_FirstTextLine` | scroll offset into the wrapped lines |
| `m_NbTextLines` | cached total wrapped-line count |
| `m_WrapWidth` | help-bar only: wrap width frozen at generation time, so the rendered line count can never disagree with `m_NbLines` |
| `m_FirstTextLine0` | snapshot taken when a scrollbar drag starts |
| `m_ScrollY0`, `m_ScrollY1` | cached thumb bounds, set in `CTwBar_Update()` |
| `m_HighlightScroll`, `m_HighlightUpScroll`, `m_HighlightDnScroll` | hover state |

Wrapping is done by `SplitString()` (defined in `src/TwMgr.c`, shared with the help bar), which
honors explicit newlines and tabs and can report each emitted line's byte range in the original
string — needed because wrap-point whitespace is dropped, so ranges are not reconstructible from the
split text alone. `CTwBar_MultilineWrapText()` caches the result per (atom, text, wrap width) so a
static string is not re-wrapped every frame.

Each widget reserves a permanent gutter for its own scrollbar
(`CTwMultilineScrollbarWidth() = m_CharHeight - 4`), whether or not the bar ends up drawn, so
wrapping never depends on scrollbar visibility.

## Scrolling, folding and the bar scrollbar

- **Bar scrolling** is row-based: `m_FirstLine` selects which rows `CTwBar_BrowseHierarchy()` emits,
  and `m_ScrollY0`/`m_ScrollY1`/`m_ScrollYW`/`m_ScrollYH` describe the thumb. Dragging it sets
  `m_MouseDragScroll` with `m_FirstLine0` as the anchor.
- **Folding** is `CTwVarGroup.m_Open`, toggled by the hierarchy handle; a closed group's children are
  simply never emitted as rows.
- **Multiline scrolling** is independent and per-atom, tracked by `CTwBar.m_MultilineScrollDragVar`
  while dragging (with `m_MouseDrag` also set, so focus capture needs no special case).
- `CTwBar_Show()` scrolls a specific variable into view; `CTwBar_OpenHier()` opens the groups
  containing it; `CTwBar_LineInHier()` returns its row number.

## Popups

There is no popup widget class. An enum popup **is another `TwBar`**, flagged with
`m_IsPopupList` and held in `g_TwMgr->m_PopupBar`:

1. Clicking an enum value deletes any existing popup, then creates a bar named `~ Enum Popup ~`.
2. Its width is fitted to the widest enum label (capped), and it is positioned just below the
   clicked row using `CTwBar_RowWidgetX0()`.
3. One `TwAddButton()` per `CEnumEntry` is added, each carrying the entry's value as client data —
   which is why the entries must stay sorted.
4. `m_VarEnumLinkedToPopupList` and `m_BarLinkedToPopupList` remember what it is editing.
5. Choosing an entry runs `PopupCallback`, which writes the value back to the original atom, restores
   focus to the owning bar, deletes the popup and clears `m_PopupBar`.

Dismissal is implicit: mouse and keyboard handling in `src/TwMgr.c` check for an open popup and
delete it before processing an interaction anywhere else, so essentially any other action closes it.

Popup bars use the alternate geometry branch in `CTwBar_Update()`: `m_VarX0 = 2` and
`m_VarX1 = m_VarX2`, i.e. all width goes to labels and there is no value column.

## The RotoSlider

Dragging a numeric value with the middle button — or on the rotoslider button — starts the
RotoSlider, a circular fine-adjustment widget. Its state is `CTwBar.m_Roto` (`CRotoSlider`):
`m_Var`, `m_PreciseValue`, `m_Value0`, `m_ValueAngle0`, `m_Angle0`, `m_AngleDT`, `m_Subdiv`, and the
`CPoint` positions `m_Origin`/`m_Current`/`m_Previous`.

The entry points are `CTwBar_RotoSliderOnLButtonDown()` / `OnMButtonDown()` / `OnMouseMove()` /
`OnLButtonUp()` / `OnMButtonUp()`, with `CTwBar_DrawRotoSlider()` doing the rendering and
`CTwBar_GetRotoSliderValue()` / `SetRotoSliderValue()` / `GetRotoSliderSteppedValue()` converting
between angle and value. While it is active the cursor is hidden via `TW_CURSOR_HIDDEN`.

![RotoSlider anatomy](images/rotoslider-anatomy.png)

Presentation detail is in [[Widget-Gallery-and-RotoSlider]].

## Adding a layout feature

The touch points, in the order a change usually flows through them:

1. **Storage** — a field on `CTwVar` (all variables) or in `CTwVal` (type-specific).
2. **Parameter** — an id in `EVarAttribs`, a string in `CTwVar_HasCommonAttrib()`, cases in
   `CTwVar_SetCommonAttrib()` and `CTwVar_GetCommonAttrib()`.
3. **Row generation** — `CTwBar_BrowseHierarchy()` if it changes how many rows a variable occupies.
4. **Fitting** — `CTwBar_ComputeLabelsWidth()` / `CTwBar_ComputeValuesWidth()` if it changes measured
   width.
5. **Geometry** — `CTwBar_Update()` for column or row metrics, `CTwBar_RowWidgetX0()` for where the
   widget starts.
6. **Text** — `CTwBar_ListLabels()` / `CTwBar_ListValues()`.
7. **Drawing and hit-testing** — `CTwBar_Draw()` and the mouse handlers.

The `align_right`/`align_left` change is a worked example of exactly this path — see
[[Extending-AntTweakBar]].

---

*Written against commit `8aaa5f3`. Function and type names are the stable anchor.*
