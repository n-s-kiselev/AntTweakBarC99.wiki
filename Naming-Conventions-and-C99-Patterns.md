# Naming Conventions and C99 Patterns

**Purpose:** the vocabulary and idioms used throughout the implementation — how identifiers are
named, and how each C++ construct in the original AntTweakBar was translated into C99. Read this
before [[Core-Data-Structures]]; it explains *why* the structs look the way they do.

**Source covered:** `src/TwBar.h`, `src/TwMgr.h`, `src/TwGraph.h`, `src/TwFonts.h`,
`include/AntTweakBar.h`, `AGENTS.md`.

## Naming rules

The rewrite deliberately preserved the original names, so most identifiers still read like the C++
code they came from.

| Kind | Rule | Real examples |
|---|---|---|
| Public functions | `Tw` prefix, PascalCase | `TwNewBar()`, `TwAddVarRW()`, `TwDefine()`, `TwMouseMotion()` |
| Public types | `Tw` prefix | `TwBar`, `TwType`, `TwEnumVal`, `TwStructMember` |
| Public enum values | `TW_` prefix, upper snake | `TW_TYPE_FLOAT`, `TW_OPENGL_CORE`, `TW_KEY_ESCAPE`, `TW_CURSOR_HIDDEN` |
| Internal structs | `C` prefix | `CTwMgr`, `CTwBar`, `CTwVarAtom`, `CTexFont`, `CHierTag`, `CRotoSlider` |
| Internal "methods" | `CStructName_Verb` | `CTwBar_Draw()`, `CTwVarAtom_SetDefaults()`, `CEnum_InsertOrReplace()` |
| Struct fields | `m_` prefix | `m_Bars`, `m_VarRoot`, `m_AlignRight`, `m_LastError` |
| Function parameters | `_` prefix | `CTwBar_Draw(CTwBar *_Bar, int _DrawPart)` |
| Globals | `g_` prefix | `g_TwMgr`, `g_TwMasterMgr`, `g_Wnds`, `g_DefaultNormalFont` |
| Internal enum types | `E` prefix | `ETwVarKind`, `EButtonAlign`, `ERetType`, `EDrawPart` |
| Attribute id enums | `V_`, `MGR_`, bar ids | `V_ALIGN_RIGHT`, `V_FULL_WIDTH`, `MGR_HELP` |
| Internal error strings | `g_Err` prefix | `g_ErrInit`, `g_ErrParse`, `g_ErrUnknownAttrib` |

> [!NOTE]
> Do not rename these when contributing. `AGENTS.md` makes preserving existing public and internal
> names an explicit rule — a rename is only acceptable when a symbol is genuinely impossible to keep.

## The newer convention for new internal code

A 2026 refactoring pass introduced a second convention for **newly added** internal code, which now
coexists with the one above. Existing `C`-prefixed types and `m_`-prefixed members keep their names;
new types, fields and locals use descriptive lower-case names carrying their unit as a suffix.

| Suffix | Means | Real examples |
|---|---|---|
| `_px` | screen pixels | `group_indent_step_px`, `title_height_px`, `row_height_px`, `label_width_limit_px` |
| `_rows` / `_count` | a count, not a measurement | `visible_row_count`, `visible_line_count` |
| `_glyphs` | a count of characters | `popup_max_label_glyphs` (planned) |
| `_seconds`, `_deg` / `_rad` | time and angles | reserved for future use |

New internal *types* take a `Tw` prefix without the `C` (`TwStyle`, `TwStyleGeometry`,
`TwBarLayout`), and new functions use `TwSubsystem_Action()` — `TwStyle_Init()` is the first
example, and is a `static inline` in `src/TwBar.h` rather than a function in a `.c` file.

Where the two conventions meet, the rule is simply *do not mix them inside one struct*. `CTwBar`
therefore keeps its `m_`-prefixed members, including the two that hold the new structures
(`m_Style`, `m_Layout`), while the fields *inside* those structures use the new style.

