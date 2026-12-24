# Integration Guide — GLFW3

**Purpose:** everything needed to embed AntTweakBarC99 in an existing GLFW3 application, without
reading the example sources.

Related: [[Integration-Guide-SDL3]] · [[Getting-Started]] · [[API-Reference-Management-and-Events]]

## 1. What you need

| Item | Notes |
|---|---|
| `AntTweakBar.h` | the only header; from `include/` or `build/<os>/include/` |
| `libAntTweakBarC99.a` or the shared library | built with `./nob` |
| GLFW3 | **yours** — the library does not link it |
| An OpenGL loader | for *your* GL calls; the library carries its own private copy |

Define `TW_STATIC` when linking the static library; omit it for the shared one.

## 2. Initialization order

This order is not negotiable:

```mermaid
sequenceDiagram
    participant App as "Your application"
    participant GLFW as "GLFW3"
    participant GL as "OpenGL loader"
    participant ATB as "AntTweakBar"

    App->>GLFW: glfwInit()
    App->>GLFW: glfwWindowHint(...) profile/version
    App->>GLFW: glfwCreateWindow()
    App->>GLFW: glfwMakeContextCurrent(window)
    App->>GL: gladLoadGLLoader(glfwGetProcAddress)
    opt HiDPI
        App->>ATB: TwDefine("GLOBAL fontscaling=...")
    end
    App->>ATB: TwInit(TW_OPENGL or TW_OPENGL_CORE, NULL)
    App->>ATB: TwWindowSize(framebuffer w, h)
    App->>ATB: TwSetCursorCallback / TwSetClipboardCallback
    App->>ATB: TwNewBar / TwAddVar*
    App->>GLFW: glfwSetCallback(...) for each event
    loop each frame
        App->>GLFW: glfwPollEvents()
        App->>App: render your scene
        App->>ATB: TwDraw()
        App->>GLFW: glfwSwapBuffers()
    end
    App->>ATB: TwTerminate()
    App->>GLFW: glfwTerminate()
```

## 3. The graphics context

Pick the `TwGraphAPI` that matches the context you asked GLFW for:

```c
/* compatibility profile → TW_OPENGL */
GLFWwindow *window = glfwCreateWindow(800, 600, "App", NULL, NULL);

/* core profile → TW_OPENGL_CORE */
glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);
glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GL_TRUE);      /* required on macOS */
```

Passing `TW_OPENGL` to a core context, or vice versa, fails at `TwInit()` or draws nothing.

## 4. `TwInit`

```c
if (!TwInit(TW_OPENGL_CORE, NULL)) {
    fprintf(stderr, "TwInit failed: %s\n", TwGetLastError());
    return 1;
}
```

The second argument is unused by the OpenGL backends — pass `NULL`.

## 5. Window size — the HiDPI trap

AntTweakBar works in **framebuffer pixels**. On a Retina/HiDPI display these differ from the logical
window size, so register the **framebuffer** callback, not the window-size one:

```c
static float g_MouseScaleX = 1.0f, g_MouseScaleY = 1.0f;

static void FramebufferSizeCB(GLFWwindow *window, int width, int height)
{
    int winW, winH;
    glfwGetWindowSize(window, &winW, &winH);
    g_MouseScaleX = (winW > 0) ? (float)width  / (float)winW : 1.0f;
    g_MouseScaleY = (winH > 0) ? (float)height / (float)winH : 1.0f;

    glViewport(0, 0, width, height);
    TwWindowSize(width, height);
}
glfwSetFramebufferSizeCallback(window, FramebufferSizeCB);
```

Call it once manually after `TwInit()` so the bars have a correct size before the first frame.

Optionally scale the font to match the display:

```c
float sx, sy;
glfwGetWindowContentScale(window, &sx, &sy);
if (sx > 1.0f) {
    char def[64];
    snprintf(def, sizeof(def), "GLOBAL fontscaling=%g", (double)sx);
    TwDefine(def);          /* BEFORE TwInit() — it is ignored afterwards */
}
```

## 6. Mouse events

```c
static void MouseButtonCB(GLFWwindow *w, int button, int action, int mods)
{
    (void)w; (void)mods;
    if (TwEventMouseButtonGLFW(button, action)) return;   /* GUI consumed it */
    /* ...your handling... */
}

static void CursorPosCB(GLFWwindow *w, double x, double y)
{
    (void)w;
    if (TwMouseMotion((int)(x * g_MouseScaleX), (int)(y * g_MouseScaleY))) return;
    /* ...your handling... */
}

static void ScrollCB(GLFWwindow *w, double xoff, double yoff)
{
    static double pos = 0;     /* TwMouseWheel takes an absolute position */
    (void)w; (void)xoff;
    pos += yoff;
    if (TwMouseWheel((int)pos)) return;
}
```

`TwEventMouseButtonGLFW()` is safe with GLFW3 — the button and action constants happen to match.
Mouse coordinates must be scaled by the same framebuffer/window ratio used above.

