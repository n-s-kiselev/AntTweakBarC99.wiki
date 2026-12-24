# Extending AntTweakBar

**Purpose:** practical recipes for changing the library — adding a parameter, a variable type, a
layout feature, a graphics backend — with the exact files and functions each one touches.

**Source covered:** `src/TwBar.c`/`.h`, `src/TwMgr.c`/`.h`, `src/TwGraph.h`, `nob.c`, `AGENTS.md`.

Read [[Naming-Conventions-and-C99-Patterns]] and [[Core-Data-Structures]] first — the recipes below
assume you know what `CTwVar`, `CTwVal` and the `…HasAttrib`/`…SetAttrib` split are.

## Ground rules

From `AGENTS.md`, which governs contributions to this repository:

- **C99, procedural.** No C++-style class hierarchies, templates or RAII wrappers.
- **Existing pattern first.** Find the nearest analogous feature and follow it rather than inventing
  a parallel mechanism.
- **Minimal patch.** Change only what the task needs; no drive-by renaming, reformatting or
  refactoring of untouched code.
- **`nob.c` is the build.** New sources are integrated there; no second build system.
- **Explicit ownership.** Pair every allocation with its free, including on error paths.
- **Preserve names.** Public and internal identifiers stay as they are.
- **No new dependencies** without explicit discussion.

## Recipe 1 — add a variable parameter

This is the most common change, and there is a recent worked example in the history: the
`align_right` / `align_left` parameters (commit `0548656`). They touched **two files** and roughly
110 lines, in this order:

**1. Storage** — a field on the struct that owns the state. Parameters that apply to every variable
go on `CTwVar` in `src/TwBar.h`; type-specific state goes in the `CTwVal` union instead.

```c
/* src/TwBar.h, inside struct CTwVar */
bool m_AlignRight;   /* "align_right"/"align_left"; align_left is stored as !m_AlignRight */
```

**2. Default** — initialise it in `CTwVar_InitBase()` (or `CTwVarAtom_SetDefaults()` for type
defaults), so existing layouts are unaffected unless the parameter is used.

**3. Attribute id** — add to the right enum in `src/TwBar.c`:

| Scope | Enum |
|---|---|
| every variable | `EVarAttribs` |
| leaf variables only | `EVarAtomAttribs` |
| groups / colours / quaternions | `EVarGroupAttribs` |
| bars | `EBarAttribs` |

```c
enum EVarAttribs { /* ... */ V_FULL_WIDTH, V_ALIGN_RIGHT, V_ALIGN_LEFT, V_ENDTAG };
```

> [!IMPORTANT]
> Insert new ids **before** the terminator (`V_ENDTAG`), never in the middle of the existing run —
> `EVarAtomAttribs` and `EVarGroupAttribs` both start at `V_ENDTAG+1`, so renumbering silently
> collides two id spaces.

**4. Name → id** — add the spelling in the matching `…HasAttrib` function
(`CTwVar_HasCommonAttrib()`, `CTwVarAtom_HasAttrib()`, `CTwVarGroup_HasAttrib()`,
`CTwBar_HasAttrib()`). The `_HasValue` out-parameter tells the parser whether the attribute expects
`=value`.

**5. Apply** — add a `case` to the matching `…SetAttrib` function. For booleans use the shared
helper, whose `_Invert` parameter lets two opposite spellings share one field:

```c
case V_ALIGN_RIGHT: return SetBoolAttrib(&_Var->m_AlignRight, _Value, _Bar, false);
case V_ALIGN_LEFT:  return SetBoolAttrib(&_Var->m_AlignRight, _Value, _Bar, true);
```

**6. Read back** — add the mirror `case` to the matching `…GetAttrib` function, so `TwGetParam()`
works. Forgetting this is the most common omission:

