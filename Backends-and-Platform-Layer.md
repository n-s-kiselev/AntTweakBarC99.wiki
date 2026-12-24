# Backends and Platform Layer

**Purpose:** what "backend" means in this project, where the boundary between the library and the
application actually sits, what is vendored and how each piece is built, and the exact compile/link
requirements per backend and platform.

**Source covered:** `nob.c`, `src/TwEventGLFW.c`, `src/MiniGLFW.h`, `vendor/`, `examples/`,
`include/AntTweakBar.h`.

## Two different meanings of "backend"

The word is used for two unrelated things in this codebase, and keeping them apart avoids a lot of
confusion:

| Kind | Chosen by | Implemented in | Covered in |
|---|---|---|---|
| **Graphics backend** — how pixels are produced | `TwInit(TW_OPENGL \| TW_OPENGL_CORE, …)` | `src/TwOpenGL.c`, `src/TwOpenGLCore.c` behind `ITwGraph` | [[Rendering-and-Text]] |
| **Windowing/event backend** — who owns the window, the loop and the input | the **application**, not the library | `examples/glfw/`, `examples/sdl/`, `examples/sfml/` | this page |

Only the first is inside the library. The second is entirely the application's business.

## The boundary

```mermaid
flowchart TB
    subgraph App["Application — owns window, GL context, main loop"]
        Toolkit["GLFW3 / SDL3 / SFML3<br/><i>or anything else</i>"]
        Glue["Event translation<br/>clipboard + cursor callbacks"]
    end
    subgraph Lib["libAntTweakBarC99 — links none of the three toolkits"]
        API["Public Tw* API"]
        Core["CTwMgr · CTwBar · CTwVar<br/>layout · input logic"]
        Graph["ITwGraph → OpenGL"]
        Helper["TwEventGLFW.c<br/><i>optional GLFW2-era helpers</i>"]
    end
    subgraph Vend["vendor/ — build-time only"]
        GLAD["GLAD<br/><i>compiled into the library</i>"]
        SDS["sds<br/><i>compiled into the library</i>"]
        Toolkits["GLFW3 · SDL3 · SFML3<br/><i>examples only</i>"]
    end

    Toolkit -->|"raw events"| Glue
    Glue -->|"TwMouse* · TwKeyPressed · TwWindowSize"| API
    API --> Core --> Graph
    Graph -->|"GL calls"| Toolkit
    Core -.->|"TwSetCursorCallback<br/>TwSetClipboardCallback"| Glue
    GLAD --> Graph
    SDS --> Core
    Toolkits -.->|"linked by examples, not by the library"| App
    Helper -.->|"optional"| Glue
```

> [!IMPORTANT]
> The library links against **none** of GLFW3, SDL3 or SFML3. It reaches the outside world only
> through events the application injects and through the two callbacks it may install. That is why
> the same `libAntTweakBarC99.a` works with any toolkit, and why `./nob` needs no backend flag.

## What the application must provide

| Responsibility | How |
|---|---|
| A current OpenGL context before `TwInit()` | the toolkit's own context creation |
| Window size in framebuffer pixels | `TwWindowSize()` on resize and once at startup |
| Mouse and keyboard events | `TwMouseMotion()`, `TwMouseButton()`, `TwMouseWheel()`, `TwKeyPressed()` |
| Character/text input | `TwKeyPressed()` with the character code |
| Cursor shapes (optional) | `TwSetCursorCallback()` — without it the cursor never changes |
| System clipboard (optional) | `TwSetClipboardCallback()` — without it copy/paste works only inside the GUI |
| Calling `TwDraw()` once per frame | after the application's own rendering, before buffer swap |

## The GLFW event helpers

`src/TwEventGLFW.c` is the only event-translation code inside the library, kept for backward
compatibility. It compiles against `src/MiniGLFW.h`, a private header holding **GLFW 2 era**
constants so the library builds without GLFW installed.

| Helper | With GLFW3 | Notes |
|---|---|---|
| `TwEventMouseButtonGLFW()` | ✅ safe | GLFW3 kept the old values (buttons 0/1/2, press 1, release 0) |
| `TwEventMousePosGLFW()` | ✅ safe | macro → `TwMouseMotion()` |
| `TwEventMouseWheelGLFW()` | ✅ safe | macro → `TwMouseWheel()` |
| `TwEventKeyGLFW()` | ❌ **unsafe** | GLFW2 key codes (`GLFW_KEY_ESC` = 257) ≠ GLFW3's (`GLFW_KEY_ESCAPE` = 256) |
| `TwEventCharGLFW()` | ❌ **unsafe** | same heritage; GLFW3's char callback also has a different signature |

Defining `GLFW_CDECL` before including the header selects `…GLFWcdecl` variants with the cdecl
calling convention — relevant only on Windows with a GLFW build that uses cdecl.

There is no SDL or SFML equivalent: `TwEventSDL*.c`, `TwEventGLUT.c`, `TwEventSFML.cpp`,
`TwEventX11.c` and their `Mini*.h` headers were deleted rather than ported. Applications translate
their own events, which is a dozen lines — see the integration guides.

## Per-backend status

| Backend | Examples | Language | Validated on |
|---|---|---|---|
| **GLFW3** | `examples/glfw/` (13) | C99, except `Advanced_cpp_glfw.cpp` | Linux, macOS, Windows/MinGW |
| **SDL3** | `examples/sdl/` (13) | C99, except `Advanced_cpp_sdl.cpp` | macOS and Windows (MinGW); Linux not yet built or tested |
| **SFML3** | `examples/sfml/` (13) | **all C++** — SFML has no C API | macOS and Windows (MinGW); Linux not yet built or tested |

