# API Reference — Bars and Variables

**Purpose:** reference for creating and managing tweak bars, adding and removing variables, and
reading or writing parameters programmatically.

**Header:** `include/AntTweakBar.h` — the only header you include.

Related: [[API-Reference-Types-and-Custom-Types]] · [[API-Reference-Management-and-Events]] ·
[[Variable-Parameters-Reference]] · [[Bar-Parameters-Reference]]

## Conventions

- Functions returning `int` return **1 on success and 0 on failure**; functions returning a pointer
  return **`NULL` on failure**. Nothing throws and nothing aborts the process.
- After a failure, `TwGetLastError()` returns a static description. Common values are quoted per
  function below.
- Every call requires `TwInit()` to have succeeded first; otherwise the error is `"Not initialized"`.
- `TwBar *` is an opaque handle (`typedef struct CTwBar TwBar`); the struct is private to the library.
- Names are used as identifiers in definition strings, so they **cannot contain a back-quote** (`` ` ``).

## Bar management

```c
TwBar *      TwNewBar(const char *barName);
int          TwDeleteBar(TwBar *bar);
int          TwDeleteAllBars(void);
int          TwSetTopBar(const TwBar *bar);
TwBar *      TwGetTopBar(void);
int          TwSetBottomBar(const TwBar *bar);
TwBar *      TwGetBottomBar(void);
const char * TwGetBarName(const TwBar *bar);
int          TwGetBarCount(void);
TwBar *      TwGetBarByIndex(int barIndex);
TwBar *      TwGetBarByName(const char *barName);
int          TwRefreshBar(TwBar *bar);
```

### `TwNewBar`

```c
TwBar *TwNewBar(const char *barName);
```

Creates a new, empty bar and returns its handle. The bar is placed on top of the stack and is
visible immediately.

`barName` identifies the bar in definition strings and must be non-empty and unique.

Returns `NULL` and sets the error on: `"Not initialized"`, `"Invalid parameter"` (name is `NULL` or
empty), `"Exists already"` (a bar of that name exists), `"Name cannot include back-quote"`.

```c
TwBar *bar = TwNewBar("Settings");
TwDefine(" Settings label='Scene settings' position='20 20' size='240 320' ");
```

> [!TIP]
> If the name contains spaces, quote it in definition strings: `` TwDefine(" `My Bar` iconified=true ") ``.

### `TwDeleteBar` / `TwDeleteAllBars`

```c
int TwDeleteBar(TwBar *bar);
int TwDeleteAllBars(void);
```

Deletes a bar and every variable in it, or all bars at once. Handles to deleted bars become invalid.
`TwDeleteBar()` fails with `"Cannot delete help bar"` if given the automatically created help bar.

### `TwSetTopBar` / `TwGetTopBar` / `TwSetBottomBar` / `TwGetBottomBar`

```c
int    TwSetTopBar(const TwBar *bar);     TwBar *TwGetTopBar(void);
int    TwSetBottomBar(const TwBar *bar);  TwBar *TwGetBottomBar(void);
```

Move a bar to the front or the back of the draw/z-order, or ask which bar currently occupies that
position. Note that clicking a bar also promotes it to the top automatically.

### `TwGetBarName` / `TwGetBarCount` / `TwGetBarByIndex` / `TwGetBarByName`

```c
const char *TwGetBarName(const TwBar *bar);
int         TwGetBarCount(void);
TwBar *     TwGetBarByIndex(int barIndex);
TwBar *     TwGetBarByName(const char *barName);
```

Enumeration helpers. `TwGetBarByIndex()` takes `0 … TwGetBarCount()-1`; the index is a position in
the bar list, not the z-order. `TwGetBarName()` returns a pointer owned by the library — copy it if
you need to keep it.

### `TwRefreshBar`

```c
int TwRefreshBar(TwBar *bar);
```

Marks a bar as out of date so the next `TwDraw()` re-reads its variables and recomputes its layout.

> [!NOTE]
> Passing `NULL` refreshes **every** bar.

Bars normally refresh themselves on a timer (`refresh` parameter), so this is only needed when you
change a value behind the library's back and want it reflected immediately.

## Adding variables

```c
typedef void (TW_CALL *TwSetVarCallback)(const void *value, void *clientData);
typedef void (TW_CALL *TwGetVarCallback)(void *value, void *clientData);
typedef void (TW_CALL *TwButtonCallback)(void *clientData);

int TwAddVarRW(TwBar *bar, const char *name, TwType type, void *var, const char *def);
int TwAddVarRO(TwBar *bar, const char *name, TwType type, const void *var, const char *def);
int TwAddVarCB(TwBar *bar, const char *name, TwType type,
               TwSetVarCallback setCallback, TwGetVarCallback getCallback,
               void *clientData, const char *def);
int TwAddButton(TwBar *bar, const char *name, TwButtonCallback callback, void *clientData, const char *def);
int TwAddSeparator(TwBar *bar, const char *name, const char *def);
```

All five share the same shape: the bar to add to, a unique `name` within that bar, and a `def`
string of parameters (may be `NULL` or `""`).

> [!IMPORTANT]
> `def` is not a separate mechanism — internally the variable is created and then the string is
> handed to `TwDefine()`. Anything you can write in `def` you can also apply later with
> `TwDefine()`, and an invalid parameter reports the same parse error either way.

### `TwAddVarRW` / `TwAddVarRO`

Bind a variable **by pointer**. The library reads (and for `RW`, writes) the client's memory
directly, so the pointer must remain valid for as long as the variable exists.

```c
float   bgColor[3] = { 0.1f, 0.2f, 0.4f };
int     count      = 10;
int     wireframe  = 0;     /* TW_TYPE_BOOL32 needs 4-byte storage, not C99 bool */

TwAddVarRW(bar, "Background", TW_TYPE_COLOR3F, bgColor,   " group='Scene' ");
TwAddVarRW(bar, "Count",      TW_TYPE_INT32,   &count,    " min=1 max=100 step=1 keyincr=c ");
TwAddVarRW(bar, "Wireframe",  TW_TYPE_BOOL32,  &wireframe," key=w ");
TwAddVarRO(bar, "FPS",        TW_TYPE_FLOAT,   &fps,      " precision=1 ");
```

> [!WARNING]
> The storage size must match the type exactly. `TW_TYPE_BOOL32` needs a 4-byte integer — binding a
> C99 `bool` (1 byte) corrupts the three bytes after it. The shipped examples use `int` for this
> reason.

### `TwAddVarCB`

Bind a variable **by callback**, for values that are computed, need validation, or live behind an
accessor.

```c
static void TW_CALL SetZoom(const void *value, void *clientData)
{
    g_Camera.zoom = *(const float *)value;   /* library → application */
    RecomputeProjection();
}
static void TW_CALL GetZoom(void *value, void *clientData)
{
    *(float *)value = g_Camera.zoom;         /* application → library */
}

TwAddVarCB(bar, "Zoom", TW_TYPE_FLOAT, SetZoom, GetZoom, NULL, " min=0.1 max=10 step=0.1 ");
```

Passing `setCallback == NULL` makes the variable read-only. `clientData` is passed back to both
callbacks unchanged — use it instead of globals.

> [!NOTE]
> The `value` pointer in both callbacks points at storage of exactly the variable's type; cast it to
> that type. Getters are called whenever the bar refreshes, so they must be cheap and side-effect free.

### `TwAddButton`

```c
static void TW_CALL ResetCB(void *clientData) { ResetScene((Scene *)clientData); }

TwAddButton(bar, "Reset", ResetCB, &scene, " label='Reset scene' key=r ");
```

A clickable row. With `callback == NULL` the row becomes a static, non-clickable label — which is
the usual way to add explanatory text to a bar.

### `TwAddSeparator`

```c
TwAddSeparator(bar, "sep1", NULL);
```

A horizontal rule. `name` may be `NULL`, in which case the library generates one of the form
`TW_UNNAMED_003F`; give a real name if you want to address the separator later. (The same
auto-naming applies to any variable added without a name.)

## Removing variables

```c
int TwRemoveVar(TwBar *bar, const char *name);
int TwRemoveAllVars(TwBar *bar);
```

`TwRemoveVar()` removes one variable by name; removing a **group** removes everything inside it.
Fails with `"Not found"` for an unknown name and `"Cannot delete a struct member"` for an individual
member of a struct variable — remove the whole struct variable instead.

## Reading and writing parameters programmatically

```c
typedef enum ETwParamValueType {
    TW_PARAM_INT32, TW_PARAM_FLOAT, TW_PARAM_DOUBLE, TW_PARAM_CSTRING
} TwParamValueType;

int TwGetParam(TwBar *bar, const char *varName, const char *paramName,
               TwParamValueType paramValueType, unsigned int outValueMaxCount, void *outValues);
int TwSetParam(TwBar *bar, const char *varName, const char *paramName,
               TwParamValueType paramValueType, unsigned int inValueCount, const void *inValues);
```

These are the typed alternative to `TwDefine()`: no string formatting, and values can be read back.
The addressing rules are the same for both:

| `bar` | `varName` | Addresses |
|---|---|---|
| a bar handle | `NULL` or `""` | that **bar's** parameters |
| a bar handle | a variable name | that **variable's** parameters |
| `NULL` | ignored | the **`GLOBAL`** parameters |

```c
int    size[2] = { 320, 480 };
TwSetParam(bar, NULL,   "size",     TW_PARAM_INT32,   2, size);
TwSetParam(bar, "Count","max",      TW_PARAM_INT32,   1, &(int){ 500 });
TwSetParam(bar, "Count","label",    TW_PARAM_CSTRING, 1, "Sample count");

double range[2];
TwGetParam(bar, "Count", "min", TW_PARAM_DOUBLE, 2, range);
```

Rules and errors: `paramName` must be non-empty; `inValues` must be non-`NULL` when
`inValueCount > 0`; `TW_PARAM_CSTRING` requires a count of exactly 1 (`"Value count for
TW_PARAM_CSTRING must be 1"`); an unknown variable reports a generated message of the form
`Unknown var '<bar>/<name>'`; a type mismatch reports `"Incompatible type"`; a parameter with no
readable value reports `"Has no value"`.

## The definition string alternative

```c
int TwDefine(const char *def);
```

One string can address bars, variables and globals, and set many parameters at once. Full syntax and
vocabulary: [[Variable-Parameters-Reference]] and [[Bar-Parameters-Reference]].

```c
TwDefine(" Settings/Count label='Sample count' min=1 max=500 ");
TwDefine(" Settings size='240 400' alpha=200 valueswidth=fit ");
TwDefine(" GLOBAL fontsize=3 ");
```

## Error handling

```c
const char *TwGetLastError(void);
void        TwHandleErrors(TwErrorHandler errorHandler);
```

Checking every return value is tedious; installing a handler once is usually better — see
[[API-Reference-Management-and-Events]].

---

*Written against commit `2209055`. Function and type names are the stable anchor.*