```c
case V_ALIGN_RIGHT: tw_da_append(outDoubles, _Var->m_AlignRight ? 1 : 0); return RET_DOUBLE;
case V_ALIGN_LEFT:  tw_da_append(outDoubles, _Var->m_AlignRight ? 0 : 1); return RET_DOUBLE;
```

**7. Honour it** — make layout or drawing actually use the field. For `align_right` that was
`CTwBar_ListLabels()`; see [[Widgets-and-Layout]] for which function owns which aspect.

**8. Mark dirty** — any change that affects geometry must call `CTwBar_NotUpToDate(_Bar)`.
`SetBoolAttrib()` already does this when the value actually changes.

**9. Document** — add the parameter to [[Variable-Parameters-Reference]] or
[[Bar-Parameters-Reference]], and demonstrate it in an example under `examples/`.

## Recipe 2 — add a variable type

1. **Public id** — a value in `ETwType` (`include/AntTweakBar.h`). Append at the end; do not
   renumber, and note the deliberate gap left where `TW_TYPE_STDSTRING` was removed.
2. **Storage** — a member in the `CTwVal` union (`src/TwBar.h`) if the type needs per-variable state
   such as min/max/step.
3. **Defaults** — a case in `CTwVarAtom_SetDefaults()`.
4. **Size** — `CTwVar_GetDataSize()` must know how many bytes the client's variable occupies.
5. **Conversion** — teach `CTwVarAtom_ValueToString()`, `ValueToDouble()`, `ValueFromDouble()` and
   `MinMaxStepToDouble()` about it. A non-numeric type still needs a string form.
6. **Drawing and interaction** — `CTwBar_Draw()` for the widget, plus the mouse handlers if it is
   directly manipulable.
7. **Parameters** — any type-specific attributes, via Recipe 1.

If the new type is a *composite* of existing ones, prefer `TwDefineStruct()` — or, when the edited
representation differs from the client's storage, the ext-struct mechanism that `TW_TYPE_COLOR3F`
and `TW_TYPE_QUAT4F` themselves use. See [[Type-System-and-Variable-Storage]].

## Recipe 3 — add a layout or widget feature

The touch points, in the order a change flows through them:

| Step | Function | When you need it |
|---|---|---|
| 1 | `CTwBar_BrowseHierarchy()` | the feature changes how many rows a variable occupies |
| 2 | `CTwBar_ComputeLabelsWidth()` / `CTwBar_ComputeValuesWidth()` | it changes measured content width |
| 3 | `CTwBar_Update()` | it changes column or row geometry |
| 4 | `CTwBar_RowWidgetX0()` | it changes where a row's widget starts |
| 5 | `CTwBar_ListLabels()` / `CTwBar_ListValues()` | it changes the text of a row |
| 6 | `CTwBar_Draw()` | it draws something new |
| 7 | `CTwBar_MouseButton()` / `MouseMotion()` / `KeyPressed()` | it is interactive |

The multiline-text widget is the fullest worked example in the tree — it touches every one of these
steps plus its own `CTwVal` member — and `full_width` is the smallest, touching only steps 2 and 4.

## Recipe 4 — add or change a visual metric

Font-derived pixel metrics belong in the bar's style context, not inline in the code that uses them.

1. Add an `int` field to `TwStyleGeometry` in `src/TwBar.h`, named with the `_px` suffix.
2. Resolve it in `TwStyle_Init()` using the **exact** expression the call sites use today —
   same operator grouping, same integer rounding — so the result is byte-identical.
3. Replace each call site with a read of `_Bar->m_Style.geometry.<field>`.
4. Update drawing **and** hit testing together. A metric read by only one of the two is exactly how
   artwork and interactive regions drift apart.
5. Remember `TwStyle_Init()` runs only at bar creation and font change; a metric that must react to
   anything else needs a new call site.

Full field inventory and reasoning: [[Style-and-Theming]].

## Recipe 5 — add a graphics backend

1. Create `src/TwXxx.c` and `src/TwXxx.h` with a combined struct whose **first** member is an
   `ITwGraph`:

   ```c
   typedef struct TwGraphXxx { ITwGraph base; /* private fields */ } TwGraphXxx;
   ```

