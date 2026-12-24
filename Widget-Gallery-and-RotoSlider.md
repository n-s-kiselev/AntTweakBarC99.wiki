# Widget Gallery and RotoSlider

**Purpose:** what each variable type looks like on screen, the definition string that produces it,
and how the RotoSlider — this fork's most visibly reworked widget — is used.

Related: [[API-Reference-Types-and-Custom-Types]] · [[Variable-Parameters-Reference]] ·
[[Widgets-and-Layout]]

## How a type becomes a widget

You never choose a widget directly. You bind a variable with a `TwType`, and the library picks the
representation: numbers get a value field with `-`/`+` buttons and the RotoSlider, booleans get
checkboxes, colours get a swatch with per-channel rows, quaternions get a rotation ball. Parameters
then adjust the details — `min`/`max` bound a number, `lines` turns a string into a text box,
`full_width` lets a widget span both columns.

Every row is laid out as a **label column** and a **value column**; see [[Widgets-and-Layout]].

## Booleans

![Checkbox](images/widget-bool-checkbox.png)

```c
int wireframe = 0;                    /* TW_TYPE_BOOL32 needs 4-byte storage */
TwAddVarRW(bar, "Wireframe", TW_TYPE_BOOL32, &wireframe, " key=w ");
TwAddVarRW(bar, "Shadows",   TW_TYPE_BOOL32, &shadows,   " true='on' false='off' ");
```

A checkbox that toggles on click or via its shortcut key. The displayed text defaults to `1`/`0` and
can be replaced with the `true` and `false` parameters.

## Numbers

![Numbers](images/widget-numeric-slider.png)

```c
TwAddVarRW(bar, "Count", TW_TYPE_INT32, &count, " min=1 max=100 step=1 ");
TwAddVarRW(bar, "Zoom",  TW_TYPE_FLOAT, &zoom,  " min=0.1 max=10 step=0.1 precision=2 ");
TwAddVarRW(bar, "Seed",  TW_TYPE_UINT32,&seed,  " hexa=true ");
TwAddVarRO(bar, "FPS",   TW_TYPE_FLOAT, &fps,   " precision=1 ");
```

A number is a value field: click it to type a value, or hover the row for its `-` and `+` buttons,
which step the value by `step`, and its RotoSlider button (below). `min` and `max` bound the value,
and a value at a bound is shown in another colour. `precision` controls displayed decimals, `hexa`
shows integers in hex, and a read-only row (`TwAddVarRO`, or `readonly=true`) displays without
allowing edits.

## Colours

![Colour picker](images/widget-color-picker.png)

```c
float tint[4] = { 1, 0.5f, 0.2f, 1 };
TwAddVarRW(bar, "Tint",  TW_TYPE_COLOR4F, tint,   " colormode=hls coloralpha=true ");
TwAddVarRW(bar, "Sky",   TW_TYPE_COLOR3F, sky,    NULL);
TwAddVarRW(bar, "Fog",   TW_TYPE_COLOR32, &fog32, " colororder=argb ");
```