Examples of locals renamed by that pass, which you will meet while reading `src/TwBar.c`:
`LevelSpace` → `group_indent_px`, `Space` → `space_glyph_width_px`, `RowH` → `row_height_px`,
`WidthMax` → `label_width_limit_px`, `Avail` → `available_text_width_px`, `ContentWidth` →
`measured_label_width_px`, `KeptWidth` → `truncated_label_width_px`, and the file-static wrap
scratch buffers to `help_wrap_cache`, `full_width_wrap_cache`, `value_wrap_cache`,
`edit_wrap_cache`, `full_width_value_string` and `summary_scratch`.

## The C++ → C99 translation catalogue

Every pattern below is a real, load-bearing idiom in this codebase. The headers themselves carry
comments explaining each decision; this is the consolidated map.

### 1. A class with methods → a struct plus free functions

C++ member functions became ordinary functions whose first parameter is the former `this`, named
`_Bar`, `_Var`, `_Mgr`, `_Atom` and so on.

```c
/* src/TwBar.h */
void CTwBar_Draw(CTwBar *_Bar, int _DrawPart);
bool CTwBar_MouseMotion(CTwBar *_Bar, int _X, int _Y);
int  CTwBar_HasAttrib(const CTwBar *_Bar, const char *_Attrib, bool *_HasValue);
```

`const` member functions became `const`-pointer parameters. Trivial accessors became
`static inline` functions in the header:

```c
static inline bool CTwBar_IsMinimized(const CTwBar *_Bar) { return _Bar->m_IsMinimized; }
static inline bool CTwBar_IsDragging(const CTwBar *_Bar)  { return _Bar->m_MouseDrag; }
```

### 2. Constructors / destructors → explicit init/free pairs

There is no automatic construction, so every type spells it out. Two shapes coexist:

| Shape | Meaning | Examples |
|---|---|---|
| `_Init` / `_Free` | initialise or release an object **in place** (caller owns the storage) | `CTwVarAtom_Init()`, `CEditInPlace_Init()`, `CRotoSlider_Init()`, `TwTexFont_Init()` |
| `_New` / `_Create` / `_Destroy` | allocate and free — the replacement for `new` / `delete` | `CTwVarAtom_New()`, `CTwVarGroup_New()`, `CTwBar_Create()`, `CTwBar_Destroy()`, `CTwMgr_Create()` |

Because C has no base-subobject construction, a derived type's init calls the base's explicitly —
`CTwVar_InitBase()` / `CTwVar_FreeBase()` exist for exactly that.

### 3. Inheritance and virtual dispatch → embedded base + kind tag + dispatchers

`CTwVar` was an abstract base class with two subclasses. In C99 each concrete type embeds the base
as its **first member**, so a pointer to the concrete struct and a pointer to its base are the same
address:

```c
typedef enum ETwVarKind { TW_VARKIND_ATOM, TW_VARKIND_GROUP } ETwVarKind;

typedef struct CTwVarAtom {
    CTwVar  m_Base;      /* must be the first member */
    ETwType m_Type;
    /* ... */
} CTwVarAtom;
```

Calls that used to be virtual became free "dispatcher" functions that switch on `m_Kind` and forward
to the concrete implementation:

```c
/* src/TwBar.h — dispatchers, concrete kind unknown to the caller */
int  CTwVar_SetAttrib(CTwVar *_Var, int _AttribID, const char *_Value, ...);
void CTwVar_Delete(CTwVar *_Var);           /* was: delete on a CTwVar* */
bool CTwVar_IsReadOnly(const CTwVar *_Var);
```

Call sites that already know the concrete type keep calling `CTwVarAtom_*` / `CTwVarGroup_*`
directly — the dispatcher is only for the "unknown kind" case.

