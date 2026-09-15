# Input and Event Handling

**Purpose:** how mouse and keyboard events reach the right widget — the injection contract, the
dispatch rules, the key-code lineage that trips people up, and the cursor/clipboard indirection.

**Source covered:** `src/TwMgr.c` (`TwMouseEvent`, `TwKeyPressed`, `KeyPressed`, `TranslateKey`,
cursor/clipboard dispatch), `src/TwBar.c` (`CTwBar_MouseButton`, `CTwBar_MouseMotion`,
`CTwBar_KeyPressed`, edit-in-place), `src/TwEventGLFW.c`, `include/AntTweakBar.h`.

## The contract: you inject, the library reacts

AntTweakBar has no event loop and never polls. The application owns the loop and calls in:

| Function | When to call it |
|---|---|
| `TwMouseMotion(x, y)` | pointer moved — coordinates in **framebuffer pixels**, origin top-left |
| `TwMouseButton(action, button)` | button pressed or released |
| `TwMouseWheel(pos)` | wheel moved — an **absolute accumulated position**, not a delta |
| `TwKeyPressed(key, modifiers)` | a key that should reach the GUI |
| `TwKeyTest(key, modifiers)` | ask whether a key *would* be handled, without handling it |
| `TwWindowSize(w, h)` | window/framebuffer resized |

Each returns non-zero when AntTweakBar consumed the event, which is the application's signal to skip
its own handling:

```c
static void mousebuttonCallback(GLFWwindow *w, int button, int action, int mods)
{
    if( TwEventMouseButtonGLFW(button, action) ) return;   /* GUI took it */
    /* ...application's own handling... */
}
```

> [!IMPORTANT]
> `TwMouseWheel()` takes a running total. Toolkits report wheel *deltas*, so the application must
> accumulate: keep a `static double pos; pos += yoffset; TwMouseWheel((int)pos);`

## Mouse dispatch

```mermaid
flowchart TD
    A["TwMouseButton / TwMouseMotion / TwMouseWheel"]
    B["TwMouseEvent()<br/><i>shared path, TwMgr.c</i>"]
    C{"initialised?<br/>window size > 0?"}
    D["TwFreeAsyncDrawing()"]
    E["update m_LastMouseX / m_LastMouseY<br/><i>TW_MOUSE_NOMOTION keeps the old value</i>"]
    F["record autorepeat state on press"]
    G["walk bars in m_Order, front-most first"]
    H["CTwBar_MouseButton / MouseMotion / MouseWheel"]
    I{"handled?"}
    J["TwSetTopBar(bar)<br/><i>promote on press</i>"]
    K["return 1 — application skips its own handling"]
    L["return 0 — event was not for the GUI"]

    A --> B --> C
    C -->|no| L
    C -->|yes| D --> E --> F --> G --> H --> I
    I -->|yes| J --> K
    I -->|no, try next bar| G
    I -->|no bars left| L
```

Points that matter in practice:

- **A bar being dragged keeps the event.** If a drag is in progress the owning bar is consulted
  first, so releasing the button outside the bar still ends the drag correctly.
- **Front-most first.** The walk runs `m_Order` backwards (`i = count-1 … 0`), the reverse of the
  drawing order, so the visually topmost bar gets first refusal.
- **Pressing promotes.** A bar that handles a press is moved to the top with `TwSetTopBar()`.
- **`TW_MOUSE_NOMOTION`** lets a button event reuse the last known position instead of supplying one.
- **Autorepeat is recorded here but replayed in `TwDraw()`** — holding an increment button repeats
  because each frame re-injects the press once the delay has elapsed.

Inside a bar, `CTwBar_MouseButton()` hit-tests in order: title bar (move / iconify / font / help
buttons), resize corners, the column separator, the scrollbar, then the row under the cursor, and
within a row the increment/decrement buttons, the rotoslider button, the fold handle, the slider
area or the value field. Whichever it lands on sets the corresponding drag flag (`m_MouseDragTitle`,
`m_MouseDragResizeLR`, `m_MouseDragValWidth`, `m_MouseDragScroll`, `m_MouseDragVar`,
`m_MultilineScrollDragVar`, …) plus `m_MouseDrag`, and `CTwBar_MouseMotion()` then interprets
movement according to whichever flag is set.

