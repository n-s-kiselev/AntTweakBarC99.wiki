# API Reference — Management and Events

**Purpose:** reference for initialisation and shutdown, drawing, window size, multi-window support,
event injection, error handling, and the cursor/clipboard callbacks.

**Header:** `include/AntTweakBar.h`

Related: [[Input-and-Event-Handling]] · [[Integration-Guide-GLFW3]] · [[Integration-Guide-SDL3]]

## Initialisation and shutdown

```c
typedef enum ETwGraphAPI {
    TW_OPENGL      = 1,
    TW_DIRECT3D9   = 2,   /* not supported in this fork */
    TW_DIRECT3D10  = 3,   /* not supported in this fork */
    TW_DIRECT3D11  = 4,   /* not supported in this fork */
    TW_OPENGL_CORE = 5
} TwGraphAPI;

int TwInit(TwGraphAPI graphAPI, void *device);
int TwTerminate(void);
```

### `TwInit`

Creates the manager, generates the default fonts and instantiates the renderer. Call it **once**,
**after** a GL context exists and is current.

| `graphAPI` | Use with |
|---|---|
| `TW_OPENGL` | compatibility-profile contexts (including legacy 2.1) |
| `TW_OPENGL_CORE` | core-profile contexts (3.2+, including 3.3 and 4.1) |

`device` is unused by the OpenGL backends — pass `NULL`.

Returns 0 and sets the error on: `"Already initialized"`, `"Unsupported graph API"` (any Direct3D
value), `"Out of memory"`, or a message about core-profile functions not being loadable when no
context is current.

```c
if( !TwInit(TW_OPENGL_CORE, NULL) ) {
    fprintf(stderr, "AntTweakBar init failed: %s\n", TwGetLastError());
    return 1;
}
```

> [!IMPORTANT]
> Two ordering rules bite in practice.
> **1.** A GL context must be current — both backends resolve entry points and upload the font atlas
> here.
> **2.** `TwDefine("GLOBAL fontscaling=…")` must be called **before** `TwInit()`, because scaling is
> baked into the fonts when they are generated.

### `TwTerminate`

Deletes every bar and manager and releases the renderer's GPU resources.

> [!WARNING]
> Call it **while the GL context is still current**, before destroying the context or shutting down
> the toolkit. Tearing the context down first leaks GPU objects and can crash in the driver.

## Drawing and window size

```c
int TwDraw(void);
int TwWindowSize(int width, int height);
```

### `TwDraw`

Draws every visible bar. Call once per frame, **after** your own rendering and **before** swapping
buffers, so the GUI appears on top.

It saves and restores the OpenGL state it touches, so it does not disturb your rendering. It is a
no-op when the window size is zero (minimised). Note that it also advances internal state — held
mouse buttons repeat from here.

### `TwWindowSize`

Tells the library the drawing surface size. Call it once after `TwInit()` and again on every resize.

> [!IMPORTANT]
> The size must be in **framebuffer pixels**, not logical window units. On HiDPI/Retina displays the
> two differ, and passing logical units leaves every bar and every hit test at the wrong scale.
> Register your toolkit's *framebuffer*-size callback, and scale incoming mouse coordinates by the
> same ratio.

```c
int fbw, fbh;
glfwGetFramebufferSize(window, &fbw, &fbh);
glViewport(0, 0, fbw, fbh);
TwWindowSize(fbw, fbh);
```

## Multi-window applications

```c
int TwSetCurrentWindow(int windowID);
int TwGetCurrentWindow(void);
int TwWindowExists(int windowID);
```

Each window id owns an independent manager with its own bars. `TwSetCurrentWindow()` switches which
one subsequent calls apply to, creating it on first use. Call it before creating bars for a window,
and before injecting that window's events.

```c
TwSetCurrentWindow(1);
TwWindowSize(w1, h1);
TwDraw();                 /* draws window 1's bars */
```

