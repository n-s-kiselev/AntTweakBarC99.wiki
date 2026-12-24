# Integration Guide — SDL3

**Purpose:** everything needed to embed AntTweakBarC99 in an existing SDL3 application, without
reading the example sources.

Related: [[Integration-Guide-GLFW3]] · [[Getting-Started]] · [[API-Reference-Management-and-Events]]

> [!NOTE]
> There is **no** `TwEventSDL*` helper in this fork — the SDL event backends were not ported. SDL3
> applications translate events themselves, which is what this guide shows. The good news is that
> SDL3 is the easier of the two backends to wire up, because the mouse button constants already
> match.

## 1. What you need

| Item | Notes |
|---|---|
| `AntTweakBar.h` | the only header; from `include/` or `build/<os>/include/` |
| `libAntTweakBarC99.a` or the shared library | built with `./nob` |
| SDL3 | **yours** — the library does not link it |
| An OpenGL loader | for *your* GL calls; the library carries its own private copy |

Define `TW_STATIC` when linking the static library; omit it for the shared one.

## 2. Initialization order

```mermaid
sequenceDiagram
    participant App as "Your application"
    participant SDL as "SDL3"
    participant GL as "OpenGL loader"
    participant ATB as "AntTweakBar"

    App->>SDL: SDL_Init(SDL_INIT_VIDEO)
    App->>SDL: SDL_GL_SetAttribute(...) profile/version
    App->>SDL: SDL_CreateWindow(..., SDL_WINDOW_OPENGL)
    App->>SDL: SDL_GL_CreateContext(window)
    App->>GL: gladLoadGLLoader(SDL_GL_GetProcAddress)
    opt HiDPI
        App->>ATB: TwDefine("GLOBAL fontscaling=...")
    end
    App->>ATB: TwInit(TW_OPENGL or TW_OPENGL_CORE, NULL)
    App->>ATB: TwWindowSize(pixel w, h)
    App->>ATB: TwSetCursorCallback / TwSetClipboardCallback
    App->>ATB: TwNewBar / TwAddVar*
    App->>SDL: SDL_StartTextInput(window)
    loop each frame
        App->>SDL: SDL_PollEvent() and dispatch
        App->>App: render your scene
        App->>ATB: TwDraw()
        App->>SDL: SDL_GL_SwapWindow(window)
    end
    App->>ATB: TwTerminate()
    App->>SDL: SDL_GL_DestroyContext / SDL_DestroyWindow / SDL_Quit
```

## 3. The graphics context

```c
/* compatibility profile → TW_OPENGL */
SDL_GL_SetAttribute(SDL_GL_CONTEXT_MAJOR_VERSION, 2);
SDL_GL_SetAttribute(SDL_GL_CONTEXT_MINOR_VERSION, 1);

/* core profile → TW_OPENGL_CORE */
SDL_GL_SetAttribute(SDL_GL_CONTEXT_MAJOR_VERSION, 3);
SDL_GL_SetAttribute(SDL_GL_CONTEXT_MINOR_VERSION, 3);
SDL_GL_SetAttribute(SDL_GL_CONTEXT_PROFILE_MASK, SDL_GL_CONTEXT_PROFILE_CORE);

SDL_Window *window = SDL_CreateWindow("App", 800, 600,
                                      SDL_WINDOW_OPENGL | SDL_WINDOW_RESIZABLE |
                                      SDL_WINDOW_HIGH_PIXEL_DENSITY);
SDL_GLContext ctx = SDL_GL_CreateContext(window);
```

## 4. `TwInit`

```c
if (!TwInit(TW_OPENGL, NULL)) {
    fprintf(stderr, "TwInit failed: %s\n", TwGetLastError());
    return 1;
}
```

## 5. Window size — the HiDPI trap

Use `SDL_GetWindowSizeInPixels()`, **not** `SDL_GetWindowSize()`:

```c
static float g_MouseScaleX = 1.0f, g_MouseScaleY = 1.0f;

static void UpdateSize(SDL_Window *window)
{
    int pw, ph, lw, lh;
    SDL_GetWindowSizeInPixels(window, &pw, &ph);   /* framebuffer pixels */
    SDL_GetWindowSize(window, &lw, &lh);           /* logical units */

    g_MouseScaleX = (lw > 0) ? (float)pw / (float)lw : 1.0f;
    g_MouseScaleY = (lh > 0) ? (float)ph / (float)lh : 1.0f;

    glViewport(0, 0, pw, ph);
    TwWindowSize(pw, ph);
}
```

