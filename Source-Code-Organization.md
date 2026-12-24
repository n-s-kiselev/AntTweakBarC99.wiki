# Source Code Organization

**Purpose:** a file-by-file map of the repository — what every directory and source file is for, what
is compiled into the library, what is only used by the examples, and what is deliberately absent.

**Source covered:** the whole repository tree; `nob.c`; `src/`; `include/`; `examples/`; `vendor/`;
`docs/plans/`.

## Top-level layout

```text
AntTweakBarC99/
├── include/AntTweakBar.h     the one public header (395 lines)
├── src/                      the library implementation (18 files, 23,452 lines)
├── examples/                 13 demos × 3 backends (glfw, sdl, sfml)
├── vendor/                   GLAD, sds, GLFW3, SDL3, SFML3, nob.h
├── tests/                    headless regression harness (see ./nob -test)
├── docs/                     design notes; docs/plans/ holds 14 task plans
├── nob.c                     the entire build system (1,370 lines)
├── AGENTS.md / CLAUDE.md     development rules for contributors
├── PLANS.md                  how the plans under docs/plans/ are written
├── README.md                 build instructions and feature summary
└── License.txt               original AntTweakBar license (zlib/libpng)
```

Everything the build produces lands under `build/<os>/` — `linux`, `macos` or `windows`, so the
platforms sharing one checkout do not overwrite each other (git-ignored); the repository root stays
source-only.

## `src/` — the library

Seven `.c` files and eleven headers. Only the `.c` files in the first table are compiled; the
headers are private to the library and are **not** installed.