## Keyboard dispatch

`TwKeyPressed(key, modifiers)` calls the internal `KeyPressed()`, which normalises the key with
`TranslateKey()` and then makes **three passes** over the bars, stopping at the first that handles it:

1. the bar **under the mouse pointer** (or the popup bar, if one is open);
2. all visible, non-minimised bars, front-most first;
3. minimised bars, front-most first.

`TwKeyTest()` runs the identical dispatch with a test-only flag, letting an application ask "would
the GUI consume this key?" before deciding to handle it itself.

`TranslateKey()` handles two normalisations:

- **Ctrl + letter case folding**, taking Caps Lock into account, so `Ctrl+A` and `Ctrl+a` behave the
  same;
- **keypad translation** for the SDL 1.2 keypad range (256–272): with Num Lock on, `SDLK_KP0…9`
  become `'0'…'9'`; with it off they become `TW_KEY_INSERT`, `TW_KEY_END`, `TW_KEY_DOWN` and so on,
  while `KP_DIVIDE`/`MULTIPLY`/`MINUS`/`PLUS`/`PERIOD`/`ENTER`/`EQUALS` map to their character or
  special-key equivalents.

After dispatch the manager also feeds the key into the help bar's "keys pressed" display.

## Key, modifier and button codes — the SDL lineage

This is the single most common integration mistake, so it is worth being explicit: **AntTweakBar's
constants are SDL 1.2's**, inherited from the original library.

| Constant group | Value source | Consequence |
|---|---|---|
| `TW_KEY_UP`, `TW_KEY_DOWN`, … (273+) | SDL 1.2 `SDLK_*` | Neither GLFW3 nor SDL3 key codes match; the application must translate |
| `TW_KEY_BACKSPACE`, `TAB`, `RETURN`, `ESCAPE`, `SPACE`, `DELETE` | ASCII control codes | These happen to be portable |
| `TW_KMOD_SHIFT`, `CTRL`, `ALT`, `META` | SDL modifier bits | Build the mask yourself from the toolkit's own modifier flags |
| `TW_MOUSE_LEFT/MIDDLE/RIGHT` = 1/2/3 | `SDL_BUTTON_*` | SDL3 passes straight through; GLFW3's 0/1/2 do **not** — but the GLFW helper converts |

Printable characters are passed as their character code, so text input is forwarded from the
toolkit's character/text event, not from raw key events.

## The GLFW helpers, and their limits

`src/TwEventGLFW.c` is the only event-translation helper shipped in the library. It is compiled
against `src/MiniGLFW.h`, a private stand-in holding **GLFW 2 era** constants, because the library
must build without GLFW installed.

| Helper | Safe with GLFW3? | Why |
|---|---|---|
| `TwEventMouseButtonGLFW(button, action)` | **Yes** | GLFW3 kept GLFW2's values: buttons 0/1/2, `GLFW_PRESS`=1, `GLFW_RELEASE`=0 |
| `TwEventMousePosGLFW(x, y)` | **Yes** | A macro aliasing `TwMouseMotion()` |
| `TwEventMouseWheelGLFW(pos)` | **Yes** | A macro aliasing `TwMouseWheel()` |
| `TwEventKeyGLFW(key, action)` | **No** | Expects GLFW2 key codes (`GLFW_KEY_ESC` = 257); GLFW3's `GLFW_KEY_ESCAPE` is 256 and the rest differ |
| `TwEventCharGLFW(char, action)` | **No** | Same heritage, and GLFW3's char callback has a different signature |

> [!WARNING]
> Do not wire `TwEventKeyGLFW()`/`TwEventCharGLFW()` to GLFW3 callbacks — the codes silently
> disagree, so some keys do nothing and others do the wrong thing. Translate `GLFW_KEY_*` to
> `TW_KEY_*` yourself and call `TwKeyPressed()`. Every shipped GLFW3 example does exactly this; see
> [[Integration-Guide-GLFW3]].

