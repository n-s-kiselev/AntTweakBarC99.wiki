# Architecture

**Purpose:** how the pieces fit together — the layers, who owns what, the three lifecycles
(startup, frame, shutdown), and two worked traces from a public `Tw*` call down to the code that
does the work.

**Source covered:** `src/TwMgr.c`, `src/TwBar.c`, `src/TwGraph.h`, `include/AntTweakBar.h`.

## The mental model

AntTweakBar is a **retained-mode** GUI with an **injected** event model. The application registers
variables once; the library keeps a persistent tree of them per bar and redraws it every frame from
that tree. The library never opens a window, never polls input and never owns a main loop — the
application calls `TwMouseMotion()`, `TwKeyPressed()` and friends when its own toolkit delivers
events, and calls `TwDraw()` once per frame. Everything the library draws goes through one narrow
renderer interface (`ITwGraph`), so the GUI code knows nothing about OpenGL versions, and nothing at
all about GLFW3, SDL3 or SFML3.

Three consequences worth internalizing before reading any code:

- **State lives in globals.** `g_TwMgr` is the current manager; there is no context handle in the
  public API. This is inherited from the original C++ implementation.
- **A "bar" is a window-like object, a "variable" is a row.** Bars own a tree of variables; the tree
  is flattened into a row list each time layout is recomputed.
- **Backend integration is callbacks, not linkage.** Clipboard and cursor shape are supplied by the
  application through `TwSetClipboardCallback()`/`TwSetCursorCallback()`.

## Layers

```mermaid
flowchart TD
    App["Application<br/><i>owns window, GL context, main loop</i>"]
    API["Public API — include/AntTweakBar.h<br/>TwInit · TwNewBar · TwAddVar* · TwDefine<br/>TwMouse* · TwKeyPressed · TwDraw"]
    Mgr["Global manager — CTwMgr (g_TwMgr)<br/><i>TwMgr.c: bar list, z-order, type registries,<br/>event routing, multi-window</i>"]
    Bars["Bars and variables — CTwBar / CTwVar<br/><i>TwBar.c: variable tree, attributes</i>"]
    Work["Layout · Input handling · Drawing<br/><i>TwBar.c: CTwBar_Update, CTwBar_MouseButton, CTwBar_Draw</i>"]
    Graph["Renderer interface — ITwGraph<br/><i>TwGraph.h: function-pointer vtable</i>"]
    GL["TwGraphOpenGL (TW_OPENGL)<br/>TwGraphOpenGLCore (TW_OPENGL_CORE)"]
    Fonts["Fonts — CTexFont<br/><i>TwFonts.c</i>"]

    App -->|"calls"| API
    API --> Mgr
    Mgr --> Bars
    Bars --> Work
    Work --> Graph
    Graph --> GL
    GL -->|"OpenGL via GLAD"| App
    Work -.->|"glyph metrics"| Fonts
    Mgr -.->|"cursor / clipboard callbacks"| App
```

The dotted arrows are the only two ways the library reaches back into the application: glyph
metrics are internal, but cursor shape and clipboard access are delegated outward by design.

## Ownership

```mermaid
flowchart LR
    Wnds["g_Wnds<br/><i>window id → manager</i>"]
    Master["g_TwMasterMgr<br/><i>first manager created</i>"]
    Cur["g_TwMgr<br/><i>current manager</i>"]
    Mgr["CTwMgr"]
    Bars["m_Bars : CTwBar*[]<br/>m_Order : z-order"]
    Enums["m_Enums : CEnum[]<br/>m_Structs : CStruct[]"]
    Graph["m_Graph : ITwGraph*"]
    Bar["CTwBar"]
    Root["m_VarRoot : CTwVarGroup"]
    Tree["CTwVarAtom / CTwVarGroup<br/><i>recursive tree</i>"]
    Hier["m_HierTags : CHierTag[]<br/><i>flattened rows</i>"]

    Wnds --> Mgr
    Master -.->|"is one of"| Mgr
    Cur -.->|"points at"| Mgr
    Mgr --> Bars
    Mgr --> Enums
    Mgr --> Graph
    Bars --> Bar
    Bar --> Root
    Root --> Tree
    Bar --> Hier
```

One `CTwMgr` exists **per window id**, held in the file-scope table `g_Wnds` (`src/TwMgr.c`).
`TwSetCurrentWindow()` (`src/TwMgr.c`) switches `g_TwMgr` to that window's manager, creating one
on first use. `g_TwMasterMgr` (`src/TwMgr.c`) is the one created by `TwInit()` and owns the
process-wide resources (the renderer and the default fonts). Field-by-field detail is in
[[Core-Data-Structures]].