The unvalidated combinations are marked as such in `nob.c` itself, which fails with a clear message
rather than producing a broken build.

## Vendored dependencies

Nothing is downloaded at build time; a fresh clone builds offline. This section covers *how* each
dependency is built — the [README](https://github.com/n-s-kiselev/AntTweakBarC99#how-to-build) is
the place for build commands and supported-platform statements.

| Dependency | Consumed by | Built as |
|---|---|---|
| **GLAD** (`vendor/glad/`) | library **and** examples | `glad.c`, compiled twice — once into the library (its own private function pointers, loaded by `gladLoadGL()` in the core renderer) and once more as `GLAD_OBJ` for the examples |
| **sds** (`vendor/sds/`) | library | `sds.c`, compiled into the library |
| **GLFW3** (`vendor/glfw/`) | GLFW examples | unity build of `vendor/glfw/glfw_unity.c` → `GLFW_OBJ` |
| **SDL3** (`vendor/sdl/`) | SDL examples | per-file compilation of a common source list plus a per-platform one (`sdl_sources_macos[]` / `sdl_sources_win32[]`) → `libsdl3_vendored.a`, using this project's own trimmed `vendor/sdl/config/SDL_build_config.h` (video + events + GL only; audio, joystick, haptic, sensor, camera, GPU and dialog compiled out) |
| **SFML3** (`vendor/sfml/`) | SFML examples | C++ sources → `SFML_OBJ`, from `sfml_unity.mm` on macOS but `sfml_unity_windows.cpp` on Windows, because MinGW GCC has no Objective-C++ front end |
| **nob.h** (`vendor/nob/`) | the build itself | header-only, used by `nob.c` |

> [!NOTE]
> SDL3 objects and the resulting archive are deliberately **not** deleted after a build, unlike
> GLAD's and GLFW's single objects: recompiling ~140 SDL3 sources on every run would make
> incremental builds far slower. `./nob -clean` removes them.

## Compile and link matrix

Common to every example: `-Wall -O2 -Iinclude/ -Ivendor/glad/include/`, plus `GLAD_OBJ`, plus the
library. Static links add `-DTW_STATIC`; `-dynamic` omits it so that `TW_API` keeps its default
(`__declspec(dllimport)` on Windows) — which is exactly right for calling into the shared library.

The compiler driver is chosen per source: `cc` for C99 examples, `c++` only for the `Advanced_cpp_*`
and SFML sources. (Linking C99 examples through the C++ driver would silently compile them as C++.)

| Backend | Include flags | macOS frameworks | Windows libs | Linux libs |
|---|---|---|---|---|
| **GLFW3** | `-Ivendor/glfw/include/` | `Cocoa`, `IOKit`, `CoreVideo`, `OpenGL` | `-lopengl32 -lgdi32` | `-lGL -lX11 -ldl -lpthread` |
| **SDL3** | `-Ivendor/sdl/include/` | `Cocoa`, `IOKit`, `CoreVideo`, `Carbon`, `OpenGL`, `CoreFoundation`, `UniformTypeIdentifiers` | `-luser32 -lgdi32 -lopengl32 -limm32 -lole32 -loleaut32 -luuid -lwinmm -lsetupapi -lversion` | not yet built or tested |
| **SFML3** | SFML include dirs, `-DSFML_STATIC` (all platforms) | `Foundation`, `AppKit`, `IOKit`, `Carbon`, `OpenGL` | `-lopengl32 -lgdi32 -luser32 -lwinmm -lole32` | not yet built or tested |

On Linux the GLFW link set is deliberately minimal: `-lXrandr`, `-lXi` and `-lXxf86vm` are **not**
linked because GLFW `dlopen`s those X11 extensions at runtime and degrades gracefully without them —
hard-linking would break builds on distros that no longer package the legacy ones.

## Embedding the library in your own build

You do not need `nob.c` to *use* the library. The requirements are:

1. `include/AntTweakBar.h` on the include path (or `build/<os>/include/`, where `<os>` is `linux`,
   `macos` or `windows`).
2. Link `build/<os>/lib/libAntTweakBarC99.a` (define `TW_STATIC`) or the shared library (do not define it).
3. An OpenGL loader in your application for your own GL calls — the library carries its own private
   GLAD copy for its internal use, so the two do not conflict.
4. Your toolkit of choice, linked by you. The library adds no toolkit dependency.

On Windows the shared library is self-contained: there is no companion DLL and no extra import
library beyond `libAntTweakBarC99.dll.a`, because the library never reaches the clipboard or cursor
natively.

## Adding a new windowing backend

There is nothing to add to the library. Write the translation in your application:

1. create a window and GL context, then `TwInit()`;
2. call `TwWindowSize()` with the framebuffer size at startup and on resize;
3. forward mouse motion, buttons and wheel (accumulated) and keys, mapping to `TW_KEY_*`/`TW_KMOD_*`;
4. forward character input as `TwKeyPressed(codepoint, 0)`;
5. optionally install the cursor and clipboard callbacks;
6. call `TwDraw()` each frame and `TwTerminate()` before destroying the context.

Adding a `TwEventXxx.c` to `src/` is usually the wrong move: it would pull a toolkit dependency into
a library that is deliberately free of them. See [[Extending-AntTweakBar]].

---

*Written against commit `8aaa5f3`. Function and type names are the stable anchor.*
