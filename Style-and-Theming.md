# Style and Theming

**Purpose:** the per-bar visual style context — what `TwStyle`/`TwStyleGeometry` hold, when they are
resolved, why colours are *not* part of them, and what a future public theme API is expected to look
like.

**Source covered:** `src/TwBar.h` (`TwStyleGeometry`, `TwStyle`, `TwStyle_Init`), `src/TwBar.c`
(`CTwBar_Create`, `CTwBar_UpdateColors`, `CTwBar_DrawRotoSlider`), `src/TwMgr.c`
(`CTwMgr_SetFont`).

> [!IMPORTANT]
> Everything on this page is **internal**. There is no public theme or style API today — no
> `TwStyle*` symbol appears in `include/AntTweakBar.h`. Applications still control appearance
> through the `color`, `alpha`, `text`, `fontsize` and `fontscaling` parameters described in
> [[Bar-Parameters-Reference]].

## Why a style context exists

Visual metrics used to be font-derived expressions written inline wherever they were needed —
`max(font_height-6, 4)` for group indentation appeared in hierarchy building, label construction,
drawing, separators, popup sizing and hit testing. Changing one meant finding every copy, and a
missed copy moved pixels without moving the matching hit target.

`TwStyleGeometry` collects those resolved values in one place, so each formula exists once and every
consumer reads the same number. It is the groundwork for a future theme API: a theme change would
invalidate one small context rather than requiring a search for scattered literals.

## `TwStyle` and `TwStyleGeometry`

```c
typedef struct TwStyleGeometry { int group_indent_step_px; /* ... */ } TwStyleGeometry;

typedef struct TwStyle {
    TwStyleGeometry geometry;
} TwStyle;
```

`TwStyle` currently wraps nothing but the geometry — the extra level of nesting exists so colours or
typography can join later without changing every consumer.

| Where | Detail |
|---|---|
| Stored as | `CTwBar.m_Style` — one resolved copy per bar |
| Resolved by | `TwStyle_Init(TwStyle *, const CTexFont *)`, a **`static inline` in `src/TwBar.h`**, not a function in a `.c` file |
| Resolved when | Bar creation (`CTwBar_Create`) and font change (`CTwMgr_SetFont`, once per bar) |
| Not resolved | Per frame, or during `CTwBar_Update` — it depends only on the font |

Every field is an `int` in **screen pixels**, following the project's `_px` suffix convention (see
[[Naming-Conventions-and-C99-Patterns]]).

## The resolved fields

With `h` = the active font's `m_CharHeight`:

| Field | Default | Used for |
|---|---|---|
| `group_indent_step_px` | `max(h-6, 4)` | Indentation per nesting level |
| `label_origin_after_indent_px` | `6` | Gap between the indent and the label text |
| `content_left_inset_px` | `h + 1` | Left edge of the content area |
| `content_right_inset_px` | `h + 3` | Right edge of the content area |
| `content_top_inset_px` | `h + 9` | Clearance below the title bar |
| `content_bottom_inset_px` | `h + 3` | Clearance above the bottom edge |
| `title_height_px` | `h + 2` | Title background, separator and header highlight |
| `roto_activation_radius_px` | `(24h+7)/14` | Radius outside which a RotoSlider drag engages |
| `roto_ring_radius_px` | `5*IncrBtnWidth(h)/2` (25 at 14 px) | Middle of the ring: 2.5 widths of the `+`/`-` value buttons |
| `roto_ring_width_px` | `max((2h+7)/14, 2)` | Ring and progress arc |
| `roto_tick_overhang_px` | `max((5h+7)/14, 1)` | Bound tick length = ring width + 2× this |
| `roto_max_tick_gap_px` | `max((6h+7)/14, 2)` | Distance between the two max ticks |
| `roto_tick_width_px` | `max((2h+7)/14, 1)` | Bound tick stroke |
| `roto_cursor_line_width_px` | `roto_tick_width_px` | Line from the centre to the handle |
| `roto_cursor_line_gap_px` | `(4h+7)/14` | The line stops this far before the handle |
| `roto_handle_diameter_px` | `2*((max(h-6,6)+2)/2)` (10 at 14 px) | Handle at the hidden cursor, the size of a title-bar button |
| `roto_center_dot_diameter_px` | `max((4h+7)/14, 2)` | Centre dot |

The RotoSlider's colours are `TW_ROTO_*` constants next to `CTwBar_DrawRotoSlider()` in
`src/TwBar.c`: white ring at alpha 0.6, yellow `#E8C340` for the min bound, light violet `#B07CFF`
for the max bound, and the same white at alpha 0.6 for the cursor line, the handle and the centre
dot. There is no backdrop disc: the widget is drawn straight over the bar and the scene.