## Startup: `TwInit()`

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Init as "TwInit()"
    participant MgrC as "CTwMgr_Create()"
    participant Fonts as "TwGenerateDefaultFonts()"
    participant Graph as "TwCreateGraph()"
    participant Backend as "TwGraphOpenGL[Core]_Create()"

    App->>Init: TwInit(TW_OPENGL_CORE, NULL)
    Init->>Init: refuse if g_TwMasterMgr != NULL (g_ErrInit)
    Init->>MgrC: create manager for TW_MASTER_WINDOW_ID
    MgrC-->>Init: g_TwMasterMgr
    Init->>Init: CTwWndArray_Set(id, mgr); g_TwMgr = g_TwMasterMgr
    Init->>Fonts: generate default fonts (g_FontScaling)
    Fonts-->>Init: g_DefaultNormalFont → m_CurrentFont
    Init->>Graph: TwCreateGraph(graphAPI)
    Graph->>Backend: create the matching ITwGraph
    Backend-->>Graph: ITwGraph*
    Graph-->>Init: ok
    Init->>Init: TwInitMgr()
    Init-->>App: 1 on success, else TwTerminate() and 0
```

`TwInit()` is at `src/TwMgr.c`. Note the ordering constraint it creates: **font scaling is read
when the fonts are generated**, which is why `TwDefine("GLOBAL fontscaling=…")` must be called
*before* `TwInit()`. Backend selection is the one place the `TwGraphAPI` enum is switched on —
`TwCreateGraph()` (`src/TwMgr.c`) maps `TW_OPENGL` → `TwGraphOpenGL_Create()` and
`TW_OPENGL_CORE` → `TwGraphOpenGLCore_Create()`, and rejects the Direct3D values.

## One frame: `TwDraw()`

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Draw as "TwDraw()"
    participant Graph as "ITwGraph"
    participant Bar as "CTwBar_Draw()"

    App->>App: poll toolkit events
    App->>Draw: TwMouseMotion / TwMouseButton / TwKeyPressed (as they arrive)
    App->>App: render its own scene
    App->>Draw: TwDraw()
    Draw->>Draw: TwFreeAsyncDrawing() — wait for any in-flight draw
    Draw->>Draw: replay held-button autorepeat if the delay elapsed
    Draw->>Draw: skip entirely if window size is 0 (iconified)
    Draw->>Graph: BeginDraw(width, height)
    loop each visible bar, back to front in m_Order
        Draw->>Graph: SetScissor(...) to clip under bars drawn above
        Draw->>Bar: CTwBar_Draw(bar, DRAW_BG / DRAW_CONTENT / DRAW_ALL)
        Bar->>Graph: DrawRect / DrawLine / DrawTriangles / DrawText
    end
    Draw->>Graph: EndDraw()
    Draw-->>App: return
    App->>App: swap buffers
```

`TwDraw()` is at `src/TwMgr.c`. Two details that surprise people: it **mutates state**, because
mouse-button autorepeat is replayed from inside the draw call, and it is a **no-op when the window
size is zero**, so a minimized window costs nothing. Resizing goes through `TwWindowSize()`
(`src/TwMgr.c`), which stores the new size, rebuilds the cached text objects and calls the
backend's `Restore()`.

Two cached structures sit behind a bar's appearance, refreshed on different schedules:

| Structure | Holds | Refreshed |
|---|---|---|
| `CTwBar.m_Style` (`TwStyle`) | font-derived pixel metrics — indentation, content insets, title height, RotoSlider geometry | bar creation and font change only |
| `CTwBar.m_Layout` (`TwBarLayout`) | derived content bounds and row height, in absolute screen coordinates | each `CTwBar_Update()` |

Neither is recomputed per frame. See [[Style-and-Theming]] and [[Widgets-and-Layout]].

## Shutdown: `TwTerminate()`

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Term as "TwTerminate()"
    participant Wnds as "g_Wnds entries"
    participant Graph as "ITwGraph"

    App->>Term: TwTerminate()
    Term->>Term: TwFreeAsyncDrawing()
    loop every registered window manager
        Term->>Wnds: m_Terminating = true
        Term->>Wnds: TwDeleteAllBars(); free cached text objects
        Term->>Wnds: CTwMgr_Destroy() for every non-master manager
    end
    Term->>Graph: m_Graph->Shut()
    Term->>Graph: TwGraph_Destroy()
    Term->>Term: TwDeleteDefaultFonts()
    Term->>Term: CTwMgr_Destroy(g_TwMasterMgr)
    Term->>Term: g_TwMgr = g_TwMasterMgr = NULL; g_Wnds.count = 0
    Term-->>App: 1