`TwWindowExists()` reports whether an id has a manager; `TwGetCurrentWindow()` returns the active id.
`TwTerminate()` tears down all windows at once. See `examples/glfw/MultiWindow_glfw.c`.

## Event injection

```c
typedef enum ETwMouseAction { TW_MOUSE_RELEASED, TW_MOUSE_PRESSED } TwMouseAction;
typedef enum ETwMouseButtonID { TW_MOUSE_LEFT = 1, TW_MOUSE_MIDDLE = 2, TW_MOUSE_RIGHT = 3 } TwMouseButtonID;

int TwMouseButton(TwMouseAction action, TwMouseButtonID button);
int TwMouseMotion(int mouseX, int mouseY);
int TwMouseWheel(int pos);
int TwKeyPressed(int key, int modifiers);
int TwKeyTest(int key, int modifiers);
```

Each returns **1 if AntTweakBar consumed the event** — your cue to skip your own handling.

| Function | Notes |
|---|---|
| `TwMouseMotion(x, y)` | framebuffer pixels, origin top-left |
| `TwMouseButton(action, button)` | uses the last position given to `TwMouseMotion()` |
| `TwMouseWheel(pos)` | an **absolute accumulated position**, not a delta |
| `TwKeyPressed(key, modifiers)` | `key` is a character code or a `TW_KEY_*` value |
| `TwKeyTest(key, modifiers)` | asks whether the key *would* be consumed, without consuming it |

```c
static double wheelPos = 0;
wheelPos += yoffset;                 /* toolkits report deltas */
TwMouseWheel((int)wheelPos);
```

### Key and modifier constants

```c
typedef enum ETwKeyModifier {
    TW_KMOD_NONE = 0x0000, TW_KMOD_SHIFT = 0x0003,
    TW_KMOD_CTRL = 0x00c0, TW_KMOD_ALT = 0x0100, TW_KMOD_META = 0x0c00
} TwKeyModifier;
```

`TwKeySpecial` covers `TW_KEY_BACKSPACE`, `TAB`, `CLEAR`, `RETURN`, `PAUSE`, `ESCAPE`, `SPACE`,
`DELETE`, then `TW_KEY_UP`, `DOWN`, `RIGHT`, `LEFT`, `INSERT`, `HOME`, `END`, `PAGE_UP`,
`PAGE_DOWN`, and `TW_KEY_F1` … `TW_KEY_F15`.

> [!WARNING]
> These values come from **SDL 1.2**: the arrow/navigation keys start at 273, and `TW_MOUSE_LEFT` =
> 1 matches `SDL_BUTTON_LEFT`. Neither GLFW3 nor SDL3 key codes match, so build an explicit mapping
> — see the integration guides. Printable characters are passed as their character code, taken from
> your toolkit's text-input event rather than raw key events.

### GLFW translation helpers

```c
int TwEventMouseButtonGLFW(int glfwButton, int glfwAction);
int TwEventKeyGLFW(int glfwKey, int glfwAction);        /* GLFW2 codes */
int TwEventCharGLFW(int glfwChar, int glfwAction);      /* GLFW2 codes */
#define TwEventMousePosGLFW    TwMouseMotion
#define TwEventMouseWheelGLFW  TwMouseWheel
```

Only `TwEventMouseButtonGLFW()` and the two macros are safe with **GLFW3**; the key and char helpers
predate GLFW3 and use incompatible key codes. Defining `GLFW_CDECL` before including the header
selects the `…GLFWcdecl` variants. Details: [[Backends-and-Platform-Layer]].

There is no SDL or GLUT equivalent — translate those yourself.

### X11 selections

```c
int TwHandleX11SelectionRequest(void *xevent);   /* declared only under _UNIX */
```

Answers `CLIPBOARD`/`PRIMARY` selection requests with the text last copied from an edit field, so
copy/paste interoperates with the desktop. Call it from your own X11 event loop; returns 1 if the
event was a selection event and was handled.

## Cursor and clipboard callbacks