Call it once after `TwInit()`, and again on `SDL_EVENT_WINDOW_PIXEL_SIZE_CHANGED`.

Font scaling, if wanted, must come **before** `TwInit()`:

```c
float scale = SDL_GetWindowDisplayScale(window);
if (scale > 1.0f) {
    char def[64];
    snprintf(def, sizeof(def), "GLOBAL fontscaling=%g", (double)scale);
    TwDefine(def);
}
```

## 6. Mouse events

```c
case SDL_EVENT_MOUSE_MOTION:
    TwMouseMotion((int)(event.motion.x * g_MouseScaleX),
                  (int)(event.motion.y * g_MouseScaleY));
    break;

case SDL_EVENT_MOUSE_BUTTON_DOWN:
case SDL_EVENT_MOUSE_BUTTON_UP:
    if (event.button.button == SDL_BUTTON_LEFT ||
        event.button.button == SDL_BUTTON_MIDDLE ||
        event.button.button == SDL_BUTTON_RIGHT)
    {
        /* TW_MOUSE_LEFT/MIDDLE/RIGHT are deliberately 1/2/3, the same values
           as SDL_BUTTON_LEFT/MIDDLE/RIGHT — no mapping table needed. */
        TwMouseButton(event.button.down ? TW_MOUSE_PRESSED : TW_MOUSE_RELEASED,
                      (TwMouseButtonID)event.button.button);
    }
    break;

case SDL_EVENT_MOUSE_WHEEL: {
    static double pos = 0;          /* TwMouseWheel takes an absolute position */
    pos += event.wheel.y;
    TwMouseWheel((int)pos);
    break;
}
```

## 7. Keyboard events

AntTweakBar's key codes derive from SDL **1.2**, so SDL3's `SDLK_*` values still need mapping:

```c
static void HandleKeyDown(const SDL_KeyboardEvent *e, bool *running)
{
    if (e->key == SDLK_ESCAPE) { *running = false; return; }

    int twMod = 0;
    int ctrl = (e->mod & SDL_KMOD_CTRL) != 0;
    if (e->mod & SDL_KMOD_SHIFT) twMod |= TW_KMOD_SHIFT;
    if (ctrl)                    twMod |= TW_KMOD_CTRL;
    if (e->mod & SDL_KMOD_ALT)   twMod |= TW_KMOD_ALT;

    int twKey = 0;
    switch (e->key) {
    case SDLK_BACKSPACE: twKey = TW_KEY_BACKSPACE; break;
    case SDLK_TAB:       twKey = TW_KEY_TAB;       break;
    case SDLK_RETURN:    twKey = TW_KEY_RETURN;    break;
    case SDLK_PAUSE:     twKey = TW_KEY_PAUSE;     break;
    case SDLK_SPACE:     twKey = TW_KEY_SPACE;     break;
    case SDLK_DELETE:    twKey = TW_KEY_DELETE;    break;
    case SDLK_UP:        twKey = TW_KEY_UP;        break;
    case SDLK_DOWN:      twKey = TW_KEY_DOWN;      break;
    case SDLK_RIGHT:     twKey = TW_KEY_RIGHT;     break;
    case SDLK_LEFT:      twKey = TW_KEY_LEFT;      break;
    case SDLK_INSERT:    twKey = TW_KEY_INSERT;    break;
    case SDLK_HOME:      twKey = TW_KEY_HOME;      break;
    case SDLK_END:       twKey = TW_KEY_END;       break;
    case SDLK_PAGEUP:    twKey = TW_KEY_PAGE_UP;   break;
    case SDLK_PAGEDOWN:  twKey = TW_KEY_PAGE_DOWN; break;
    case SDLK_F1:  twKey = TW_KEY_F1;  break;
    case SDLK_F2:  twKey = TW_KEY_F2;  break;
    case SDLK_F3:  twKey = TW_KEY_F3;  break;
    case SDLK_F4:  twKey = TW_KEY_F4;  break;
    case SDLK_F5:  twKey = TW_KEY_F5;  break;
    case SDLK_F6:  twKey = TW_KEY_F6;  break;
    case SDLK_F7:  twKey = TW_KEY_F7;  break;
    case SDLK_F8:  twKey = TW_KEY_F8;  break;
    case SDLK_F9:  twKey = TW_KEY_F9;  break;
    case SDLK_F10: twKey = TW_KEY_F10; break;
    case SDLK_F11: twKey = TW_KEY_F11; break;
    case SDLK_F12: twKey = TW_KEY_F12; break;
    case SDLK_F13: twKey = TW_KEY_F13; break;
    case SDLK_F14: twKey = TW_KEY_F14; break;
    case SDLK_F15: twKey = TW_KEY_F15; break;
    }
    /* Ctrl+letter shortcuts: no text event is delivered for these */
    if (twKey == 0 && ctrl && e->key < 128) twKey = (int)e->key;

    if (twKey != 0) TwKeyPressed(twKey, twMod);
}
```

