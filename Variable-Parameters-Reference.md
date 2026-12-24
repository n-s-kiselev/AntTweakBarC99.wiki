# Variable Parameters Reference

**Purpose:** the complete vocabulary of parameters that can be applied to a variable, either in the
`def` argument of `TwAddVar*()` / `TwAddButton()` / `TwAddSeparator()` or later with `TwDefine()` /
`TwSetParam()`.

Related: [[Bar-Parameters-Reference]] · [[API-Reference-Bars-and-Variables]] ·
[[Widget-Gallery-and-RotoSlider]]

## Syntax

A definition string is a target followed by `name=value` pairs:

```c
TwDefine(" BarName/VarName  min=0 max=1 step=0.01  label='Opacity' ");
```

- The target is `` `bar`/`var` ``; in a `def` argument passed to `TwAddVar*()` the target is implied
  and **omitted** — you write only the parameters.
- Names containing spaces must be quoted with **single quotes** or back-quotes:
  `` TwDefine(" `My Bar`/`Sample count` max=500 ") ``.
- Values containing spaces need single quotes: `label='Rotation speed'`.
- Several parameters may appear in one call, separated by whitespace.
- Parameter names are case-insensitive; boolean values accept `true`/`false` and `1`/`0`.
- A variable name cannot contain a back-quote (`` ` ``).

```c
/* equivalent ways to say the same thing */
TwAddVarRW(bar, "Count", TW_TYPE_INT32, &count, " min=1 max=100 label='Sample count' ");

TwAddVarRW(bar, "Count", TW_TYPE_INT32, &count, NULL);
TwDefine(" Settings/Count min=1 max=100 label='Sample count' ");

TwSetParam(bar, "Count", "min",   TW_PARAM_INT32,   1, &(int){ 1 });
TwSetParam(bar, "Count", "label", TW_PARAM_CSTRING, 1, "Sample count");
```

## Parameters common to every variable

Applicable to atoms, groups and struct variables alike.

| Parameter | Value | Meaning |
|---|---|---|
| `label` | text | Display text for the row. Defaults to the variable's name |
| `help` | text | Text listed under the variable in the help bar |
| `group` | group name | Puts the variable inside a (possibly new) group |
| `visible` | bool | Show or hide the row |
| `readonly` | bool | Prevent editing; the value is still displayed |
| `order` | `ogl` \| `dx` | Legacy alias of `colororder` on color variables (`ogl` = `rgba`, `dx` = `argb`); rejected on any other variable |
| `full_width` | bool | Widget spans the label **and** value columns, with no separate label; a button shows its caption centered on it |
| `align_right` | bool | Right-align the label within the label column |
| `align_left` | bool | Left-align the label (the default) |
| `valuealign` | `default` \| `left` \| `center` \| `right` | Position of the value's text in the value column. `default`: `center` for enum lists, `left` for everything else |

### Layout parameters in detail

![Label alignment](images/params-label-alignment.png)

`align_left` and `align_right` are two spellings of **one** stored setting, so they are mutually
exclusive by construction: `align_left=true` is exactly `align_right=false`. Left alignment is the
default.

Truncation of an over-long label follows the alignment — a left-aligned label keeps its beginning
and gets a trailing ellipsis, a right-aligned one keeps its end and gets a leading ellipsis:

```text
align_left    Very long label nam..
align_right   ..e that will not fit
```

`valuealign` does for the value column what `align_right` does for labels. A value that does not
fit is always clipped on the right with a trailing ellipsis, whatever its alignment, so only values
that fit move. An enum list's drop-down entries follow the list's own `valuealign`, so by default
they are centered too. Values that are not one line of text (buttons, custom types, multiline text)
ignore it; buttons have their own bar parameter, `buttonalign`. While a row is hovered, its
`+`/`-`, `[o]` or list buttons take room on the right, and centered or right-aligned text moves
left to make space.

The bar parameters `labelalign` and `valuealign` set the same values on every variable already in
the bar in one call; variables added later keep their own defaults.

```text
valuealign=left     |0.50          |
valuealign=center   |     0.50     |
valuealign=right    |          0.50|
```

![Value alignment](images/params-value-alignment.png)

![full_width](images/params-full-width.png)

`full_width` gives the whole label+value width to the widget itself. It suits buttons, separators
and wrapped multiline text. A `full_width` variable is excluded from the automatic value-column
fitting, so a bar containing only such variables gives all its width to them.

```c
TwAddVarRW(bar, "Notes", TW_TYPE_CDSTRING, &notes, " lines=6 full_width=true ");
TwAddVarRW(bar, "Red",   TW_TYPE_FLOAT,    &r,     " align_right=true min=0 max=1 step=0.01 ");
```

## Numeric variables

For `TW_TYPE_CHAR`, the signed/unsigned integer types, `TW_TYPE_FLOAT` and `TW_TYPE_DOUBLE`.

| Parameter | Value | Meaning |
|---|---|---|
| `min` | number | Lower bound |
| `max` | number | Upper bound |
| `step` | number | Increment per arrow click, per drag unit, and the RotoSlider quantum |
| `precision` | `-1` … `12` | Digits shown after the decimal point; `-1` restores automatic precision |
| `rotosteps` | integer ≥ 0 | RotoSlider steps per turn. `0` (default) chooses automatically: 256, or three times the range for a range shorter than 85 steps, so it fits in a third of a turn. Reads back the steps in use |
| `hexa` | bool | Display an integer in hexadecimal |

![Numeric parameters](images/params-min-max-step.png)

`min` and `max` bound the value, which is shown in another color at a bound; the row stays a
value field with `-`/`+` buttons and the RotoSlider either way. `step` also governs how fast
dragging changes the value.

```c
TwAddVarRW(bar, "Zoom",  TW_TYPE_FLOAT, &zoom,  " min=0.1 max=10 step=0.1 precision=2 ");
TwAddVarRW(bar, "Flags", TW_TYPE_UINT32,&flags, " hexa=true ");
```

## Boolean variables

| Parameter | Value | Meaning |
|---|---|---|
| `true` | text | Label shown in the "on" state (default `1`) |
| `false` | text | Label shown in the "off" state (default `0`) |

```c
TwAddVarRW(bar, "Wireframe", TW_TYPE_BOOL32, &wireframe, " true='wire' false='solid' ");
```

## String variables

For `TW_TYPE_CDSTRING` and `TW_TYPE_CSSTRING(n)`.

| Parameter | Value | Meaning |
|---|---|---|
| `lines` | integer ≥ 2 | Turn the field into a multi-line text widget of that many visible rows |

![Multiline text](images/params-multiline-lines.png)

`lines` is rejected with an "unknown type" error on any variable other than a string or an XY plot
(see [XY plot variables](#xy-plot-variables)). Each multiline widget
gets its own scrollbar, and the text wraps to the widget width. Combine with `full_width=true` for
the widest wrap area.

## Enum variables

| Parameter | Value | Meaning |
|---|---|---|
| `enum` | `'0 {Label0}, 1 {Label1}, …'` | Redefine the entries of the variable's enum type |

> [!IMPORTANT]
> `enum` only works on a variable whose type is **already a registered enum** — one returned by
> `TwDefineEnum()` or `TwDefineEnumFromString()`. It is rejected on a plain `TW_TYPE_INT32`
> variable. And because it edits the *type*, it clears and replaces that enum's entries for
> **every** variable using it.

```c
TwType modeType = TwDefineEnumFromString("Mode", "Flat,Smooth,Wireframe");
TwAddVarRW(bar, "Mode", modeType, &mode, NULL);

/* later: relabel the same enum type */
TwDefine(" Settings/Mode enum='0 {Faceted}, 1 {Smooth}, 2 {Wireframe}' ");
```

Entries are displayed in ascending value order regardless of the order written. To create an enum in
the first place, use `TwDefineEnum()` — see [[API-Reference-Types-and-Custom-Types]].

## Buttons and any variable — keyboard shortcuts

| Parameter | Value | Meaning |
|---|---|---|
| `key` | key spec | Shortcut that activates a button, or increments a value |
| `keyincr` | key spec | Shortcut that increments the value (same id as `key`) |
| `keydecr` | key spec | Shortcut that decrements the value |

A key spec is a key name with optional modifiers: `r`, `SHIFT+r`, `CTRL+ALT+F5`, `Backspace`,
`Left`, `Home`. The shortcut is shown next to the row.

```c
TwAddButton(bar, "Reset", ResetCB, NULL, " key=r ");
TwAddVarRW (bar, "Speed", TW_TYPE_FLOAT, &speed, " keyincr=+ keydecr=- step=0.5 ");
```

> [!NOTE]
> Shortcuts only fire when AntTweakBar receives the key — the application must forward it with
> `TwKeyPressed()`. Use `TwKeyTest()` to ask whether the GUI would consume a key before handling it
> yourself.

## Groups

Applies to a `group` created by the `group` parameter, and to struct variables.

| Parameter | Value | Meaning |
|---|---|---|
| `opened` | bool | Expand or fold the group |

```c
TwDefine(" Settings/Scene opened=true ");
```

Two further group parameters, `typeid` and `valptr`, exist for internal struct bookkeeping and are
not intended for application use.

## Color variables

For `TW_TYPE_COLOR32`, `TW_TYPE_COLOR3F` and `TW_TYPE_COLOR4F`.

| Parameter | Value | Meaning |
|---|---|---|
| `colormode` | `rgb` \| `hls` | Editing mode of the picker |
| `coloralpha` | bool | Show and edit the alpha channel |
| `colororder` | `rgba` \| `argb` | Byte order of a packed `TW_TYPE_COLOR32` value |

```c
TwAddVarRW(bar, "Tint", TW_TYPE_COLOR4F, tint, " colormode=hls coloralpha=true ");
```

## Color picker variables

For `TW_TYPE_COLORPICKER`.

| Parameter | Value | Meaning |
|---|---|---|
| `coloralpha` | bool | Show the alpha strip and edit alpha, the fourth float (default false) |

The picker is always eight rows high; `lines` is rejected.

```c
TwAddVarRW(bar, "Tint", TW_TYPE_COLORPICKER, tint, " coloralpha=true ");
```

## Rotation and direction variables

For `TW_TYPE_QUAT4F`, `TW_TYPE_QUAT4D`, `TW_TYPE_DIR3F` and `TW_TYPE_DIR3D`.

| Parameter | Value | Meaning |
|---|---|---|
| `axisx` | `x` \| `y` \| `z` \| `-x` \| `-y` \| `-z` \| `+x` \| `+y` \| `+z` | Which world axis the widget's X axis maps to |
| `axisy` | same | Widget Y axis mapping |
| `axisz` | same | Widget Z axis mapping |
| `showval` | bool | Show the numeric components next to the widget |
| `arrow` | `x y z` | Direction of the arrow drawn inside a rotation widget |
| `arrowcolor` | `r g b` | Color of that arrow |

Use the axis parameters to match the widget to your coordinate convention — for example a
Z-up, right-handed world:

```c
TwAddVarRW(bar, "Rotation", TW_TYPE_QUAT4F, &rot, " axisz=-z showval=true ");
```

## XY plot variables

For `TW_TYPE_PLOTXY`; see [[Widget-Gallery-and-RotoSlider#xy-plots]] for what the widget shows and
how the mouse works with it.

| Parameter | Value | Meaning |
|---|---|---|
| `lines` | integer ≥ 8 | Height of the widget in rows, the header row and the row of x buttons included (default 8) |
| `xrange`, `yrange` | `lo hi` (lo < hi) \| `auto` | Limits for that axis's autoscale, which then fits the data within them; `auto` removes the limits. Either value also returns the axis to autoscale. Reading the parameter gives the range shown now |
| `plotcolor` | `r g b` \| `a r g b` (0–255) | Color of the line and the cursor dot; by default the bar's value text color |

```c
TwAddVarRO(bar, "Orbit", TW_TYPE_PLOTXY, &orbit, " lines=12 yrange='-10 10' plotcolor='120 200 255' ");
double shown[2];
TwGetParam(bar, "Orbit", "xrange", TW_PARAM_DOUBLE, 2, shown);   /* the x range on screen */
```

`xrange`, `yrange` and `plotcolor` are rejected with an "unknown type" error on any other variable
type; `lines` also applies to strings (above).

## Complete parameter index

| Parameter | Applies to | Value |
|---|---|---|
| `align_left` | all | bool |
| `align_right` | all | bool |
| `arrow` | quaternion | `x y z` |
| `arrowcolor` | quaternion | `r g b` |
| `axisx`, `axisy`, `axisz` | quaternion, direction | `[+-]x\|y\|z` |
| `coloralpha` | color, color picker | bool |
| `colormode` | color | `rgb` \| `hls` |
| `colororder` | color | `rgba` \| `argb` |
| `enum` | integer | `'0 {A}, 1 {B}'` |
| `false` | bool | text |
| `full_width` | all | bool |
| `group` | all | group name |
| `help` | all | text |
| `hexa` | integer | bool |
| `key` | all | key spec (same as `keyincr`) |
| `keydecr` | numeric | key spec |
| `keyincr` | numeric, button | key spec |
| `label` | all | text |
| `lines` | string, XY plot | integer ≥ 2 (string), ≥ 8 (XY plot) |
| `max` | numeric | number |
| `min` | numeric | number |
| `opened` | group | bool |
| `order` | color | `ogl` \| `dx` (legacy alias of `colororder`) |
| `plotcolor` | XY plot | `r g b` \| `a r g b` |
| `precision` | float, double | `-1` … `12` |
| `readonly` | all | bool |
| `rotosteps` | numeric | integer ≥ 0 |
| `showval` | quaternion, direction | bool |
| `step` | numeric | number |
| `true` | bool | text |
| `typeid`, `valptr` | group | internal, do not use |
| `value` | all | set the value directly |
| `visible` | all | bool |
| `xrange`, `yrange` | XY plot | `lo hi` \| `auto` |

## Parameters removed in AntTweakBarC99

Legacy AntTweakBar accepted these spellings for backward compatibility. Each was a valueless flag
duplicating a current parameter, and none of them could be read back with `TwGetParam()`. They were
removed; using one is now a parse error ("Unknown attribute").

| Removed | Applies to | Use instead |
|---|---|---|
| `show` | all | `visible=true` |
| `hide` | all | `visible=false` |
| `readwrite` | all | `readonly=false` |
| `decimal` | numeric | `hexa=false` |
| `val` | integer | `enum` |
| `open` | group | `opened=true` |
| `close` | group | `opened=false` |
| `alpha` | color | `coloralpha=true` |
| `noalpha` | color | `coloralpha=false` |
| `hls` | color | `colormode=hls` |
| `rgb` | color | `colormode=rgb` |

`order=ogl` / `order=dx` was kept — see the index above. The bar-scope removals are listed in
[[Bar-Parameters-Reference]].

---

*Written against commit `8aaa5f3`. Function and type names are the stable anchor.*