Shared base behaviour that C++ inherited became explicit `…CommonAttrib` fallbacks:
`CTwVar_HasCommonAttrib()`, `CTwVar_SetCommonAttrib()`, `CTwVar_GetCommonAttrib()`, called by each
concrete type's own attribute handler. ("Common" states that these own the properties shared by
atoms and groups; they were originally named `…AttribBase`.)

### 4. A pure-virtual interface → a function-pointer vtable

`ITwGraph` is the renderer interface. It is a struct of function pointers, each taking the receiver
explicitly:

```c
/* src/TwGraph.h */
struct ITwGraph {
    int  (*Init)(ITwGraph *_This);
    void (*BeginDraw)(ITwGraph *_This, int _WndWidth, int _WndHeight);
    void (*DrawRect)(ITwGraph *_This, int _X0, int _Y0, int _X1, int _Y1,
                     color32 _Color00, color32 _Color10, color32 _Color01, color32 _Color11);
    /* ...16 entries in total... */
};
```

A backend allocates one combined struct whose first member is an `ITwGraph`, then each function
casts `_This` back to the concrete type. `TwGraph_Destroy()` is a `static inline` wrapper around
`free()` that replaces `delete` on the base pointer. See [[Rendering-and-Text]].

### 5. `std::string` → sds