## 7. Keyboard events

> [!WARNING]
> Do **not** use `TwEventKeyGLFW()`. It is compiled against GLFW **2** constants
> (`GLFW_KEY_ESC` = 257 vs GLFW3's `GLFW_KEY_ESCAPE` = 256), so keys silently misfire. Map
> explicitly instead — AntTweakBar's key codes come from SDL 1.2.

```c
static void KeyCB(GLFWwindow *window, int key, int scancode, int action, int mods)
{
    (void)scancode;
    if (action != GLFW_PRESS && action != GLFW_REPEAT) return;

    if (key == GLFW_KEY_ESCAPE) { glfwSetWindowShouldClose(window, GLFW_TRUE); return; }

    int twMod = 0;
    int ctrl = (mods & GLFW_MOD_CONTROL) != 0;
    if (mods & GLFW_MOD_SHIFT)   twMod |= TW_KMOD_SHIFT;
    if (ctrl)                    twMod |= TW_KMOD_CTRL;
    if (mods & GLFW_MOD_ALT)     twMod |= TW_KMOD_ALT;

    int twKey = 0;
    switch (key) {
    case GLFW_KEY_BACKSPACE: twKey = TW_KEY_BACKSPACE; break;
    case GLFW_KEY_TAB:       twKey = TW_KEY_TAB;       break;
    case GLFW_KEY_ENTER:     twKey = TW_KEY_RETURN;    break;
    case GLFW_KEY_PAUSE:     twKey = TW_KEY_PAUSE;     break;
    case GLFW_KEY_SPACE:     twKey = TW_KEY_SPACE;     break;
    case GLFW_KEY_DELETE:    twKey = TW_KEY_DELETE;    break;
    case GLFW_KEY_UP:        twKey = TW_KEY_UP;        break;
    case GLFW_KEY_DOWN:      twKey = TW_KEY_DOWN;      break;
    case GLFW_KEY_RIGHT:     twKey = TW_KEY_RIGHT;     break;
    case GLFW_KEY_LEFT:      twKey = TW_KEY_LEFT;      break;
    case GLFW_KEY_INSERT:    twKey = TW_KEY_INSERT;    break;
    case GLFW_KEY_HOME:      twKey = TW_KEY_HOME;      break;
    case GLFW_KEY_END:       twKey = TW_KEY_END;       break;
    case GLFW_KEY_PAGE_UP:   twKey = TW_KEY_PAGE_UP;   break;
    case GLFW_KEY_PAGE_DOWN: twKey = TW_KEY_PAGE_DOWN; break;
    case GLFW_KEY_F1:  twKey = TW_KEY_F1;  break;
    case GLFW_KEY_F2:  twKey = TW_KEY_F2;  break;
    case GLFW_KEY_F3:  twKey = TW_KEY_F3;  break;
    case GLFW_KEY_F4:  twKey = TW_KEY_F4;  break;
    case GLFW_KEY_F5:  twKey = TW_KEY_F5;  break;
    case GLFW_KEY_F6:  twKey = TW_KEY_F6;  break;
    case GLFW_KEY_F7:  twKey = TW_KEY_F7;  break;
    case GLFW_KEY_F8:  twKey = TW_KEY_F8;  break;
    case GLFW_KEY_F9:  twKey = TW_KEY_F9;  break;
    case GLFW_KEY_F10: twKey = TW_KEY_F10; break;
    case GLFW_KEY_F11: twKey = TW_KEY_F11; break;
    case GLFW_KEY_F12: twKey = TW_KEY_F12; break;
    case GLFW_KEY_F13: twKey = TW_KEY_F13; break;
    case GLFW_KEY_F14: twKey = TW_KEY_F14; break;
    case GLFW_KEY_F15: twKey = TW_KEY_F15; break;
    }
    /* Ctrl+letter shortcuts arrive here, not through the char callback */
    if (twKey == 0 && ctrl && key < 128) twKey = key;

    if (twKey != 0 && TwKeyPressed(twKey, twMod)) return;
    /* ...your handling... */
}
```

## 8. Character input

Printable text comes from the **char** callback, not the key callback:

```c
static void CharCB(GLFWwindow *w, unsigned int codepoint)
{
    (void)w;
    if (TwKeyPressed((int)codepoint, 0)) return;
}
```

GLFW3 already delivers a Unicode code point, so no decoding is needed. Do not also route these
through `TwEventCharGLFW()` — you would get every character twice.

## 9. Clipboard and cursor

```c
static const char *TW_CALL ClipboardGetCB(void *data) { (void)data; return glfwGetClipboardString(NULL); }
static void        TW_CALL ClipboardSetCB(const char *text, void *data) { (void)data; glfwSetClipboardString(NULL, text); }

static void TW_CALL CursorCB(ETwCursor cursor, const unsigned char *rgba, int hx, int hy, void *data)
{
    GLFWwindow *win = (GLFWwindow *)data;
    (void)rgba; (void)hx; (void)hy;

    if (cursor == TW_CURSOR_HIDDEN) {
        glfwSetInputMode(win, GLFW_CURSOR, GLFW_CURSOR_HIDDEN);
        return;
    }
    glfwSetInputMode(win, GLFW_CURSOR, GLFW_CURSOR_NORMAL);

    int shape = GLFW_ARROW_CURSOR;
    switch (cursor) {
    case TW_CURSOR_RESIZE_WE:   shape = GLFW_RESIZE_EW_CURSOR;     break;
    case TW_CURSOR_RESIZE_NS:   shape = GLFW_RESIZE_NS_CURSOR;     break;
    case TW_CURSOR_RESIZE_NESW: shape = GLFW_RESIZE_NESW_CURSOR;   break;
    case TW_CURSOR_RESIZE_NWSE: shape = GLFW_RESIZE_NWSE_CURSOR;   break;
    case TW_CURSOR_MOVE:        shape = GLFW_RESIZE_ALL_CURSOR;    break;
    case TW_CURSOR_HAND:        shape = GLFW_POINTING_HAND_CURSOR; break;
    case TW_CURSOR_IBEAM:       shape = GLFW_IBEAM_CURSOR;         break;
    case TW_CURSOR_CROSS:       shape = GLFW_CROSSHAIR_CURSOR;     break;
    case TW_CURSOR_NO:          shape = GLFW_NOT_ALLOWED_CURSOR;   break;
    default: break;
    }
    glfwSetCursor(win, CachedStandardCursor(shape));   /* cache these; do not create per call */
}

TwSetClipboardCallback(ClipboardGetCB, ClipboardSetCB, NULL);
TwSetCursorCallback(CursorCB, window);
```

Both are optional, but without the cursor callback the pointer never changes shape — there is no
native fallback in this fork. Create the standard cursors once and destroy them **after**
`TwTerminate()`.

## 10-11. Drawing and resizing each frame

```c
while (!glfwWindowShouldClose(window)) {
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    RenderScene();          /* your rendering first */
    TwDraw();               /* GUI on top, last */
    glfwSwapBuffers(window);
    glfwPollEvents();
}
```

Resizing is handled entirely by the framebuffer callback from step 5.

## 12. Shutdown

```c
TwTerminate();              /* while the GL context is still current */
DestroyCursorCache();       /* your own GLFW cursor objects */
glfwDestroyWindow(window);
glfwTerminate();
```

## 13. Build and link

```sh
# macOS
cc -Wall -O2 -DTW_STATIC -Ibuild/macos/include -Iglad/include -Iglfw/include \
   app.c glad.o glfw.o build/macos/lib/libAntTweakBarC99.a -o app \
   -framework Cocoa -framework IOKit -framework CoreVideo -framework OpenGL

# Windows (MinGW): build/windows/ instead of build/macos/
cc ... -lopengl32 -lgdi32

# Linux: build/linux/ instead of build/macos/
cc ... -lGL -lX11 -ldl -lpthread
```

If you compile the vendored GLFW3 yourself it needs a platform define: `-D_GLFW_COCOA -x
objective-c` (macOS), `-D_GLFW_WIN32`, or `-D_GLFW_X11`.

## 14. A complete minimal application

A verified, compilable program is in [[Getting-Started]] — it was built against the real library
before publication. Add the key callback from step 7 and the callbacks from step 9 for a
full-featured integration.

![Result](images/integration-glfw3-result.png)

The shipped examples under `examples/glfw/` are the reference implementations; `Triangle_glfw.c` is
the smallest complete one.

## 15. Common mistakes

| Symptom | Cause |
|---|---|
| `TwInit()` fails | No current GL context, or the profile does not match the `TwGraphAPI` |
| Bars are half-size, or clicks land in the wrong place | `TwWindowSize()` given logical units instead of framebuffer pixels, or mouse coordinates not scaled |
| Arrow keys, Backspace, Delete do nothing | `TwEventKeyGLFW()` used with GLFW3, or no key mapping written |
| Every typed character appears twice | Both the char callback and `TwEventCharGLFW()` are wired up |
| Wheel scrolls erratically | A delta passed to `TwMouseWheel()` instead of an accumulated position |
| Font too small on a HiDPI display | `fontscaling` set after `TwInit()`, where it is ignored |
| Cursor never changes over resize corners | No `TwSetCursorCallback()` installed |
| Copy/paste does not reach other applications | No `TwSetClipboardCallback()` installed |
| GUI hidden behind the scene | `TwDraw()` called before your rendering |
| Crash or GPU leak on exit | `TwTerminate()` called after the context was destroyed |
| Memory corruption near a bool variable | `TW_TYPE_BOOL32` bound to a 1-byte `bool` instead of an `int` |

---

*Written against commit `8aaa5f3`. Function and type names are the stable anchor.*