Colour variables show a swatch and expand into per-channel rows (Red, Green, Blue or Hue,
Lightness, Saturation, and Alpha). `colormode` switches between RGB and HLS editing, `coloralpha`
shows the alpha channel, and `colororder` sets the byte order of a packed `TW_TYPE_COLOR32`. For
picking a colour by eye, see the [colour picker](#colour-picker) below.

## Colour picker

![Colour pickers without and with alpha](images/widget-colorpicker.png)

Above: `Leaf`, a picker without alpha, and `Tint`, one with `coloralpha=true` over a checker board.

```c
float tint[4] = { 1, 0.5f, 0.2f, 1 };   /* r, g, b, a, each 0..1 */
TwAddVarRW(bar, "Tint", TW_TYPE_COLORPICKER, tint, " coloralpha=true ");
```

`TW_TYPE_COLORPICKER` is a picker in the manner of GLV's colour picker, eight full-width rows
high:

| Row | What |
|---|---|
| 1 | The label, a swatch of the colour and its 0–255 values, `r,g,b` or `r,g,b,a` |
| 2 | The hue strip, red through yellow, green, cyan, blue and magenta back to red |
| 3–6 | The saturation × value square: saturation grows to the right, value downwards falls to black (rows 3–7 without alpha) |
| 7 | With `coloralpha=true`, the alpha strip over a checker board |
| 8 | `Hex` and the colour's code, `#RRGGBB` or `#RRGGBBAA` with alpha |

A click on the hue strip, the square or the alpha strip sets the colour there, and the knob then
follows the mouse wherever it goes, clamped to its part. A click on the code opens it for editing,
with the code selected: type or paste a code (`#` optional, any case; `RGB`, `RRGGBB` or
`RRGGBBAA`) and press Enter. A code that does not parse changes nothing; Esc cancels.

The variable is always four floats. Without `coloralpha` the fourth is neither read nor written.
The picker keeps its own hue, so a colour taken to grey or black and back keeps the hue it had.
A read-only picker shows the colour, and its code can still be selected and copied.
Parameters: [[Variable-Parameters-Reference#colour-picker-variables]].

## Rotations

![Rotation ball](images/widget-quaternion-ball.png)

```c
float rotation[4] = { 0, 0, 0, 1 };   /* {qx, qy, qz, qs} */
TwAddVarRW(bar, "Rotation", TW_TYPE_QUAT4F, rotation, " axisz=-z showval=true ");
```

A trackball you drag to orient. Use `axisx`/`axisy`/`axisz` to match your coordinate convention,
`showval` to display the numeric components, and `arrow`/`arrowcolor` to draw a reference direction
inside the ball.

## Directions

![Direction arrow](images/widget-direction-arrow.png)

```c
float lightDir[3] = { 0, -1, 0 };
TwAddVarRW(bar, "Light dir", TW_TYPE_DIR3F, lightDir, " axisz=-z ");
```

A draggable arrow for a unit direction vector — typically a light or camera direction.

## XY plots

![XY plot](images/widget-plotxy.png)

```c
float xs[N], ys[N];                       /* filled and updated by the application */
TwPlotXY path = { xs, ys, N };
TwAddVarRO(bar, "Path", TW_TYPE_PLOTXY, &path, " lines=10 plotcolor='255 200 80' ");
```

A plot of the points `(xs[i], ys[i])`, each joined to the next by a straight line in array order.
The points need not be sorted by x: a function's samples, a closed figure or a trajectory all work.
A point whose x or y is not finite (NaN, infinity) breaks the line there. The arrays stay owned by
the application and are read every time the bar is drawn, so the plot follows changing data live.

The widget spans the full row width over `lines` rows (at least 8):

- a **header row** with the label and, while the mouse is over the plot, the x and y of the point
  nearest to it, marked with a dot;
- the **framed plot**: a grid at 1, 2 or 5 times a power of ten, axis numbers, the zero lines, and
  the line through the points;
- per axis, three **buttons**: `L`/`U` at each end lock or unlock that bound, and `A` half way
  between them returns the axis to autoscale. The x buttons sit under the plot, the y buttons left
  of it.

With the mouse:

| Action | Effect |
|---|---|
| Drag inside the plot | Pans both axes; an axis with a locked bound does not move |
| Wheel inside the plot | Zooms both axes around the mouse |
| Wheel over the x numbers (bottom band) or the y numbers (left band) | Zooms that axis only |
| `A` | Autoscales that axis again |
| `L` / `U` | Locks or unlocks that bound |

Neither the drag nor the wheel scrolls the bar while the mouse is over a plot.

**Autoscale.** An axis in autoscale follows the data on every frame, from exactly the lowest to the
highest coordinate, with no margin (a flat range gets ±0.5). Each axis fits the part of the line the
other axis lets through: y fits the part within the x range shown; x fits the part within the
y range shown when y has been panned or zoomed, and otherwise only within y's locked bounds and
`yrange` limits. `xrange`/`yrange` limit autoscale; they do not fix the range.

**Locks.** A locked bound (`L`) stays where it is through panning, zooming and autoscale: the wheel
zooms around it, an axis locked at both ends does not zoom, and an axis with a locked bound does not
pan. Toggling a lock never moves the view: an axis in autoscale that the toggle would move leaves
autoscale instead, and its `A` turns bright; press it to refit. Panning or zooming an axis also
leaves autoscale. A faded `A` means the axis is already in autoscale.

Parameters: `lines`, `xrange`, `yrange`, `plotcolor` — see
[[Variable-Parameters-Reference#xy-plot-variables]].

## Enumerations

![Enum popup](images/widget-enum-popup.png)

```c
TwType shadeType = TwDefineEnumFromString("ShadeMode", "Flat,Smooth,Wireframe");
TwAddVarRW(bar, "Shading", shadeType, &shading, " keyincr=s ");
```

A drop-down: clicking the value opens a popup list of the entries. Entries appear in ascending value
order regardless of declaration order, and the popup closes as soon as you interact anywhere else.
The bound variable must be a 32-bit integer.

## Buttons and separators

![Button and separator](images/widget-button-separator.png)

```c
static void TW_CALL ResetCB(void *clientData) { ResetScene((Scene *)clientData); }

TwAddButton   (bar, "Reset", ResetCB, &scene, " label='Reset scene' key=r ");
TwAddSeparator(bar, "sep1", NULL);
TwAddButton   (bar, "info", NULL, NULL, " label='Drag a value to edit it.' ");
```

A button is a clickable row. A button with a `NULL` callback is a static label — the usual way to put
explanatory text in a bar. A separator draws a horizontal rule. Both pair well with
`full_width=true`.

## Text

![Edit in place](images/widget-string-editinplace.png)

```c
char  name[64] = "unnamed";
char *title    = strdup("hello");

TwAddVarRW(bar, "Name",  TW_TYPE_CSSTRING(sizeof(name)), name,   NULL);
TwAddVarRW(bar, "Title", TW_TYPE_CDSTRING,               &title, NULL);
```

Click to edit in place, with selection, caret movement and clipboard support. Copy/paste reaches the
desktop clipboard only if the application installed `TwSetClipboardCallback()`; otherwise it works
within the GUI only.

![Multiline text](images/widget-multiline-text.png)

```c
TwAddVarRW(bar, "Notes", TW_TYPE_CDSTRING, &notes, " lines=6 full_width=true ");
```

`lines=N` (N ≥ 2) turns a string into a wrapped, scrollable text box with its own scrollbar.

## Groups and structures

![Nested groups](images/widget-group-nesting.png)

```c
TwAddVarRW(bar, "BgTop",    TW_TYPE_COLOR3F, top,    " group='Background' ");
TwAddVarRW(bar, "BgBottom", TW_TYPE_COLOR3F, bottom, " group='Background' ");
TwDefine(" Settings/Background group='Scene' opened=false ");
```

The `group` parameter creates a foldable group; applying `group` to a group nests it. `opened`
controls the fold state.

![Struct summary](images/widget-struct-summary.png)

```c
TwStructMember pointMembers[] = {
    { "X", TW_TYPE_FLOAT, offsetof(Point, x), " step=0.1 " },
    { "Y", TW_TYPE_FLOAT, offsetof(Point, y), " step=0.1 " },
    { "Z", TW_TYPE_FLOAT, offsetof(Point, z), " step=0.1 " }
};
TwType pointType = TwDefineStruct("Point", pointMembers, 3, sizeof(Point), PointSummary, NULL);
TwAddVarRW(bar, "Light", pointType, &light, " group='Scene' ");
```

A struct variable is a group with one row per member; folded, it shows the string your summary
callback produced. See [[API-Reference-Types-and-Custom-Types]].

## The help bar

![Help bar](images/widget-help-bar.png)

The `help` texts of every bar and variable are listed in a separate, automatically managed bar,
grouped by bar, next to each variable's keyboard shortcuts; it also explains the RotoSlider. Hovering
a row does not show its help: the line at the bottom of its own bar shows only its shortcut keys, if
it has any. It is an ordinary bar internally — but
`TwDeleteBar()` refuses to delete it.

```c
TwAddVarRW(bar, "Zoom", TW_TYPE_FLOAT, &zoom, " help='Camera distance from the target.' ");
TwDefine(" GLOBAL help='Use this bar to tweak the renderer.' ");
```

## The RotoSlider

![RotoSlider anatomy](images/rotoslider-anatomy.png)

The RotoSlider is a circular control for adjusting any numeric value quickly and precisely. It is
not something you add — every numeric variable has one.

**How to use it**, in the library's own words from the help bar:

> To modify a numerical value, click on its label or on its roto `[.]` button, then move the mouse
> outside of the circle while keeping the mouse button pressed, and turn around the circle to
> increase or decrease the numerical value. The yellow tick marks the min bound, the two violet ticks
> the max bound. Moving the mouse far from the circle allows precise increase or decrease, while
> moving near the circle allows fast increase or decrease.

The middle mouse button starts it directly on a value.

![RotoSlider interaction](images/rotoslider-interaction.png)

**Distance controls sensitivity**, which is the key idea: near the circle one turn covers a lot of
range; far from it the same turn covers very little, so you can land on an exact value without
releasing the button. The pointer is hidden for the duration of the drag and restored on release.

**What this fork changed.** The drag feedback is drawn in a minimal style, back to front:

- a white ring at alpha 0.6;
- a progress arc on the ring, from the angle where the drag engaged to the current angle. It is
  yellow while the value is below its starting value (moving towards min) and violet while above
  it (towards max), with round ends. It tracks direction past 180° — the original lost track of
  which way you were turning once the arc passed half a revolution. After a full turn it fills the
  ring;
- radial ticks across the ring where the value would reach its bounds: one yellow tick for min,
  two violet ticks for max, the bound itself exactly between them. They are shown only when the
  whole range fits in one turn; a range one step short of a turn puts the yellow tick between the
  violet ones;
- a line from the centre to a round handle that replaces the hidden pointer, and a centre dot,
  all in the ring's white at alpha 0.6. The handle is a solid disc sized like the F and U
  title-bar buttons.

A later refactor made the whole widget **scale with the active font**. Its artwork was authored for
the normal 14 px font and used to stay that size at every font setting; the ring, arc, ticks, handle
and the activation radius used for hit testing are now derived from the font height. See [[Style-and-Theming]].

**Tuning it** — the numeric parameters `min`, `max` and `step` govern the RotoSlider too:

```c
TwAddVarRW(bar, "Angle", TW_TYPE_FLOAT, &angle, " min=-180 max=180 step=0.5 ");
```

`step` is the quantum each subdivision advances, and `min`/`max` are drawn as the bound ticks. A
variable with no bounds rotates freely.

`rotosteps` sets how many steps one turn covers. By default it is 256, or three times the range when
the range is shorter than 85 steps. More steps per turn cover a long range faster, fewer make it
easier to land on an exact value near the circle:

```c
TwAddVarRW(bar, "Ambient", TW_TYPE_FLOAT, &ambient, " min=0 max=1 step=0.001 rotosteps=1000 ");
```

---

*Written against commit `8aaa5f3`. Function and type names are the stable anchor.*
