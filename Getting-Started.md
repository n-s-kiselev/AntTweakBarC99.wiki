# Getting Started

**Purpose:** build the library, run the examples, and get your first bar on screen.

Related: [[Integration-Guide-GLFW3]] · [[Integration-Guide-SDL3]] · [[Source-Code-Organization]]

## Requirements

A C compiler. That is the whole list.

GLFW3, SDL3 and SFML3 are **vendored** in the repository and built from source, so a fresh clone
needs none of them installed, and nothing is downloaded during a build. C++ is only needed if you
build the `Advanced_cpp_*` examples or any SFML3 example.

## Build the library

Bootstrap the build tool once, then run it:

```sh
gcc nob.c -o nob      # bootstrap (any C compiler; cc/clang work too)
./nob                 # build the library
```

That produces:

```text
build/lib/libAntTweakBarC99.a                    static library
build/lib/libAntTweakBarC99.{so,dylib,dll}       shared library
build/include/AntTweakBar.h                      copy of the public header
```

`build/` is a self-contained `lib` + `include` pair — point your own project at those two
directories and nothing else.

> [!NOTE]
> The library is **backend-independent**: it links against none of GLFW3, SDL3 or SFML3, so there is
> no backend flag and no separate variant to build. The same library works with any of them.

Other targets:

```sh
./nob -test           # headless regression checks
./nob -clean          # remove everything under build/
./nob -help           # list all flags
```

Flag order does not matter — `./nob -examples-glfw -dynamic` and `./nob -dynamic -examples-glfw` are
equivalent.

## Build and run the examples

Each backend ships the same 13 demos:

```sh
./nob -examples-glfw            # → build/examples/static-glfw/
./nob -examples-sdl             # → build/examples/static-sdl/
./nob -examples-sfml            # → build/examples/static-sfml/

./nob -examples-glfw -dynamic   # link against the shared library instead
```

The examples require the library to have been built first (plain `./nob`).

```sh
./build/examples/static-glfw/Advanced_c99_glfw
```

Good ones to start with: **Triangle** (smallest complete integration), **Advanced_c99** (most
widgets, including the `full_width` and label-alignment demos), **Sponge** (bar interaction under
load), **MultiWindow** (multi-window support), and **SimpleGL21** / **SimpleGL33** / **SimpleGL41**
(the two renderers side by side).

![The shipped examples](images/getting-started-examples-grid.png)

### Running the `-dynamic` builds

Executables under `build/examples/shared-*/` need to find the shared library at runtime:

```sh
# macOS
cd build/examples/shared-glfw && DYLD_LIBRARY_PATH=../../lib ./Triangle_glfw
# Linux
cd build/examples/shared-glfw && LD_LIBRARY_PATH=../../lib ./Triangle_glfw
```

```bat
REM Windows
cd build\examples\shared-glfw
set PATH=..\..\lib;%PATH%
Triangle_glfw.exe
```

## Your first bar

A complete GLFW3 program with three tweakable variables:

```c
#include <stdio.h>
#include <glad/glad.h>
#include <GLFW/glfw3.h>
#include <AntTweakBar.h>

static float g_BgColor[3] = { 0.1f, 0.2f, 0.4f };
static int   g_Count      = 10;    /* TW_TYPE_INT32/BOOL32 need 4-byte storage */
static int   g_Wireframe  = 0;

static void FramebufferSizeCB(GLFWwindow *window, int width, int height)
{
    (void)window;
    glViewport(0, 0, width, height);
    TwWindowSize(width, height);          /* framebuffer pixels, not logical size */
}

static void MouseButtonCB(GLFWwindow *window, int button, int action, int mods)
{
    (void)window; (void)mods;
    if (TwEventMouseButtonGLFW(button, action)) return;   /* GUI consumed it */
}

static void CursorPosCB(GLFWwindow *window, double x, double y)
{
    (void)window;
    if (TwMouseMotion((int)x, (int)y)) return;
}

static void ScrollCB(GLFWwindow *window, double xoff, double yoff)
{
    static double pos = 0;                /* TwMouseWheel wants an absolute position */
    (void)window; (void)xoff;
    pos += yoff;
    if (TwMouseWheel((int)pos)) return;
}

static void CharCB(GLFWwindow *window, unsigned int codepoint)
{
    (void)window;
    if (TwKeyPressed((int)codepoint, 0)) return;
}

int main(void)
{
    if (!glfwInit()) return 1;

    GLFWwindow *window = glfwCreateWindow(640, 480, "AntTweakBarC99 - first bar", NULL, NULL);
    if (!window) { glfwTerminate(); return 1; }
    glfwMakeContextCurrent(window);
    gladLoadGLLoader((GLADloadproc)glfwGetProcAddress);

    if (!TwInit(TW_OPENGL, NULL)) {
        fprintf(stderr, "TwInit failed: %s\n", TwGetLastError());
        glfwTerminate();
        return 1;
    }

    int fbw, fbh;
    glfwGetFramebufferSize(window, &fbw, &fbh);
    FramebufferSizeCB(window, fbw, fbh);   /* set the size before the first frame */

    TwBar *bar = TwNewBar("Settings");
    TwAddVarRW(bar, "Background", TW_TYPE_COLOR3F, g_BgColor,    " label='Background' ");
    TwAddVarRW(bar, "Count",      TW_TYPE_INT32,   &g_Count,     " min=1 max=100 step=1 ");
    TwAddVarRW(bar, "Wireframe",  TW_TYPE_BOOL32,  &g_Wireframe, " key=w ");

    glfwSetFramebufferSizeCallback(window, FramebufferSizeCB);
    glfwSetMouseButtonCallback(window, MouseButtonCB);
    glfwSetCursorPosCallback(window, CursorPosCB);
    glfwSetScrollCallback(window, ScrollCB);
    glfwSetCharCallback(window, CharCB);

    while (!glfwWindowShouldClose(window)) {
        glClearColor(g_BgColor[0], g_BgColor[1], g_BgColor[2], 1.0f);
        glClear(GL_COLOR_BUFFER_BIT);

        TwDraw();                          /* after your own rendering */
        glfwSwapBuffers(window);
        glfwPollEvents();
    }

    TwTerminate();                         /* before the context goes away */
    glfwTerminate();
    return 0;
}
```

![First bar](images/getting-started-first-bar.png)

Drag the bar by its title, click a value to edit it, drag a slider, or press `w` to toggle the
checkbox.

> [!NOTE]
> This program does not handle special keys — only characters, via `CharCB`. Arrow keys, Backspace
> and the rest need an explicit `GLFW_KEY_*` → `TW_KEY_*` mapping, because AntTweakBar's key codes
> come from SDL 1.2 and do not match GLFW3's. The full mapping is in [[Integration-Guide-GLFW3]].

### Building it

The simplest route is to drop the file into `examples/glfw/` and run `./nob -examples-glfw`, which
handles the vendored GLFW3 for you.

To build it standalone, you supply your own GLFW3 and an OpenGL loader:

```sh
cc -Wall -O2 -DTW_STATIC \
   -Ibuild/include -Ivendor/glad/include -Ivendor/glfw/include \
   first_bar.c glad.o glfw.o build/lib/libAntTweakBarC99.a \
   -o first_bar \
   -framework Cocoa -framework IOKit -framework CoreVideo -framework OpenGL   # macOS
```

Replace the frameworks with `-lopengl32 -lgdi32` on Windows or `-lGL -lX11 -ldl -lpthread` on Linux.
Define `TW_STATIC` when linking the static library; **omit it** when linking the shared one.

> [!TIP]
> If you compile the vendored GLFW3 yourself, it needs a platform define — `-D_GLFW_COCOA -x
> objective-c` on macOS, `-D_GLFW_WIN32` on Windows, `-D_GLFW_X11` on Linux. This is what `nob.c`
> does internally.

## The five rules that catch people out

1. **`TwInit()` needs a current GL context** — create the window and context first.
2. **`TwWindowSize()` takes framebuffer pixels**, not logical window units. Use the framebuffer-size
   callback, and scale mouse coordinates the same way on HiDPI displays.
3. **`TwDraw()` goes last**, after your own rendering and before the buffer swap.
4. **`TwTerminate()` goes before** the context is destroyed.
5. **Match the storage size to the type** — `TW_TYPE_BOOL32` needs a 4-byte `int`, not a C99 `bool`.

## Where to go next

- [[Integration-Guide-GLFW3]] / [[Integration-Guide-SDL3]] — complete integrations including key
  mapping, clipboard and cursor callbacks
- [[Widget-Gallery-and-RotoSlider]] — what every variable type looks like
- [[Variable-Parameters-Reference]] / [[Bar-Parameters-Reference]] — the full parameter vocabulary
- [[Architecture]] — how the library works inside

---

*Written against commit `2209055`. Function and type names are the stable anchor.*