There is **no** SDL equivalent — `TwEventSDL*.c` was not ported. SDL3 applications translate their
own events and call `TwKeyPressed()`/`TwMouseButton()`/`TwMouseMotion()`/`TwMouseWheel()` directly,
which is straightforward because the mouse button numbering already matches. See
[[Integration-Guide-SDL3]].

## Edit-in-place

Clicking a value field starts the in-place text editor, whose state is `CTwBar.m_EditInPlace`
(`CEditInPlace`): the edited atom, the working `sds` string, caret and selection positions, the
horizontal scroll offset (`m_FirstChar`), and `m_DesiredX`, which remembers the pixel column so
repeated Up/Down presses in a multiline field do not drift.

`CTwBar_EditInPlaceKeyPressed()` handles the editing keys; `CTwBar_EditInPlaceEnd(commit)` either
writes the parsed value back to the variable or discards it. Starting an edit anywhere else, or
clicking away, ends the current one — `CTwBar_StopEditInPlace()`.

## Clipboard

Copy and paste inside an edit field go through `CTwBar_EditInPlaceGetClipboard()` /
`SetClipboard()`, which call `CTwMgr_GetClipboard()` / `CTwMgr_SetClipboard()`. Those dispatch to
whatever the application installed with `TwSetClipboardCallback()`:

```c
typedef const char *(TW_CALL *TwClipboardGetCB)(void *clientData);
typedef void        (TW_CALL *TwClipboardSetCB)(const char *text, void *clientData);
TwSetClipboardCallback(getCB, setCB, clientData);
```

If no callback is installed the library falls back to a private per-bar buffer
(`CEditInPlace.m_Clipboard`), so copy/paste still works *within* AntTweakBar but does not reach the
desktop clipboard. The getter's result only needs to stay valid until the next call — the library
copies it immediately, matching `glfwGetClipboardString()`'s contract.

On X11 there is one extra piece: `TwHandleX11SelectionRequest(xevent)` answers `CLIPBOARD`/`PRIMARY`
selection requests with the last copied text, and must be called from the application's own X11
event loop. The library no longer ships a `TwEventX11()`.

## Cursor shapes

When the pointer is over a resize corner, a slider, a draggable title or an active RotoSlider, the
library asks for a cursor shape through `CTwMgr_SetCursor()`, which dispatches to the callback
installed by `TwSetCursorCallback()`:

```c
typedef void (TW_CALL *TwCursorCB)(ETwCursor cursor, const unsigned char *rgba32x32,
                                   int hotX, int hotY, void *clientData);
```

`ETwCursor` is semantic — `TW_CURSOR_ARROW`, `TW_CURSOR_MOVE`, `TW_CURSOR_RESIZE_WE`,
`TW_CURSOR_RESIZE_NS`, `TW_CURSOR_RESIZE_NESW`, `TW_CURSOR_RESIZE_NWSE`, `TW_CURSOR_HELP`,
`TW_CURSOR_HAND`, `TW_CURSOR_CROSS`, `TW_CURSOR_UPARROW`, `TW_CURSOR_NO`, `TW_CURSOR_IBEAM`,
`TW_CURSOR_CUSTOM`, `TW_CURSOR_HIDDEN` — so the application maps each to its own toolkit's cursor.

Two behaviours to know:

- **`TW_CURSOR_HIDDEN`** is requested while a RotoSlider drag is active; the next non-hidden request
  means "show it again".
- **`TW_CURSOR_CUSTOM`** is never requested by the library itself, so the bitmap parameters are
  always `NULL`/0/0 in practice.

> [!WARNING]
> There is **no native cursor fallback**. The per-platform cursor code was deleted rather than
> ported during the C99 rewrite, so if no callback is installed the cursor simply never changes.
> (The comment in `include/AntTweakBar.h` claiming native behaviour is preserved is stale.)

## Multi-window input

Every event is routed to whichever manager `g_TwMgr` currently points at. In a multi-window
application, call `TwSetCurrentWindow(id)` before injecting events for that window, so they reach
that window's own bars. See [[Architecture]].

---

*Written against commit `902b9f3`. Function and constant names are the stable anchor.*
