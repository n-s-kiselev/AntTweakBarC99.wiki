# Bar Parameters Reference

**Purpose:** the complete vocabulary of parameters that apply to a **bar**, plus the `GLOBAL`
parameters that apply to the whole library.

Related: [[Variable-Parameters-Reference]] · [[API-Reference-Bars-and-Variables]]

## Syntax

```c
TwDefine(" BarName  size='240 400'  alpha=180  iconified=false ");
TwDefine(" GLOBAL   fontsize=3 ");
```

- The target is the bar's name, or the literal `GLOBAL` for library-wide settings.
- Quote names containing spaces: `` TwDefine(" `My Bar` position='10 10' ") ``.
- Multi-component values are quoted and space-separated: `size='240 400'`, `color='128 64 64'`.
- Parameter names are case-insensitive; booleans accept `true`/`false` and `1`/`0`.
- The typed equivalent is `TwSetParam(bar, NULL, "size", TW_PARAM_INT32, 2, values)` — passing
  `NULL` for the bar targets `GLOBAL`.

![Bar anatomy](images/bar-anatomy.png)

## Appearance

| Parameter | Value | Meaning |
|---|---|---|
| `label` | text | Title shown in the bar's title bar. Defaults to the bar's name |
| `help` | text | Text listed under the bar's name in the help bar |
| `color` | `r g b` (0–255) | Background color |
| `alpha` | 0–255 | Background opacity; 0 is fully transparent |
| `text` | `dark` \| `light` | Text/contrast scheme to use against the background color |

```c
TwDefine(" Settings color='40 60 90' alpha=200 text=light ");
```

![Bar colors](images/bar-colors-alpha.png)

## Geometry

| Parameter | Value | Meaning |
|---|---|---|
| `position` | `x y` in pixels | Top-left corner, relative to the window's top-left |
| `size` | `width height` in pixels | Bar size |
| `valueswidth` | pixels, or `fit` | Width of the value column; `fit` auto-sizes it to the content |
| `refresh` | seconds | How often the bar re-reads its variables (e.g. `0.5`) |
| `resizable` | bool | Allow the user to resize the bar by its corner |
| `movable` | bool | Allow the user to drag the bar by its title with the left button, or by any point inside it with the middle button |
| `contained` | bool | Keep the bar inside the window bounds |
| `labelalign` | `left` \| `right` | Sets `align_right` on every variable already in the bar (groups keep their labels on the left). Reads back the last value set; default `left` |
| `valuealign` | `default` \| `left` \| `center` \| `right` | Sets `valuealign` on every variable already in the bar, struct members and group summaries included; `default` restores each type's default. Reads back the last value set; default `default` |
| `snap` | bool | Snap the bar to the window's edges and to other bars while it is dragged or resized by a corner, when `GLOBAL snapdistance` is above 0. Default `true`; also toggled by the title's **U** button |

![Position and size](images/bar-position-size.png)

```c
TwDefine(" Settings position='20 20' size='240 400' valueswidth=fit refresh=0.5 ");
```

> [!NOTE]
> `valueswidth=fit` re-measures the widest rendered value each time the bar updates. Variables
> marked `full_width` are excluded from that measurement — see [[Widgets-and-Layout]].

## Visibility and iconification

| Parameter | Value | Meaning |
|---|---|---|
| `visible` | bool | Show or hide the bar entirely |
| `iconified` | bool | Collapse the bar to an icon |
| `iconifiable` | bool | Whether the user may iconify it |

![Iconified bar](images/bar-iconified.png)

## Stacking

| Parameter | Value | Meaning |
|---|---|---|
| `alwaystop` | bool | Keep this bar above all others |
| `alwaysbottom` | bool | Keep this bar below all others |

## Parameters that are global despite being set on a bar

These are accepted on a bar target but are forwarded to the manager, so they affect **every** bar.
Setting them via `GLOBAL` is clearer.

`fontsize`, `fontstyle`, `fontresizable`, `iconpos`, `iconalign`, `iconmargin`, `colorscheme`

## `GLOBAL` parameters

| Parameter | Value | Meaning |
|---|---|---|
| `fontsize` | `1` \| `2` \| `3` | Small, normal or large font. Resizes existing bars |
| `fontstyle` | `default` \| `fixed` | Proportional or fixed-width font |
| `fontresizable` | bool | Whether the user may change the font size from the UI |
| `fontscaling` | number > 0 | Scale factor applied when the fonts are generated — **before `TwInit()` only**, see below |
| `colorscheme` | `0` \| `1` | `0` selects the legacy color scheme, `1` the current one |
| `contained` | bool | Default `contained` for bars |
| `buttonalign` | `left` \| `center` \| `right` | Alignment of button labels |
| `overlap` | bool | Allow bars to overlap the window content area |
| `snapdistance` | pixels ≥ 0 | While a bar is dragged or resized by a corner, an edge of the bar within this distance of a window edge (inside or outside) or of another bar's edge is pulled flush to it; corners follow from both axes. `0` (default) disables snapping |
| `iconpos` | `bottomleft`/`bl`, `bottomright`/`br`, `topleft`/`tl`, `topright`/`tr`, and the `lb`/`rb`/`lt`/`rt` spellings | Where iconified bars are parked |
| `iconalign` | `vertical`/`vert` \| `horizontal`/`horiz` | How iconified bars stack |
| `iconmargin` | `x y` in pixels | Margin around the icon area |
| `help` | text | Text shown in the help bar's header |

