# API Reference — Types and Custom Types

**Purpose:** reference for the `TwType` system — the built-in types, and how to register your own
enums and structures.

**Header:** `include/AntTweakBar.h`

Related: [[API-Reference-Bars-and-Variables]] · [[Type-System-and-Variable-Storage]] ·
[[Widget-Gallery-and-RotoSlider]]

## Built-in types

`TwType` is an enum. The value you pass to `TwAddVar*()` must match the **exact storage** of the
variable you bind.

| `TwType` | C type to bind | Widget |
|---|---|---|
| `TW_TYPE_BOOL8` | `char` / `int8_t` (1 byte) | checkbox |
| `TW_TYPE_BOOL16` | 2-byte integer | checkbox |
| `TW_TYPE_BOOL32` | 4-byte integer (`int`) | checkbox |
| `TW_TYPE_BOOLCPP` | C++ `bool` — **only declared when compiling as C++** | checkbox |
| `TW_TYPE_CHAR` | `char` | numeric field (0–255) |
| `TW_TYPE_INT8` / `TW_TYPE_UINT8` | `signed char` / `unsigned char` | slider |
| `TW_TYPE_INT16` / `TW_TYPE_UINT16` | `short` / `unsigned short` | slider |
| `TW_TYPE_INT32` / `TW_TYPE_UINT32` | `int` / `unsigned int` | slider |
| `TW_TYPE_FLOAT` | `float` | slider |
| `TW_TYPE_DOUBLE` | `double` | slider |
| `TW_TYPE_COLOR32` | 32-bit packed RGBA (`unsigned int`) | colour picker |
| `TW_TYPE_COLOR3F` | `float[3]`, RGB | colour picker |
| `TW_TYPE_COLOR4F` | `float[4]`, RGBA | colour picker |
| `TW_TYPE_CDSTRING` | `char *` allocated with `malloc`/`strdup` | editable text |
| `TW_TYPE_CSSTRING(n)` | `char[n]`, fixed size | editable text |
| `TW_TYPE_QUAT4F` / `TW_TYPE_QUAT4D` | `float[4]` / `double[4]`, `{qx,qy,qz,qs}` | rotation ball |
| `TW_TYPE_DIR3F` / `TW_TYPE_DIR3D` | `float[3]` / `double[3]` | direction arrow |
| `TW_TYPE_PLOTXY` | `TwPlotXY` (below) | XY plot: points joined by lines |
| `TW_TYPE_COLORPICKER` | `float[4]` | Colour picker: hue strip, saturation × value square, alpha strip, hex code; r, g, b, a in 0..1 |

### `TwPlotXY`

```c
typedef struct CTwPlotXY
{
    const float *   X;
    const float *   Y;
    int             Count;
} TwPlotXY;
```