## 8. Character / text input

SDL3 delivers text as **UTF-8 strings**, while `TwKeyPressed()` wants one code point at a time, so
decode before forwarding:

```c
static void HandleTextInput(const char *utf8)
{
    const unsigned char *s = (const unsigned char *)utf8;
    while (*s != '\0') {
        unsigned int cp = 0;
        int extra = 0;
        if      ((*s & 0x80) == 0x00) { cp = *s;        extra = 0; }
        else if ((*s & 0xE0) == 0xC0) { cp = *s & 0x1F; extra = 1; }
        else if ((*s & 0xF0) == 0xE0) { cp = *s & 0x0F; extra = 2; }
        else if ((*s & 0xF8) == 0xF0) { cp = *s & 0x07; extra = 3; }
        else { ++s; continue; }                 /* invalid leading byte */
        ++s;
        bool valid = true;
        for (int i = 0; i < extra; ++i) {
            if ((*s & 0xC0) != 0x80) { valid = false; break; }
            cp = (cp << 6) | (*s & 0x3F);
            ++s;
        }
        if (valid) TwKeyPressed((int)cp, 0);
    }
}

/* in the event loop */
case SDL_EVENT_TEXT_INPUT:
    HandleTextInput(event.text.text);
    break;
```

> [!IMPORTANT]
> SDL3 does not deliver text events until you call `SDL_StartTextInput(window)`. Without it,
> typing into a value field does nothing.

## 9. Clipboard and cursor

```c
static const char *TW_CALL ClipboardGetCB(void *data)
{
    (void)data;
    static char *text = NULL;
    SDL_free(text);
    text = SDL_GetClipboardText();      /* caller owns it; freed on the next call */
    return text;
}

static void TW_CALL ClipboardSetCB(const char *text, void *data)
{
    (void)data;
    SDL_SetClipboardText(text);
}

static bool g_CursorHidden = false;

static void TW_CALL CursorCB(ETwCursor cursor, const unsigned char *rgba, int hx, int hy, void *data)
{
    (void)rgba; (void)hx; (void)hy; (void)data;

    if (cursor == TW_CURSOR_HIDDEN) { SDL_HideCursor(); g_CursorHidden = true; return; }
    if (g_CursorHidden)             { SDL_ShowCursor(); g_CursorHidden = false; }

    SDL_SystemCursor id = SDL_SYSTEM_CURSOR_DEFAULT;
    switch (cursor) {
    case TW_CURSOR_RESIZE_WE:   id = SDL_SYSTEM_CURSOR_EW_RESIZE;   break;
    case TW_CURSOR_RESIZE_NS:   id = SDL_SYSTEM_CURSOR_NS_RESIZE;   break;
    case TW_CURSOR_RESIZE_NESW: id = SDL_SYSTEM_CURSOR_NESW_RESIZE; break;
    case TW_CURSOR_RESIZE_NWSE: id = SDL_SYSTEM_CURSOR_NWSE_RESIZE; break;
    case TW_CURSOR_MOVE:        id = SDL_SYSTEM_CURSOR_MOVE;        break;
    case TW_CURSOR_HAND:        id = SDL_SYSTEM_CURSOR_POINTER;     break;
    case TW_CURSOR_IBEAM:       id = SDL_SYSTEM_CURSOR_TEXT;        break;
    case TW_CURSOR_CROSS:       id = SDL_SYSTEM_CURSOR_CROSSHAIR;   break;
    case TW_CURSOR_NO:          id = SDL_SYSTEM_CURSOR_NOT_ALLOWED; break;
    default: break;
    }
    SDL_SetCursor(CachedSystemCursor(id));   /* cache these; do not create per call */
}

TwSetClipboardCallback(ClipboardGetCB, ClipboardSetCB, NULL);
TwSetCursorCallback(CursorCB, NULL);
```