```

`TwTerminate()` is at `src/TwMgr.c`.

> [!WARNING]
> `TwTerminate()` releases OpenGL objects through the backend, so it must run **while the GL context
> is still current** — before `glfwTerminate()` / `SDL_GL_DestroyContext()`. Tearing the context down
> first leaks the library's textures and buffers and can crash in the driver.

## Worked trace 1 — an input event

What actually happens when the application forwards a mouse move:

```text
TwMouseMotion(x, y)                       src/TwMgr.c   public entry point
└─ TwMouseEvent(TW_MOUSE_MOTION, ...)     src/TwMgr.c   shared mouse path
   ├─ reject if g_TwMgr or m_Graph is NULL
   ├─ record g_TwMgr->m_LastMouseX / m_LastMouseY
   └─ walk bars in m_Order, front-most first
      └─ CTwBar_MouseMotion(bar, x, y)    src/TwBar.c   per-bar hit test
         ├─ update highlight / hover row
         ├─ advance an active drag (move, resize, slider, RotoSlider, edit)
         └─ return "handled" to stop the walk
```

`TwMouseButton()` and `TwMouseWheel()` join the same `TwMouseEvent()` path and additionally promote
the handling bar with `TwSetTopBar()`. Keyboard input takes a sibling route: `TwKeyPressed()`
(`src/TwMgr.c`) normalizes the key through `TranslateKey()` (`src/TwMgr.c`) and then makes
three dispatch passes — the bar under the mouse, then non-minimized bars in z-order, then minimized
ones. Full detail in [[Input-and-Event-Handling]].

## Worked trace 2 — declaring a variable

Every variable-adding entry point converges on one internal function, which then hands the work to
the definition-string parser:

```text
TwAddVarRW(bar, "Count", TW_TYPE_INT32, &count, " min=1 max=100 ")
                                          src/TwMgr.c
└─ AddVar(...)                            src/TwMgr.c
   ├─ build the CTwVarAtom (or a struct proxy group) and set type defaults
   ├─ append it to bar->m_VarRoot.m_Vars
   └─ if a def string was given, synthesize `bar`/`name` def and call:
      └─ TwDefine(" `Bar`/`Count` min=1 max=100 ")   src/TwMgr.c
         ├─ ParseToken()             tokenize name / attrib pairs
         ├─ GetBarVarFromString()    src/TwMgr.c  resolve bar + var
         ├─ BarVarHasAttrib()        src/TwMgr.c  attribute name → id
         └─ BarVarSetAttrib()        src/TwMgr.c  apply the value
            └─ CTwVar_SetCommonAttrib() src/TwBar.c shared per-variable attributes
```

This is why `TwAddVarRW(..., def)` and a later `TwDefine()` behave identically — they are the same
code path. The parser is covered in [[Type-System-and-Variable-Storage]], the attribute vocabulary
in [[Variable-Parameters-Reference]].

## Global state

The library keeps process-wide state rather than handing the application a context object:

| Global | Where | What it is |
|---|---|---|
| `g_TwMgr` | `src/TwMgr.c` | The **current** manager — every internal function reads it |
| `g_TwMasterMgr` | `src/TwMgr.c` | The manager created by `TwInit()`; owns renderer and fonts |
| `g_Wnds` | `src/TwMgr.c` | window id → manager table, for multi-window applications |
| `g_DefaultSmallFont` … | `src/TwFonts.c` | The shared bitmap fonts |
| `g_ErrorHandler`, `g_BreakOnError` | `src/TwMgr.c` | Error reporting installed by `TwHandleErrors()` |

This is inherited from the C++ original and was kept deliberately by the C99 rewrite, since changing
it would break the public API. Practical implications: **the library is not thread-safe**, only one
`TwInit()` may be live at a time, and multi-window support works by *switching* `g_TwMgr` rather
than by passing a handle.

## Asynchronous drawing

`ITwGraph` exposes an `IsDrawing()` predicate, and `TwFreeAsyncDrawing()` (`src/TwMgr.c`) spins
— sleeping 1 ms at a time, for at most 0.25 s — until the backend reports that it has finished. Both
`TwDraw()` and `TwTerminate()` call it first. Neither shipped OpenGL backend draws asynchronously,
so in practice this is a guard inherited from the Direct3D-era design; it matters only if a new
backend defers work to another thread. See [[Rendering-and-Text]].

## Where to go next

- [[Core-Data-Structures]] — the structs named above, field by field
- [[Widgets-and-Layout]] — how the variable tree becomes rows and pixels
- [[Rendering-and-Text]] — `ITwGraph` and the two OpenGL backends
- [[Input-and-Event-Handling]] — the full dispatch rules
- [[Naming-Conventions-and-C99-Patterns]] — why the code looks the way it does

---

*Written against commit `8aaa5f3`. Function and type names are the stable anchor.*
