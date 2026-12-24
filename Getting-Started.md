# Getting Started

**Purpose:** get your first bar on screen. Building the library and the examples is covered in the
repository's [README](https://github.com/n-s-kiselev/AntTweakBarC99#how-to-build) and not repeated
here.

Related: [[Integration-Guide-GLFW3]] · [[Integration-Guide-SDL3]] · [[Source-Code-Organization]]

## Before you start

Build the library with `gcc nob.c -o nob` then `./nob` — see the
[README's "How to build"](https://github.com/n-s-kiselev/AntTweakBarC99#how-to-build) for the full
list of targets, what lands under `build/<os>/` (`linux`, `macos` or `windows`), and how to run the `-dynamic` examples.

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
static float g_MouseScaleX = 1.0f, g_MouseScaleY = 1.0f;   /* framebuffer / window: 2 on Retina */

static void FramebufferSizeCB(GLFWwindow *window, int width, int height)
{
    int winW, winH;
    glfwGetWindowSize(window, &winW, &winH);
    g_MouseScaleX = (winW > 0) ? (float)width  / (float)winW : 1.0f;
    g_MouseScaleY = (winH > 0) ? (float)height / (float)winH : 1.0f;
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
    if (TwMouseMotion((int)(x * g_MouseScaleX), (int)(y * g_MouseScaleY))) return;   /* to framebuffer pixels */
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

    float sx, sy;                          /* HiDPI: scale the fonts, BEFORE TwInit() */
    glfwGetWindowContentScale(window, &sx, &sy);
    if (sx > 1.0f) {
        char def[64];
        snprintf(def, sizeof(def), "GLOBAL fontscaling=%g", (double)sx);
        TwDefine(def);
    }

    if (!TwInit(TW_OPENGL, NULL)) {
        fprintf(stderr, "TwInit failed: %s\n", TwGetLastError());
        glfwTerminate();
        return 1;
    }

    int fbw, fbh;
    glfwGetFramebufferSize(window, &fbw, &fbh);
    FramebufferSizeCB(window, fbw, fbh);   /* set the size before the first frame */

    TwBar *bar = TwNewBar("Settings");
    int size[2] = { (int)(220 * sx), (int)(85 * sy) };   /* bar sizes are framebuffer pixels too */
    TwSetParam(bar, NULL, "size", TW_PARAM_INT32, 2, size);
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

Drag the bar by its title, click a value to edit it, turn a RotoSlider, or press `w` to toggle the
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
   -Ibuild/macos/include -Ivendor/glad/include -Ivendor/glfw/include \
   first_bar.c glad.o glfw.o build/macos/lib/libAntTweakBarC99.a \
   -o first_bar \
   -framework Cocoa -framework IOKit -framework CoreVideo -framework OpenGL   # macOS
```

Replace `build/macos/` with `build/windows/` or `build/linux/`, and the frameworks with
`-lopengl32 -lgdi32` on Windows or `-lGL -lX11 -ldl -lpthread` on Linux.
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

*Written against commit `8aaa5f3`. Function and type names are the stable anchor.*