## Font-scaled RotoSlider

The `/14` divisors are not arbitrary: the RotoSlider artwork was authored against the **normal 14 px
font**, and the original code used those pixel constants directly. Resolving them through the style
context means:

- at 14 px the sizes are the ones the artwork was drawn for, and
- at the small, large and `fontscaling`-scaled fonts the whole widget — ring, arc, ticks, handle
  *and the activation radius used for hit testing* — scales with the text instead of staying at
  its 14 px size.

> [!NOTE]
> This is the one visible behaviour change of the style migration. Every other field reproduces its
> previous expression exactly. Drawing and hit testing read the same fields, so the interactive
> region and the artwork cannot drift apart.

`CTwBar_DrawRotoSlider()` takes a local `const TwStyleGeometry *style = &_Bar->m_Style.geometry;`
and uses it for every dimension; the pointer-motion path compares the drag radius against
`m_Style.geometry.roto_activation_radius_px`.

The older `CTwBar.m_RotoMinRadius` member is now **dead** — it is seeded from the style at bar
creation and never read again.

## Colours are deliberately not here

There is **no `TwStyleColors`**. Colours remain the ~45 `color32 m_Col*` members on `CTwBar`,
resolved by `CTwBar_UpdateColors()` from the bar's `m_Color` tint and `m_DarkText` mode.

This was an explicit decision rather than an omission: `CTwBar_UpdateColors()` already centralises
those values in one function, so copying them into a second structure would create two places to
keep in sync — and the HLS offsets, alpha formulas and dark/light alternatives would have to be
reproduced exactly to avoid visual drift. The refactoring review records the duplication as rejected
for that reason, and leaves colour ownership to whenever a real theme API is built.

A handful of decorative ARGB literals still live inline in the drawing code (title sheen, border,
button shadow, scrollbar tint, minimum focus alpha). They are known and catalogued; routing them
through named palette defaults is deferred to the same future work.

## Adding a style field

1. Add the field to `TwStyleGeometry` in `src/TwBar.h`, with the `_px` suffix if it is a pixel value.
2. Resolve it in `TwStyle_Init()` using the **exact** expression the call sites currently use,
   including integer rounding and operator grouping — the goal is a byte-identical result.
3. Replace every call site with a read of the field. Search for the literal expression, not just the
   number: the same constant often appears with different meanings.
4. Make sure drawing **and** hit testing both read it. A metric used by only one of the two is how
   artwork and interactive regions drift apart.
5. If the value must react to something other than the font, note that `TwStyle_Init()` is called
   only at bar creation and font change — a new trigger needs a new call site.

Related recipes are in [[Extending-AntTweakBar]].

## Planned public theme API

> [!WARNING]
> **Not implemented.** The contract below was specified as a design stage and deliberately kept out
> of `include/AntTweakBar.h`, because it needs a compatibility review and a full visual capture
> matrix first. Nothing here is callable today.

The design that the internal context is built toward:

- **Ownership** — the manager owns the default theme and its lifetime; a bar stores either a resolved
  copy or an explicitly owned override, never a borrowed pointer into caller memory.
- **Precedence** — fixed: library defaults, then manager theme, then a bar-specific override.
  Runtime state (bar position, value width, scroll offset, hover state, client colours) stays
  outside the theme.
- **Units** — geometry fields are integer screen pixels *after* font resolution. Font-relative
  defaults resolve once when the font or theme changes; theme authors supply no hidden scale factors.
- **Invalidation** — applying a theme invalidates affected bars once, rebuilds derived layout and
  text objects on the next update, and allocates nothing during drawing.
- **Surface** — an opaque theme handle plus create/copy, set/get and apply operations. Neither
  `TwStyleGeometry` nor the internal row model would be exposed, so the layout can keep changing.
- **Acceptance** — defaults must reproduce current captures exactly, across normal/help/popup bars,
  all three fonts, 1× and 2× scaling, light and dark text, and hit testing.

## Where to go next

- [[Widgets-and-Layout]] — how the style feeds column geometry and row layout
- [[Core-Data-Structures]] — `m_Style` and `m_Layout` in the `CTwBar` field tour
- [[Rendering-and-Text]] — the drawing paths that consume these metrics
- [[Bar-Parameters-Reference]] — the appearance controls that *are* public today

---

*Written against commit `8aaa5f3`. Function and type names are the stable anchor.*
