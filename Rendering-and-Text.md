# Rendering and Text

**Purpose:** how anything reaches the screen — the `ITwGraph` backend interface, the two OpenGL
implementations and how they differ, the font/text-object pipeline, and the OpenGL state the library
saves and restores around its own drawing.

**Source covered:** `src/TwGraph.h`, `src/TwOpenGL.c`/`.h`, `src/TwOpenGLCore.c`/`.h`,
`src/TwFonts.c`/`.h`, `src/TwMgr.c` (`TwCreateGraph`, `TwDraw`, `TwWindowSize`).

## The backend interface

All drawing goes through one struct of function pointers. No GUI code anywhere in `src/TwBar.c`
mentions OpenGL.

```mermaid
classDiagram
    class ITwGraph {
        <<interface>>
        +Init(_This) int
        +Shut(_This) int
        +BeginDraw(_This, w, h)
        +EndDraw(_This)
        +IsDrawing(_This) bool
        +Restore(_This)
        +DrawLine(_This, x0,y0,x1,y1, c0,c1, aa)
        +DrawRect(_This, x0,y0,x1,y1, c00,c10,c01,c11)
        +DrawTriangles(_This, n, verts, colors, cull)
        +NewTextObj(_This) void*
        +DeleteTextObj(_This, obj)
        +BuildText(_This, obj, lines, colors, bgColors, n, font, sep, bgWidth)
        +DrawText(_This, obj, x, y, color, bgColor)
        +ChangeViewport(_This, x0,y0,w,h, offX,offY)
        +RestoreViewport(_This)
        +SetScissor(_This, x0,y0,w,h)
    }
    class TwGraphOpenGL {
        ITwGraph base
        GLuint m_FontTexID
        GLint m_PrevPolygonMode[2]
        GLboolean m_PrevActiveTexture2D[128]
        ...saved GL state...
    }
    class TwGraphOpenGLCore {
        ITwGraph base
        GLuint m_FontTexID
        GLuint m_LineRectProgram
        GLuint m_TriProgram
        GLuint m_TriTexProgram
        GLuint m_LineRectVArray
        ...VAOs, VBOs, shaders...
    }
    ITwGraph <|-- TwGraphOpenGL : base is first member
    ITwGraph <|-- TwGraphOpenGLCore : base is first member
```

Sixteen entries, each taking `ITwGraph *_This` explicitly. A backend allocates one combined struct
whose **first** member is the `ITwGraph`, so the vtable pointer and the concrete struct pointer are
the same address and each function casts `_This` back to reach its private fields. See
[[Naming-Conventions-and-C99-Patterns]] for the general idiom.

Two entries are worth calling out because they were simplified during the port: `DrawLine()` keeps
only the two-endpoint-colour form and `DrawRect()` only the four-corner form — callers wanting a
flat colour pass the same value repeatedly, which removed a pair of C++ overloads that had no other
purpose.

## Choosing a backend

`TwInit(graphAPI, device)` passes the enum straight to `TwCreateGraph()` in `src/TwMgr.c`, the only
place the API is switched on:

| `TwGraphAPI` value | Result |
|---|---|
| `TW_OPENGL` | `TwGraphOpenGL_Create()` — compatibility profile |
| `TW_OPENGL_CORE` | `TwGraphOpenGLCore_Create()` — core profile |
| `TW_DIRECT3D9`, `TW_DIRECT3D10`, `TW_DIRECT3D11` | rejected with `g_ErrUnknownAPI` |

> [!WARNING]
> The Direct3D values still exist in the public enum for source compatibility, but no Direct3D
> backend was ported to C99. Passing one makes `TwInit()` fail.

After creation `TwInit()` calls `m_Graph->Init(m_Graph)`, which is where each backend loads its
function pointers, compiles shaders and uploads the font atlas.

## `TwGraphOpenGL` — compatibility profile

Fixed-function rendering, suitable for legacy contexts:

- **Primitives** use immediate mode — `glBegin(GL_LINES / GL_QUADS / GL_TRIANGLES)`, `glVertex2f()`,
  `glEnd()`.