```c
typedef void (TW_CALL *TwCursorCB)(ETwCursor _Cursor, const unsigned char *_RGBA32x32,
                                   int _HotX, int _HotY, void *_ClientData);
void TwSetCursorCallback(TwCursorCB _Callback, void *_ClientData);

typedef const char *(TW_CALL *TwClipboardGetCB)(void *_ClientData);
typedef void        (TW_CALL *TwClipboardSetCB)(const char *_Text, void *_ClientData);
void TwSetClipboardCallback(TwClipboardGetCB _GetCallback, TwClipboardSetCB _SetCallback, void *_ClientData);
```

Both are optional, and both exist so the library needs no toolkit linkage of its own. (These two are
additions of this fork, which is why their parameters carry the library's internal `_` prefix rather
than the plain names used elsewhere in the public header.)

`ETwCursor` is semantic: `TW_CURSOR_ARROW`, `TW_CURSOR_MOVE`, `TW_CURSOR_RESIZE_WE`,
`TW_CURSOR_RESIZE_NS`, `TW_CURSOR_RESIZE_NESW`, `TW_CURSOR_RESIZE_NWSE`, `TW_CURSOR_HELP`,
`TW_CURSOR_HAND`, `TW_CURSOR_CROSS`, `TW_CURSOR_UPARROW`, `TW_CURSOR_NO`, `TW_CURSOR_IBEAM`,
`TW_CURSOR_CUSTOM`, `TW_CURSOR_HIDDEN`.

```c
static void TW_CALL CursorCB(ETwCursor c, const unsigned char *rgba, int hx, int hy, void *data)
{
    GLFWwindow *win = (GLFWwindow *)data;
    if( c==TW_CURSOR_HIDDEN ) { glfwSetInputMode(win, GLFW_CURSOR, GLFW_CURSOR_HIDDEN); return; }
    glfwSetInputMode(win, GLFW_CURSOR, GLFW_CURSOR_NORMAL);
    glfwSetCursor(win, CursorForShape(c));     /* your own cache of standard cursors */
}
TwSetCursorCallback(CursorCB, window);
```

> [!WARNING]
> There is **no native cursor fallback** in this fork — the per-platform cursor code was deleted
> rather than ported. Without a callback the cursor never changes. `TW_CURSOR_HIDDEN` is requested
> during a RotoSlider drag; the next non-hidden request means "show it again". The library never
> requests `TW_CURSOR_CUSTOM`, so the bitmap arguments are always `NULL`/0/0.

Without a clipboard callback, copy/paste still works **within** AntTweakBar through a private
buffer, but does not reach the desktop clipboard. The getter's result need only stay valid until the
next call — the library copies it immediately.

## Error handling

```c
const char *TwGetLastError(void);
typedef void (TW_CALL *TwErrorHandler)(const char *errorMessage);
void        TwHandleErrors(TwErrorHandler errorHandler);
```

`TwGetLastError()` returns a static string describing the most recent failure — do not free it.
Installing a handler is usually more practical than checking every return value:

```c
static void TW_CALL OnTwError(const char *msg) { fprintf(stderr, "[AntTweakBar] %s\n", msg); }
TwHandleErrors(OnTwError);
```

Messages you may see: `"Not initialized"`, `"Already initialized"`, `"Unsupported graph API"`,
`"Invalid parameter"`, `"Exists already"`, `"Not found"`, `"Bad size"`, `"Incompatible type"`,
`"Has no value"`, `"Index out of range"`, `"Offset larger than StructSize"`,
`"Cannot delete a struct member"`, `"Cannot delete help bar"`,
`"Name cannot include back-quote"`, `"Value count for TW_PARAM_CSTRING must be 1"`,
`"Out of memory"`, `"Asynchronous drawing detected"`.

## Threading

The library keeps process-wide state and is **not thread-safe**. Call it from the thread that owns
the GL context. There is an internal guard that waits for an in-flight asynchronous draw before
mutating state, but it does not make concurrent API use safe.

---

*Written against commit `2209055`. Function and type names are the stable anchor.*
