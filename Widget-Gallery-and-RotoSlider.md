# Widget Gallery and RotoSlider

**Purpose:** what each variable type looks like on screen, the definition string that produces it,
and how the RotoSlider — this fork's most visibly reworked widget — is used.

Related: [[API-Reference-Types-and-Custom-Types]] · [[Variable-Parameters-Reference]] ·
[[Widgets-and-Layout]]

## How a type becomes a widget

You never choose a widget directly. You bind a variable with a `TwType`, and the library picks the
representation: numbers get sliders, booleans get checkboxes, colours get a picker, quaternions get
a rotation ball. Parameters then adjust the details — `min`/`max` turn a numeric field into a
slider, `lines` turns a string into a text box, `full_width` lets a widget span both columns.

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

![Slider](images/widget-numeric-slider.png)

```c
TwAddVarRW(bar, "Count", TW_TYPE_INT32, &count, " min=1 max=100 step=1 ");
TwAddVarRW(bar, "Zoom",  TW_TYPE_FLOAT, &zoom,  " min=0.1 max=10 step=0.1 precision=2 ");
TwAddVarRW(bar, "Seed",  TW_TYPE_UINT32,&seed,  " hexa=true ");
TwAddVarRO(bar, "FPS",   TW_TYPE_FLOAT, &fps,   " precision=1 ");
```

With `min` and `max` the row becomes a slider; without them it is a numeric field with
increment/decrement arrows. Every numeric row also offers the RotoSlider (below). `precision`
controls displayed decimals, `hexa` shows integers in hex, and a read-only row (`TwAddVarRO`, or
`readonly=true`) displays without allowing edits.

## Colours

![Colour picker](images/widget-color-picker.png)

```c
float tint[4] = { 1, 0.5f, 0.2f, 1 };
TwAddVarRW(bar, "Tint",  TW_TYPE_COLOR4F, tint,   " colormode=hls coloralpha=true ");
TwAddVarRW(bar, "Sky",   TW_TYPE_COLOR3F, sky,    NULL);
TwAddVarRW(bar, "Fog",   TW_TYPE_COLOR32, &fog32, " colororder=argb ");
```

Colour variables expand into a picker with a colour wheel and per-channel sliders. `colormode`
switches between RGB and HLS editing, `coloralpha` shows the alpha channel, and `colororder` sets
the byte order of a packed `TW_TYPE_COLOR32`.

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

Hovering a variable shows its `help` text in a separate, automatically managed bar, which also lists
the active keyboard shortcuts and explains the RotoSlider. It is an ordinary bar internally — but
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

**Tuning it** — the same parameters that govern the slider govern the RotoSlider:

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