- **Projection** is set with `glMatrixMode()` / `glLoadIdentity()` / `glOrtho()`.
- **Text** is the exception: it uses client-side vertex arrays (`glVertexPointer()`,
  `glTexCoordPointer()`, `glColorPointer()`, `glDrawArrays(GL_TRIANGLES, …)`), not `glBegin`.
- **Font texture** is uploaded as `GL_ALPHA` (`glTexImage2D(..., GL_ALPHA, GL_UNSIGNED_BYTE, ...)`),
  with `glPixelTransferf()` used to set up the alpha/red scaling around the upload.
- It **probes for optional functions** that only exist on newer drivers (`glUseProgram`,
  `glTexImage3D`, texture-rectangle support) and guards every use, so it degrades gracefully on old
  contexts.

## `TwGraphOpenGLCore` — core profile

No immediate mode at all; everything is shaders plus buffer objects:

- **Shader programs**, compiled in `Init()`: a line/rect program, a plain triangle program, a
  uniform-colour triangle program and a textured triangle program (`m_LineRectProgram`,
  `m_TriProgram`, `m_TriUniProgram`, `m_TriTexProgram` and their vertex/fragment shader handles).
- **VAOs and VBOs** per program (`m_LineRectVArray`, `m_LineRectVertices`, `m_LineRectColors`,
  `m_TriVArray`, …), filled each draw and submitted with `glDrawArrays()`.
- **Font texture** is `GL_RED` rather than `GL_ALPHA`, because `GL_ALPHA` texture formats are removed
  from the core profile.
- **It loads GLAD itself.** `Init()` calls `gladLoadGL()` to populate the library's *own private*
  copy of the function pointers, rather than relying on the application having loaded them. This is
  deliberate — it is what lets the shared library be self-contained on Windows — and it is harmless
  when the application has its own separate GLAD instance.
- **Core-context detection**: after loading, it checks `glCreateShader == NULL` and fails `TwInit()`
  with a clear message if there is no current context or the context exposes no core entry points.

> [!NOTE]
> A GL context must already be current when `TwInit()` is called. Both backends resolve entry points
> and upload the font atlas during `Init()`.

## Fonts

A font is a `CTexFont` (see [[Core-Data-Structures]]): one glyph-atlas bitmap plus per-character
atlas UVs (`m_CharU0/V0/U1/V1[256]`) and advance widths (`m_CharWidth[256]`).

- `TwGenerateFont()` builds a `CTexFont` from a source bitmap, applying a scale factor.
- `TwGenerateDefaultFonts(scaling)` is called from `TwInit()` and produces the four shared fonts
  `g_DefaultSmallFont`, `g_DefaultNormalFont`, `g_DefaultLargeFont` and `g_DefaultFixed1Font`;
  `TwDeleteDefaultFonts()` releases them at shutdown.
- The glyph bitmaps are embedded as data tables in `src/TwFonts.c`, generated once from the source
  artwork in `src/res/` (`FontSmall.pgm`, `FontNormal.pgm`, `FontNormalAA.pgm`, `FontLargeAA.pgm`,
  `FontFixed1.pgm` plus `FontChars.txt`). Nothing regenerates them at build time.
- Characters with no glyph fall back to half the width of the "undefined" glyph.

![Font atlas](images/rendering-font-atlas.png)

All text measurement in the layout code sums `m_CharWidth[c]` directly — there is no metrics API and
no kerning. That is why label fitting, ellipsis truncation and the right-alignment padding in
[[Widgets-and-Layout]] are all written as per-character width sums.

Scaling is applied at font-generation time, which is why `TwDefine("GLOBAL fontscaling=…")` must be
called **before** `TwInit()`: after the fonts exist, changing the value has no effect on them.

## Text objects

Text is not re-tessellated every frame. The backend exposes an opaque handle:

| Call | Meaning |
|---|---|
| `NewTextObj()` | allocate an empty text object |
| `BuildText(obj, lines, colors, bgColors, nbLines, font, sep, bgWidth)` | tessellate a block of lines into that object |
| `DrawText(obj, x, y, color, bgColor)` | draw a previously built object at a position |
| `DeleteTextObj(obj)` | free it |