```c
TwDefine(" GLOBAL fontsize=3 buttonalign=center iconpos=topright ");
```

### `fontscaling` — the HiDPI parameter

```c
TwDefine(" GLOBAL fontscaling=2 ");   /* must come BEFORE TwInit() */
TwInit(TW_OPENGL_CORE, NULL);
```

> [!WARNING]
> `fontscaling` is special-cased at the very top of `TwDefine()` and is honored **only while the
> library is uninitialized**. After `TwInit()` has run it is not a recognized parameter at all — the
> call fails rather than silently doing nothing. Scaling is applied when the font atlases are
> generated, which happens inside `TwInit()`.

The usual HiDPI recipe is to read the display's content scale from the toolkit and pass it through:

```c
float sx, sy;
glfwGetWindowContentScale(window, &sx, &sy);
if( sx > 1.0f ) {
    char def[64];
    snprintf(def, sizeof(def), "GLOBAL fontscaling=%g", (double)sx);
    TwDefine(def);
}
TwInit(TW_OPENGL_CORE, NULL);
```

Font scaling only affects text size. The framebuffer-pixel sizing of the bars themselves comes from
`TwWindowSize()` — see [[API-Reference-Management-and-Events]].

### `snapdistance` — edge snapping

```c
TwDefine(" GLOBAL snapdistance=12 ");   /* snap within 12 px of an edge */
TwDefine(" Settings snap=false ");      /* except this bar */
```

Snapping applies while the user drags a bar, and while they resize it by a corner: then only the
edges being pulled snap, and never below the bar's minimum size. `position=`, `size=` and
resizing the window leave bars alone. A snapped bar comes off the edge once the pointer has moved
more than `snapdistance` pixels past it.

Besides the window's edges, a bar snaps to the other visible, expanded bars of the same window
(minimized bars and popup lists do not count):

- **flush** — its left edge against another bar's right edge, its top against a bottom, and so
  on, when the two bars overlap along the other axis, give or take `snapdistance`;
- **lined up** — its left edge with another bar's left edge, its top with a top, and so on, only
  when along the other axis the two bars already touch, give or take `snapdistance`. A bar placed
  beside another therefore lines up corner to corner only if their tops were already within
  `snapdistance`; otherwise it just sits flush against it.

The bars touch with no gap. Snapping is a magnet only: once released, every bar moves on its own
again. While `snapdistance` is above 0, every movable bar shows an **S**
button next to the **F** button in its title: a bright S means snapping is on for that bar, a faded
S that it is off; clicking it toggles the bar's `snap` parameter. The flag only decides whether that
bar snaps when it is moved or resized; other bars snap to it either way.

## Complete bar parameter index

| Parameter | Value | Scope |
|---|---|---|
| `alpha` | 0–255 | bar |
| `alwaysbottom` | bool | bar |
| `alwaystop` | bool | bar |
| `buttonalign` | `left` \| `center` \| `right` | global |
| `color` | `r g b` | bar |
| `colorscheme` | `0` \| `1` | global |
| `contained` | bool | bar / global |
| `fontresizable` | bool | global |
| `fontscaling` | number > 0 | global, **pre-`TwInit()` only** |
| `fontsize` | `1` \| `2` \| `3` | global |
| `fontstyle` | `default` \| `fixed` | global |
| `help` | text | bar / global |
| `iconalign` | `vertical` \| `horizontal` | global |
| `iconifiable` | bool | bar |
| `iconified` | bool | bar |
| `iconmargin` | `x y` | global |
| `iconpos` | corner name | global |
| `label` | text | bar |
| `movable` | bool | bar |
| `overlap` | bool | global |
| `position` | `x y` | bar |
| `refresh` | seconds | bar |
| `resizable` | bool | bar |
| `size` | `width height` | bar |
| `snap` | bool | bar |
| `snapdistance` | pixels ≥ 0 | global |
| `text` | `dark` \| `light` | bar |
| `valueswidth` | pixels \| `fit` | bar |
| `visible` | bool | bar |

## Parameters removed in AntTweakBarC99

Legacy AntTweakBar accepted these spellings for backward compatibility. Each was a valueless flag
duplicating a current parameter, and none of them could be read back with `TwGetParam()`. They were
removed; using one is now a parse error ("Unknown attribute").

| Removed | Use instead |
|---|---|
| `show` | `visible=true` |
| `hide` | `visible=false` |
| `iconify` | `iconified=true` |

The variable-scope removals are listed in [[Variable-Parameters-Reference]].

---

*Written against commit `8aaa5f3`. Function and type names are the stable anchor.*