| File | Lines | Role |
|---|---:|---|
| [`src/TwBar.c`](https://github.com/n-s-kiselev/AntTweakBarC99/blob/main/src/TwBar.c) | 8,524 | The tweak bar itself: variable tree, layout, drawing of every widget, mouse/keyboard behaviour, edit-in-place, RotoSlider. The largest file in the project — over a third of `src/`. |
| [`src/TwMgr.c`](https://github.com/n-s-kiselev/AntTweakBarC99/blob/main/src/TwMgr.c) | 6,481 | The global manager: `TwInit`/`TwTerminate`/`TwDraw`, bar list and z-order, the type registries, definition-string parsing, event routing, multi-window support. |
| [`src/TwFonts.c`](https://github.com/n-s-kiselev/AntTweakBarC99/blob/main/src/TwFonts.c) | 4,038 | Bitmap fonts. Almost entirely embedded glyph-atlas data tables plus `TwGenerateFont`/`TwGenerateDefaultFonts`. |
| [`src/TwOpenGLCore.c`](https://github.com/n-s-kiselev/AntTweakBarC99/blob/main/src/TwOpenGLCore.c) | 1,153 | `TW_OPENGL_CORE` renderer — shaders, VAOs/VBOs, GLAD. |
| [`src/TwOpenGL.c`](https://github.com/n-s-kiselev/AntTweakBarC99/blob/main/src/TwOpenGL.c) | 915 | `TW_OPENGL` renderer — fixed-function compatibility profile. |
| [`src/TwEventGLFW.c`](https://github.com/n-s-kiselev/AntTweakBarC99/blob/main/src/TwEventGLFW.c) | 234 | The only event-translation helper shipped in the library (`TwEventMouseButtonGLFW` and friends). |
| [`src/TwColors.c`](https://github.com/n-s-kiselev/AntTweakBarC99/blob/main/src/TwColors.c) | 155 | Colour conversions (RGB/HLS, `color32` packing). |

| Header | Lines | Role |
|---|---:|---|
| `src/TwBar.h` | 689 | `CTwBar`, `CTwVar`/`CTwVarAtom`/`CTwVarGroup`, `CTwVal`, `CHierTag`, `CRotoSlider` |
| `src/TwMgr.h` | 604 | `CTwMgr`, `CStruct`/`CEnum` registries, internal manager API |
| `src/MiniGLFW.h` | 111 | Private stand-in for GLFW's header so `TwEventGLFW.c` compiles without GLFW installed |
| `src/TwPrecomp.h` | 101 | Common includes for `TwBar.c`/`TwMgr.c`; pulls in `sds.h` and the platform/GL headers |
| `src/TwColors.h` | 93 | Colour helpers and `color32` |
| `src/TwGraph.h` | 89 | `ITwGraph` — the renderer interface, a function-pointer vtable |
| `src/TwOpenGL.h` | 78 | `TwGraphOpenGL_Create()` and its struct |
| `src/TwFonts.h` | 74 | `CTexFont` and the default-font globals |
| `src/TwTime.h` | 52 | Self-contained monotonic clock (`TwGetTimeSeconds()`) |
| `src/TwOpenGLCore.h` | 32 | `TwGraphOpenGLCore_Create()` |
| `src/resource.h` | 29 | Legacy Visual C++ resource IDs, included only under `ANT_WINDOWS` (`src/TwMgr.c`). The `.rc` file it was generated for is **not** part of this fork — native cursors were replaced by `TwSetCursorCallback()`. |

`src/res/` holds the source artwork the font tables in `TwFonts.c` were generated from once
(`FontChars.txt` plus `FontSmall.pgm`, `FontNormal.pgm`, `FontNormalAA.pgm`, `FontLargeAA.pgm`,
`FontFixed1.pgm`). These are reference material, not build inputs: nothing regenerates `TwFonts.c`
during a build, and the tables are maintained as source.

## `include/` — the public API

`include/AntTweakBar.h` (395 lines) is the **only** public header and the only file a consuming
application includes. It declares 47 public functions — 52 `TW_API` declaration lines, of which five
are the `…GLFWcdecl` aliases selected by `#ifdef GLFW_CDECL` — plus the public enums, callback
typedefs and the opaque `TwBar` handle. One function, `TwHandleX11SelectionRequest()`, is declared
only under `_UNIX`. The build copies it verbatim to `build/<os>/include/AntTweakBar.h` so that
`build/<os>/` is a self-contained `lib`+`include` pair. See [[API-Reference-Bars-and-Variables]] and its
companion pages.

## What is compiled into the library

`nob.c`'s `common_sources[]` is the definitive list — **nine** translation units:

```c
GLAD_SRC,                          /* vendor/glad/src/glad.c */
SDS_SRC,                           /* vendor/sds/sds.c       */
SRC_FOLDER "TwColors.c",
SRC_FOLDER "TwFonts.c",
SRC_FOLDER "TwOpenGL.c",
SRC_FOLDER "TwOpenGLCore.c",
SRC_FOLDER "TwBar.c",
SRC_FOLDER "TwMgr.c",
SRC_FOLDER "TwEventGLFW.c",
```

> [!IMPORTANT]
> GLAD and sds are compiled **into** the library, so a consumer links one file and gets its own
> private OpenGL function pointers and string allocator. GLFW3, SDL3 and SFML3 are **not** linked
> into the library at all — they are only used by the examples. See
> [[Backends-and-Platform-Layer]].

Each of the nine is compiled twice per `./nob` run — once into `build/<os>/obj/static/` with
`-DTW_STATIC` and once into `build/<os>/obj/shared/` with `-DTW_EXPORTS` — then archived into `libAntTweakBarC99.a` and
linked into the shared library.

## `vendor/` — third-party code

| Directory | Size | Used by | Notes |
|---|---:|---|---|
| `vendor/glad/` | 504 K | library **and** examples | OpenGL loader; compiled twice (a private copy inside the library, one more for the examples) |
| `vendor/sds/` | 64 K | library | Simple Dynamic Strings — replaces `std::string` throughout the C99 port |
| `vendor/glfw/` | 2.0 M | examples | Built as a unity build from `vendor/glfw/glfw_unity.c` |
| `vendor/sdl/` | 31 M | examples | Compiled per-file into `libsdl3_vendored.a`; uses this project's trimmed `SDL_build_config.h` |
| `vendor/sfml/` | 9.9 M | examples | C++; SFML has no C API |
| `vendor/nob/` | 124 K | build system | `nob.h`, the single-header build library `nob.c` is written against |

Nothing is downloaded at build time and no package manager is involved — a fresh clone builds
offline. How each dependency is compiled is covered in [[Backends-and-Platform-Layer]].

## `examples/` — 13 demos × 3 backends

`examples/glfw/`, `examples/sdl/` and `examples/sfml/` each contain the same 13 programs, adapted to
that toolkit's windowing and event API:

```text
Triangle   Strip     Shapes      Sponge      String      Particles   MultiCubes
MultiWindow  SimpleGL21  SimpleGL33  SimpleGL41  Advanced_c99  Advanced_cpp
```

GLFW3 and SDL3 examples are plain C99 apart from `Advanced_cpp_*.cpp`; every SFML3 example is C++
because SFML has no C API. The examples are the reference material for
[[Integration-Guide-GLFW3]] and [[Integration-Guide-SDL3]].

## `nob.c` — the build system

One 1,370-line C file, bootstrapped with `gcc nob.c -o nob`, is the entire build. Its shape:

| Area | Functions |
|---|---|
| Library | `collect_sources()`, `build_object()`, `build_static_archive()`, `link_shared_library()`, `build_all()` |
| Examples | `build_glad_for_examples()`, `build_example()`, `build_examples()` |
| Backends | `build_glfw()`, `build_sdl_object()`/`build_sdl()`, `build_sfml()`, plus `append_*_flags()`/`append_*_libs()` per backend |
| Housekeeping | `make_dirs()`, `build_needed()`, `clean()`, `usage()`, `main()` |

Targets: `./nob` builds the library; `./nob -examples-glfw|-examples-sdl|-examples-sfml [-dynamic]`
builds one backend's examples against it; `./nob -test` and `./nob -test-record` run and re-record
the headless regression checks in `tests/`; `./nob -clean` removes build output; `./nob -help` lists
everything. Flag order does not matter. See [[Getting-Started]].

Everything is produced under `build/<os>/`; the
[README](https://github.com/n-s-kiselev/AntTweakBarC99#how-to-build) describes that layout and every
target in full.

## `docs/` — design notes

`docs/plans/` holds 14 task plans written before and during each significant change —
`c99-rewrite.md` (the C++→C99 audit and migration plan), `sdl3-backend.md`, `sfml3-backend.md`,
`sds-string-migration.md`, `multiline-text-widget.md`, `self-contained-windows-dll.md`,
`glfw3-cursor-ownership-fix.md` and others. They record *why* decisions were made and are the best
background reading before changing a subsystem; `PLANS.md` describes the format.

`docs/` also holds the RotoSlider design drawings (`NewRotoslider.svg`, `New_Roto_Slider.pdf`) and
`glfw3-cursor-integration.md`.

## What is deliberately absent

Legacy AntTweakBar shipped much more than this fork keeps. Missing files are not oversights:

| Not present | Why |
|---|---|
| `TwDirect3D9/10/11.cpp`, `d3d10vs2003.h` | Direct3D backends were never ported. `TW_DIRECT3D9/10/11` still exist in `TwGraphAPI` but `TwCreateGraph()` rejects them. |
| `TwEventSDL*.c`, `TwEventGLUT.c`, `TwEventSFML.cpp`, `TwEventX11.c`, `TwEventWin.c` | Only the GLFW helper was kept; applications translate their own events into `TwMouse*`/`TwKeyPressed`. |
| `MiniSDL*.h`, `MiniGLUT.h`, `MiniSFML16.h` | Deleted with their event backends; only `MiniGLFW.h` remains. |
| `LoadOGL.cpp`, `LoadOGLCore.cpp` | The hand-rolled OpenGL function-pointer loaders were replaced by vendored GLAD. |
| Makefiles, Visual Studio projects, CMake files | Replaced by `nob.c`. |

---

*Written against commit `8aaa5f3`. Function and type names are the stable anchor.*