In the OpenGL backend a text object is a `CTextObj` holding four growable arrays — glyph vertices,
glyph UVs, background-quad vertices, and per-vertex colours — so drawing is a couple of array
submissions regardless of how much text there is.

Each bar keeps several: `m_TitleTextObj`, `m_LabelsTextObj`, `m_ValuesTextObj`, `m_ShortcutTextObj`
and `m_HeadersTextObj`, rebuilt only when the bar is marked out of date. The manager keeps two more
for the key-pressed display and the info bar.

`BuildText()` takes an array of plain C strings — the original C++ interface took
`const std::string *`, which is the one signature change the port forced on this interface.

## One frame

`TwDraw()` (`src/TwMgr.c`):

1. Wait for any asynchronous draw to finish (`TwFreeAsyncDrawing()`).
2. Replay mouse-button autorepeat if the repeat delay has elapsed.
3. Return immediately if the window size is zero.
4. Count visible bars; if none, do nothing.
5. `BeginDraw(width, height)`.
6. Walk `m_Order` **forward** — back to front — calling `CTwBar_Draw(bar, part)` for each visible bar.
   Overlapped, non-topmost transparent bars are clipped with `SetScissor()` against the rectangles of
   the bars drawn above them, so a translucent bar does not show the bar beneath it through its own
   background.
7. `EndDraw()`.

`CTwBar_Draw()` takes a draw-part mask (`DRAW_BG`, `DRAW_CONTENT`, `DRAW_ALL`), which is what makes
the two-pass scissor treatment possible.

## Window resize

`TwWindowSize(width, height)`:

1. stores the new size in `m_WndWidth`/`m_WndHeight`;
2. deletes and recreates the manager's two cached text objects;
3. calls the backend's `Restore()` to rebuild size-dependent GL state.

> [!IMPORTANT]
> The size must be in **framebuffer pixels**, not logical window units. On a HiDPI display these
> differ, and passing logical units puts every bar and every hit test at the wrong scale. The shipped
> examples register the framebuffer-size callback (not the window-size callback) and additionally
> scale incoming mouse coordinates by the same ratio.

## OpenGL state

The library assumes nothing about the application's GL state and leaves it as it found it.

`BeginDraw()` in the compatibility backend saves aggressively — `glPushAttrib(GL_ALL_ATTRIB_BITS)`,
`glPushClientAttrib()`, all three matrix stacks, the viewport, the active/client-active texture
units and their enable flags (up to 128 units), blend equation and function, polygon mode, line
width, bound textures and buffers, and the current program object — then sets up what it needs:
blending on; depth test, culling, lighting, fog, line smoothing, stipple, alpha test and logic op
off; an orthographic projection matching the window. `EndDraw()` pops all of it back.

The core backend saves a smaller, core-relevant set (`m_PrevLineSmooth`, `m_PrevCullFace`,
`m_PrevDepthTest`, `m_PrevBlend`, `m_PrevSrcBlend`/`m_PrevDstBlend`, `m_PrevScissorTest`,
`m_PrevScissorBox`, `m_PrevViewport`, `m_PrevVArray`, `m_PrevProgramObject`, active texture and
binding) and restores it the same way.

`IsDrawing()` reports whether a draw is in flight; `TwFreeAsyncDrawing()` spins on it for up to
0.25 s before `TwDraw()` and `TwTerminate()`. Neither shipped backend draws asynchronously, so this
only matters to a future backend that defers work to another thread.

## Adding a backend

1. Write `src/TwXxx.c`/`.h` with a combined struct whose first member is `ITwGraph`, fill in all 16
   pointers, and provide a `TwGraphXxx_Create()` factory.
2. Add a `TwGraphAPI` value in `include/AntTweakBar.h`.
3. Add the case to `TwCreateGraph()` in `src/TwMgr.c`.
4. Add the source to `common_sources[]` in `nob.c`.

Detail and pitfalls in [[Extending-AntTweakBar]].

---

*Written against commit `902b9f3`. Function and field names are the stable anchor.*