The clipboard getter's result only needs to live until the next call — AntTweakBar copies it
immediately — which is why freeing the previous string on entry is safe.

## 10-11. Drawing and resizing each frame

```c
bool running = true;
while (running) {
    SDL_Event event;
    while (SDL_PollEvent(&event)) {
        switch (event.type) {
        case SDL_EVENT_QUIT: running = false; break;
        case SDL_EVENT_WINDOW_PIXEL_SIZE_CHANGED: UpdateSize(window); break;
        case SDL_EVENT_KEY_DOWN: HandleKeyDown(&event.key, &running); break;
        case SDL_EVENT_TEXT_INPUT: HandleTextInput(event.text.text); break;
        /* ...mouse cases from step 6... */
        }
    }

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    RenderScene();              /* your rendering first */
    TwDraw();                   /* GUI on top, last */
    SDL_GL_SwapWindow(window);
}
```

## 12. Shutdown

```c
TwTerminate();                  /* while the GL context is still current */
DestroyCursorCache();           /* your own SDL cursors */
SDL_GL_DestroyContext(ctx);
SDL_DestroyWindow(window);
SDL_Quit();
```

## 13. Build and link

```sh
# macOS
cc -Wall -O2 -DTW_STATIC -Ibuild/macos/include -Iglad/include -Isdl/include \
   app.c glad.o libsdl3.a build/macos/lib/libAntTweakBarC99.a -o app \
   -framework Cocoa -framework IOKit -framework CoreVideo -framework Carbon \
   -framework OpenGL -framework CoreFoundation -framework UniformTypeIdentifiers

# Windows (MinGW): build/windows/ instead of build/macos/
cc ... -luser32 -lgdi32 -lopengl32 -limm32 -lole32 -loleaut32 -luuid \
       -lwinmm -lsetupapi -lversion
```

Using a system SDL3 instead of the vendored build, `pkg-config --cflags --libs sdl3` supplies the
right flags.

> [!NOTE]
> The SDL3 backend is validated on macOS. The Windows link set above is the one `nob.c` uses but has
> not been fully validated; Linux is not yet validated. See `docs/plans/sdl3-backend.md`.

## 14. A complete minimal application

`examples/sdl/Triangle_sdl.c` is the smallest complete SDL3 integration and is the source these
snippets are drawn from. Build and run it with:

```sh
./nob -examples-sdl && ./build/macos/examples/static-sdl/Triangle_sdl   # build/linux/, build/windows/ elsewhere
```

![Result](images/integration-sdl3-result.png)

## 15. Common mistakes

| Symptom | Cause |
|---|---|
| `TwInit()` fails | No current GL context, or the profile does not match the `TwGraphAPI` |
| Bars are half-size, or clicks land in the wrong place | `SDL_GetWindowSize()` used instead of `SDL_GetWindowSizeInPixels()`, or mouse coordinates not scaled |
| Typing does nothing in a value field | `SDL_StartTextInput()` never called |
| Non-ASCII characters are mangled | UTF-8 not decoded before `TwKeyPressed()` |
| Arrow keys, Backspace, Delete do nothing | No `SDLK_*` → `TW_KEY_*` mapping |
| Ctrl+C / Ctrl+V ignored | The `ctrl && key < 128` fallthrough is missing — no text event arrives for those |
| Wheel scrolls erratically | A delta passed to `TwMouseWheel()` instead of an accumulated position |
| Font too small on a HiDPI display | `fontscaling` set after `TwInit()`, where it is ignored |
| Cursor never changes over resize corners | No `TwSetCursorCallback()` installed |
| Clipboard text is garbage or crashes | `SDL_GetClipboardText()` result freed too early, or never freed |
| GUI hidden behind the scene | `TwDraw()` called before your rendering |
| Crash or GPU leak on exit | `TwTerminate()` called after the context was destroyed |
| Memory corruption near a bool variable | `TW_TYPE_BOOL32` bound to a 1-byte `bool` instead of an `int` |

---

*Written against commit `8aaa5f3`. Function and type names are the stable anchor.*
