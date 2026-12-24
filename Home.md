# AntTweakBarC99

**AntTweakBarC99** is a C99 rewrite of [AntTweakBar](https://anttweakbar.sourceforge.io/doc/)
(ATB), the small GUI library by Philippe Decaudin that lets a graphics application expose its
variables as interactive tweak bars. This fork keeps ATB's public `Tw*` API and its visual style,
but replaces the original C++ implementation with strict C99, targets modern OpenGL alongside the
legacy compatibility profile, and ships vendored GLFW3, SDL3, SFML3 and raylib examples that build
with a single C compiler and no external build system. It also extends what a bar can do: new
widgets (an XY plot and a colour picker), new label and value alignment options, edge snapping
between bars, a reworked RotoSlider and a scalable TrueType font — see the table below.

![AntTweakBarC99](images/home-hero.png)

## What is different from legacy AntTweakBar

| Change | Why it matters |
|---|---|
| Implementation is strict **C99** | No C++ runtime, no exceptions, no virtual dispatch; the library is plain C that any C99 toolchain can build |
| **OpenGL Core Profile** renderer (`TW_OPENGL_CORE`) | Works with modern 3.3/4.1 core contexts, not only the compatibility profile |
| **Clipboard via a callback** (`TwSetClipboardCallback()`) | The library no longer reaches the system clipboard itself, so it needs no toolkit linkage and no companion DLL on Windows |
| **Cursor shapes via a callback** (`TwSetCursorCallback()`) | Toolkits that own the cursor (GLFW3's Cocoa backend, for one) stay authoritative instead of fighting the library |
| **New layout parameters** `full_width`, `align_left`, `align_right`, `valuealign` | Per-widget control of both columns: span the full width, right-align a label with direction-aware ellipsis, or place a value left, centred or right |
| **Bar-wide alignment** `labelalign`, `valuealign` | Align every label or value in a bar with one `TwDefine` |
| **Edge snapping** `snapdistance`, `snap` | A bar dragged or resized by a corner is pulled flush to a nearby window edge or another bar, corner to corner when it already touches it; the title's **U** button turns it off per bar |
| **Reworked RotoSlider** | A thin ring with a progress arc (yellow towards min, violet towards max) that tracks direction past 180°, bound ticks when the range fits in one turn, and a disc in place of the hidden cursor. It scales with the font; `rotosteps` sets the steps per turn |
| **XY plot widget** `TW_TYPE_PLOTXY` | Plots the application's points (x, y), joined in order by lines, live, over several full-width rows: pan, zoom, per-axis autoscale and bound locks with the mouse, and the nearest point's coordinates under the cursor |
| **Colour picker widget** `TW_TYPE_COLORPICKER` | Picks a `float[4]` RGBA colour by eye: a hue strip over a saturation × value square, an optional alpha strip, and an editable hex code |
| **Embedded TrueType font** | Every font is rasterized from one Rubik face, so text and button glyphs stay sharp at any size and `fontscaling` |
| **Single `nob.c` build** | One script, one C compiler — no Makefiles, CMake or Visual Studio projects |
| `TW_TYPE_STDSTRING` **removed** | `std::string` cannot be named in a C99 header; `TW_TYPE_CDSTRING` covers dynamic strings |

The [README](https://github.com/n-s-kiselev/AntTweakBarC99#readme) carries the canonical feature
summary, build instructions and supported-platform statement; this wiki explains how each feature
works and how the implementation is put together.

![Reworked RotoSlider](images/home-feature-rotoslider.png)

*The reworked RotoSlider: a thin ring with a progress arc and bound ticks, and a disc in place of
the hidden cursor. See [[Widget-Gallery-and-RotoSlider]].*

![Label alignment and full width](images/home-feature-alignment.png)

*`align_right` and `full_width` in a single bar, alongside default left-aligned rows. See
[[Variable-Parameters-Reference]].*

## A taste of the API

```c
#include <AntTweakBar.h>

float   bgColor[3] = { 0.1f, 0.2f, 0.4f };
int     count      = 10;
int     wireframe  = 0;   /* TW_TYPE_BOOL32 needs 4-byte storage - not C99 `bool` */

TwInit(TW_OPENGL_CORE, NULL);           /* after the GL context exists */
TwWindowSize(fbWidth, fbHeight);        /* framebuffer pixels, not logical size */

TwBar *bar = TwNewBar("Settings");
TwAddVarRW(bar, "Background", TW_TYPE_COLOR3F, bgColor, " group='Scene' ");
TwAddVarRW(bar, "Count",      TW_TYPE_INT32,   &count,  " min=1 max=100 step=1 ");
TwAddVarRW(bar, "Wireframe",  TW_TYPE_BOOL32,  &wireframe, " key=w ");

/* per frame, after your own drawing: */
TwDraw();
```

## Where to go

**New here?** Start with [[Getting-Started]], then the guide for your toolkit.

### Using the library

| Page | What it covers |
|---|---|
| [[Getting-Started]] | A complete first-bar program, and how to compile it against the library |
| [[Widget-Gallery-and-RotoSlider]] | What each variable type looks like, and how the RotoSlider works |
| [[Variable-Parameters-Reference]] | Every variable parameter — `min`, `max`, `label`, `full_width`, `align_right`, `lines`, … |
| [[Bar-Parameters-Reference]] | Every bar parameter, plus the `GLOBAL` settings |

### API reference

| Page | What it covers |
|---|---|
| [[API-Reference-Bars-and-Variables]] | Creating bars, adding and removing variables, `TwGetParam`/`TwSetParam` |
| [[API-Reference-Types-and-Custom-Types]] | The type system, custom enums and structures |
| [[API-Reference-Management-and-Events]] | Init, draw, window size, input injection, errors, callbacks |

### Integrating into your application

| Page | What it covers |
|---|---|
| [[Integration-Guide-GLFW3]] | Complete GLFW3 integration, including the key mapping GLFW3 needs |
| [[Integration-Guide-SDL3]] | Complete SDL3 integration, including UTF-8 text input |

### Understanding the implementation

| Page | What it covers |
|---|---|
| [[Source-Code-Organization]] | What every file is and does; what is deliberately absent |
| [[Architecture]] | Layers, ownership, the three lifecycles, and traces from `Tw*` calls to their implementation |
| [[Naming-Conventions-and-C99-Patterns]] | Naming rules, and how every C++ construct was translated to C99 |
| [[Core-Data-Structures]] | `CTwMgr`, `CTwBar`, `CTwVar` and friends, field by field |
| [[Type-System-and-Variable-Storage]] | `TwType` ids, registries, and the definition-string pipeline |
| [[Widgets-and-Layout]] | How the variable tree becomes rows, columns and pixels |
| [[Style-and-Theming]] | The per-bar style context, font-derived metrics, and the planned theme API |
| [[Rendering-and-Text]] | The `ITwGraph` backend interface, both GL renderers, fonts |
| [[Input-and-Event-Handling]] | Mouse and keyboard dispatch, clipboard and cursor |
| [[Backends-and-Platform-Layer]] | GLFW3 / SDL3 / SFML3, vendoring, build and link requirements |

### Contributing

| Page | What it covers |
|---|---|
| [[Extending-AntTweakBar]] | Add a parameter, a type, a widget or a backend — with a worked example |

## Things that surprise people

A short list of the traps documented across this wiki — each one links to the page that explains it:

- `TwWindowSize()` takes **framebuffer pixels**, not logical window units ([[API-Reference-Management-and-Events]]).
- `TwDefine("GLOBAL fontscaling=…")` works **only before `TwInit()`** ([[Bar-Parameters-Reference]]).
- `TW_TYPE_BOOL32` needs a 4-byte `int` — binding a C99 `bool` corrupts memory ([[API-Reference-Types-and-Custom-Types]]).
- `TwEventKeyGLFW()` uses GLFW **2** key codes and must not be used with GLFW3 ([[Integration-Guide-GLFW3]]).
- `TwMouseWheel()` takes an **accumulated position**, not a delta ([[Input-and-Event-Handling]]).
- `TwTerminate()` must run **before** the GL context is destroyed ([[Architecture]]).
- Without `TwSetCursorCallback()` the cursor never changes — there is no native fallback ([[Input-and-Event-Handling]]).

## About this wiki

Pages describe the implementation as of the commit named in each page's footer. Source references
name a **file and a function or type**, never a line number: names survive refactoring, line numbers
do not.

Figures under `images/` are placeholders pending real screenshots;
[`images/README.md`](images/README.md) lists what each one should show.