2. Implement all **16** vtable entries (`Init`, `Shut`, `BeginDraw`, `EndDraw`, `IsDrawing`,
   `Restore`, `DrawLine`, `DrawRect`, `DrawTriangles`, `NewTextObj`, `DeleteTextObj`, `BuildText`,
   `DrawText`, `ChangeViewport`, `RestoreViewport`, `SetScissor`). Each casts its `_This` back to
   the concrete type.
3. Provide a `TwGraphXxx_Create()` factory that allocates the struct and fills in the pointers.
4. Add a `TwGraphAPI` value in `include/AntTweakBar.h`.
5. Add the case to `TwCreateGraph()` in `src/TwMgr.c`.
6. Add the source to `common_sources[]` in `nob.c`.

Save and restore **all** graphics state you touch — the application's state must survive `TwDraw()`
untouched. See how both OpenGL backends bracket their work in [[Rendering-and-Text]].

## Recipe 6 — support another windowing toolkit

Do this in your **application**, not in `src/`. Adding a `TwEventXxx.c` to the library would give a
deliberately toolkit-free library a toolkit dependency. The work is:

1. `TwWindowSize()` with framebuffer pixels, at startup and on every resize;
2. mouse motion, buttons and accumulated wheel position;
3. a `GLFW_KEY_*`/`SDLK_*` → `TW_KEY_*` mapping plus a `TW_KMOD_*` modifier mask;
4. character input forwarded as `TwKeyPressed(codepoint, 0)`;
5. optionally the cursor and clipboard callbacks.

Complete worked versions: [[Integration-Guide-GLFW3]] and [[Integration-Guide-SDL3]].

## Adding files to the build

New library sources go into `common_sources[]` in `nob.c`; new examples are picked up per backend by
`build_examples()`. Preserve the bootstrap (`gcc nob.c -o nob`) and do not add a second build system.
Details in [[Source-Code-Organization]].

## Testing your change

The practical routine — `./nob -test` runs the headless regression checks, then exercise the result
by hand, since most failure modes are visual:

```sh
gcc nob.c -o nob            # rebuild the build tool if nob.c changed
./nob                       # build the library
./nob -test                 # headless regression checks
./nob -examples-glfw        # build the examples you can run
./build/macos/examples/static-glfw/Advanced_c99_glfw   # build/linux/, build/windows/ elsewhere
```

Exercise by hand, since the failure modes are visual:

- resize the bar and the window, including to extreme sizes;
- fold and unfold nested groups, and scroll a bar with more rows than fit;
- try a very long label (ellipsis truncation) and a very narrow value column;
- edit a value in place, including copy/paste and Up/Down in a multiline field;
- open an enum popup and dismiss it by clicking elsewhere;
- drag a RotoSlider past 180° in both directions;
- check both renderers — `SimpleGL21` uses `TW_OPENGL`, `SimpleGL33`/`SimpleGL41` use
  `TW_OPENGL_CORE`;
- if you touched anything platform-specific, say which platforms you actually tested.

## Before you submit

- [ ] Builds clean with no new warnings (`-Wall -Wextra` for the library).
- [ ] Both renderers still work.
- [ ] Existing behaviour is unchanged unless the change is the point.
- [ ] `…HasAttrib`, `…SetAttrib` **and** `…GetAttrib` are all updated for a new parameter.
- [ ] Geometry changes call `CTwBar_NotUpToDate()`.
- [ ] Allocations are paired with frees, including on error paths.
- [ ] No new dependency, no second build system, no unrelated reformatting.
- [ ] An example demonstrates the feature.
- [ ] The wiki pages this affects are updated.
- [ ] A plan under `docs/plans/` is added or updated for anything substantial (see `PLANS.md`).

---

*Written against commit `8aaa5f3`. Function and type names are the stable anchor.*