The vendored [sds](https://github.com/antirez/sds) library provides the dynamic string type; the
field type is simply `sds`, and `src/TwPrecomp.h` is the single place it is included.

```c
sds m_Name;    /* was std::string m_Name; */
sds m_Label;
sds m_Help;
```

sds strings are `char *` under the hood, so they pass directly to any C API expecting a string —
but they must be created and freed with the `sds*` functions, never `malloc`/`free`.

### 6. `std::vector<T>` → `tw_da_*` macros and one named array struct per element type

`src/TwBar.h` defines a local `{items; count; capacity;}` growable-array idiom — deliberately a
local copy of the pattern `vendor/nob/nob.h` uses, rather than including the build tool's header
into runtime code:

```c
#define tw_da_append(da, item) /* ... */
#define tw_da_reserve(da, expected_capacity) /* ... */
#define tw_da_resize(da, new_count) /* ... */
#define tw_da_remove_ordered(da, i) /* ordered removal — display order matters */
#define tw_da_free(da) free((da)->items)
```

Since C99 has no templates, each element type gets its own named struct:
`CTwVarPtrArray`, `CHierTagArray`, `CSdsArray`, `CColor32Array`, `CCharArray`, `CDoubleArray`,
`CIntArray`, `CStructArray`, `CStructMemberArray`, `CEnumArray`, `CEnumEntryArray`.

> [!IMPORTANT]
> Removal uses `tw_da_remove_ordered()`, which shifts the tail down. The unordered
> swap-with-last trick would be faster but would scramble display order, which the variable tree and
> hierarchy list depend on.

### 7. `std::map` → sorted array, or linear-scan array

There is no generic map. Three different replacements were chosen per use site, each justified in a
header comment:

| Former | Replacement | Why |
|---|---|---|
| `std::map<unsigned,std::string>` for enum entries | `CEnumEntryArray`, kept **sorted ascending by value** | The popup list iterates it in order; losing the sort would silently reorder the UI. Maintained via `CEnum_Clear()`/`CEnum_InsertOrReplace()`/`CEnum_Find()` |
| `std::map<CStructProxy*,CCustomRecord>` | `CustomMap`, a linear-scan array (`CTwBar_CustomMap_Find()`) | Cleared and rebuilt every frame with a handful of entries |
| `std::map<void*,std::vector<char>>` copy buffers | `CCDStringCopyMap`, linear-scan find-or-insert | One call site only |

### 8. `std::list` → hand-rolled linked list, for address stability

`CStructProxy` and `CMemberProxy` objects have their addresses captured long-term (as callback
client data, and inside the persistent variable tree), so they must never move. A growable array
would `realloc`. The replacement is a singly-linked list of individually malloc'd nodes that are
only ever appended and freed all at once at teardown:

```c
typedef struct CStructProxyNode { CStructProxy Proxy; struct CStructProxyNode *Next; } CStructProxyNode;
typedef struct CMemberProxyNode { CMemberProxy Proxy; struct CMemberProxyNode *Next; } CMemberProxyNode;
```

### 9. Templates → one named struct per instantiation

`TVal<T>` held min/max/step/precision for each numeric type. C99 has no templates, so every former
instantiation is spelled out with identical layout:

```c
struct CTwValInt32   { signed int m_Min, m_Max, m_Step; signed char m_Precision; bool m_Hexa; };
struct CTwValFloat32 { float      m_Min, m_Max, m_Step; signed char m_Precision; bool m_Hexa; };
/* ...and six more... */
```

They are then collected in the `CTwVal` union carried by every atom.

### 10. Function overloads → one general form, or a suffixed name

C has no overloading. Where two C++ overloads differed only in convenience, the general one was kept
and callers adapted — `DrawLine()` keeps only the two-endpoint-colour form, `DrawRect()` only the
four-corner form, and callers pass the same colour repeatedly.

### 11. Nested member types → file scope

C cannot declare a type inside a struct's member list, so everything C++ nested inside `CTwBar` or
`CTwMgr` was hoisted to file scope in dependency order, immediately before the outer struct:
`CPoint`, `CHierTag`, `CRotoSlider`, `CEditInPlace`, `CCustomRecord` from `CTwBar`; `CStructMember`,
`CStruct`, `CStructProxy`, `CMemberProxy`, `CEnum` from `CTwMgr`. Every `CTwBar::TypeName`
qualification became the bare name.

### 12. Access control → none

C99 structs have no `private`/`protected`. Fields that were protected are now ordinary members,
because the free functions that replaced the methods live outside the struct and must reach them.
Encapsulation is by convention only.

### 13. A polymorphic marker class with no subclasses → a plain counter

`std::vector<CCustom*>` was only ever used for its `size()` (as a custom-type id counter) and
`push_back(NULL)`; no element was ever dereferenced. It became `int m_NbCustoms`.

## Error handling and ownership conventions

- Functions return `int` (1 = success, 0 = failure) or a pointer that is `NULL` on failure; nothing
  throws, nothing aborts the process.
- On failure, set the error with `CTwMgr_SetLastError(g_TwMgr, g_ErrSomething)`; the application
  reads it via `TwGetLastError()` or installs a handler with `TwHandleErrors()`.
- Error message strings are **static** `g_Err*` constants, never owned by the caller.
- Ownership is explicit and paired: whatever calls `_New`/`_Create` calls `_Destroy`; whatever calls
  `_Init` calls `_Free`; every `sds` field is freed by its owner's `_Free`.
- `sds` fields are freed with `sdsfree()`, growable arrays with `tw_da_free()`.

## When you add code

From `AGENTS.md`, condensed:

- Target C99; prefer straightforward procedural code and explicit data structures.
- Follow the existing pattern in the file you are editing rather than introducing a new one.
- Keep ownership, lifetime and resource management explicit; pair every allocation with cleanup,
  including on error paths.
- Make the smallest change that solves the problem; do not reformat or rename unrelated code.
- Do not reintroduce C++-style architecture (class hierarchies, templates, RAII wrappers).

A worked example of adding a feature end to end is in [[Extending-AntTweakBar]].

## Finding your way around

- A public `TwXxx()` function is defined in `src/TwMgr.c` — search for `TwXxx(` there.
- An internal `CTwBar_Xxx()` is in `src/TwBar.c`; `CTwMgr_Xxx()` and `CTwVar*`-registry code are in
  `src/TwMgr.c`; `CTwVar_*` and `CTwVarAtom_*` are in `src/TwBar.c`.
- The declaration always carries the explanatory comment — the private headers `src/TwBar.h` and
  `src/TwMgr.h` document the *why* of each structure far more thoroughly than the `.c` files do.

---

*Written against commit `2209055`. Function and type names are the stable anchor.*