The variable bound with `TW_TYPE_PLOTXY` is this descriptor, not the points: `Count` points, point
`i` at `(X[i], Y[i])`. The plot joins each point to the next in array order, so the points may lie
anywhere on the plane; a point whose x or y is not finite breaks the line. The library only reads
the data, on every draw, and never writes it: bind with `TwAddVarRO()`, or with `TwAddVarCB()` and
a get callback that fills a `TwPlotXY` (its fields start zeroed). Change the arrays, or `Count`, at
any time between draws. See [[Widget-Gallery-and-RotoSlider#xy-plots]].

> [!WARNING]
> Binding storage of the wrong width is the most common cause of mysterious corruption. In C99 there
> is **no** portable 1-byte `bool` binding that matches `TW_TYPE_BOOL32` — use `int`. The shipped
> examples deliberately widened their `bool` fields to `int` for this reason.

### Removed in this fork

`TW_TYPE_STDSTRING`, and the helpers `TwCopyStdStringToClient()`,
`TwCopyStdStringToClientFunc()` and `TwCopyStdStringToLibrary()`, are **gone**: they took
`std::string &`, which cannot be expressed in a C99 header. Use `TW_TYPE_CDSTRING` for dynamic
strings.

The numeric gap they occupied is preserved (`TW_TYPE_QUAT4F = TW_TYPE_CDSTRING + 2`), so every other
type keeps the value it had in legacy AntTweakBar.

### `TW_TYPE_CSSTRING(n)` — fixed-size strings

```c
#define TW_TYPE_CSSTRING(n) ((TwType)(0x30000000+((n)&0xfffffff)))

char name[64] = "unnamed";
TwAddVarRW(bar, "Name", TW_TYPE_CSSTRING(sizeof(name)), name, NULL);
```

The size is encoded into the type value, so pass `sizeof(buffer)` and let the library clamp input.

### `TW_TYPE_CDSTRING` — dynamic strings

The variable is a `char *` that the library may reallocate when the user edits it.

```c
char *title = strdup("hello");
TwAddVarRW(bar, "Title", TW_TYPE_CDSTRING, &title, NULL);   /* note: &title */
```

Bind the **address of the pointer**. If your application allocates with something other than
`malloc`/`realloc`/`free`, install your own copier:

```c
void  TwCopyCDStringToClientFunc(TwCopyCDStringToClient copyCDStringFunc);
void  TwCopyCDStringToLibrary(char **destinationLibraryStringPtr, const char *sourceClientString);
```

`TwCopyCDStringToClientFunc()` installs a callback the library uses when handing a string back to
you; `TwCopyCDStringToLibrary()` is what a `TwAddVarCB` getter calls to hand a string *to* the
library.

## Enums

```c
typedef struct CTwEnumVal { int Value; const char *Label; } TwEnumVal;

TwType TwDefineEnum(const char *name, const TwEnumVal *enumValues, unsigned int nbValues);
TwType TwDefineEnumFromString(const char *name, const char *enumString);
```

Both return a new `TwType` you then pass to `TwAddVar*()`; on failure they return `TW_TYPE_UNDEF`.
The variable itself must be a **32-bit integer**.

```c
typedef enum { SHADE_FLAT = 0, SHADE_SMOOTH, SHADE_WIRE } ShadeMode;
ShadeMode shading = SHADE_SMOOTH;

TwEnumVal shadeEV[] = {
    { SHADE_FLAT,   "Flat"      },
    { SHADE_SMOOTH, "Smooth"    },
    { SHADE_WIRE,   "Wireframe" }
};
TwType shadeType = TwDefineEnum("ShadeMode", shadeEV, 3);
TwAddVarRW(bar, "Shading", shadeType, &shading, " keyincr=s ");
```

`TwDefineEnumFromString()` is the shorthand when the values are 0, 1, 2, … in order:

```c
TwType shadeType = TwDefineEnumFromString("ShadeMode", "Flat,Smooth,Wireframe");
```

Behaviour worth knowing:

- Re-registering the **same name** updates the existing type in place rather than creating a second
  one, so the `TwType` you already handed to variables stays valid.
- Entries are stored sorted by value; the popup list presents them in that order, not in the order
  you declared them.
- Registering an enum closes any open popup list, since it may be displaying entries that are about
  to change.
- A value with no matching entry is displayed as the raw number.

Enum variables render as a drop-down; see [[Widget-Gallery-and-RotoSlider]].

## Structures

```c
typedef struct CTwStructMember {
    const char *Name;
    TwType      Type;
    size_t      Offset;
    const char *DefString;
} TwStructMember;

typedef void (TW_CALL *TwSummaryCallback)(char *summaryString, size_t summaryMaxLength,
                                          const void *value, void *clientData);

TwType TwDefineStruct(const char *name, const TwStructMember *structMembers, unsigned int nbMembers,
                      size_t structSize, TwSummaryCallback summaryCallback, void *summaryClientData);
```

Registers a composite type. A struct variable appears as a **foldable group** with one row per
member; folded, it shows the string produced by `summaryCallback`.

```c
typedef struct { float x, y, z; } Point;
Point light = { 0.0f, 10.0f, 0.0f };

static void TW_CALL PointSummary(char *summary, size_t maxLen, const void *value, void *clientData)
{
    const Point *p = (const Point *)value;
    snprintf(summary, maxLen, "(%.1f, %.1f, %.1f)", p->x, p->y, p->z);
}

TwStructMember pointMembers[] = {
    { "X", TW_TYPE_FLOAT, offsetof(Point, x), " step=0.1 " },
    { "Y", TW_TYPE_FLOAT, offsetof(Point, y), " step=0.1 " },
    { "Z", TW_TYPE_FLOAT, offsetof(Point, z), " step=0.1 " }
};
TwType pointType = TwDefineStruct("Point", pointMembers, 3, sizeof(Point), PointSummary, NULL);

TwAddVarRW(bar, "Light", pointType, &light, " group='Scene' ");
```

Notes:

- Always compute `Offset` with `offsetof()` rather than by hand.
- `structSize` must be `sizeof(YourStruct)`; a member whose offset exceeds it is rejected with
  `"Offset larger than StructSize"`.
- `DefString` per member takes the same parameters as `TwAddVar*()`'s `def`.
- `summaryCallback` may be `NULL`, in which case a default summary is shown.
- Members can themselves be registered struct or enum types, so composites nest.
- Individual members cannot be removed with `TwRemoveVar()` — remove the whole variable.

### Struct variables through callbacks

`TwAddVarCB()` with a struct type calls your getter/setter with a pointer to the **whole struct**,
not to individual members, and the library edits a copy. This is how a struct backed by computed
state is exposed.

## Type ids at runtime

Registered types are encoded as integer ranges rather than allocated objects:

| Range | Meaning |
|---|---|
| `0x10000000 +` index | registered struct |
| `0x20000000 +` index | registered enum |
| `0x30000000 +` size | `TW_TYPE_CSSTRING(n)` |
| `0x40000000 +` index | custom type |

Ids are assigned in registration order and are never recycled, so they stay valid for the life of
the process but are not stable across runs if registration order changes. Never persist a `TwType`
value to disk. Internals: [[Type-System-and-Variable-Storage]].

> [!NOTE]
> `TW_TYPE_COLOR3F`, `TW_TYPE_QUAT4F` and friends are themselves implemented as registered
> structures internally, which is why they behave like foldable groups with their own extra
> parameters (`colormode`, `axisx`, `arrow`, …) rather than like plain numeric rows.

---

*Written against commit `8aaa5f3`. Function and type names are the stable anchor.*
