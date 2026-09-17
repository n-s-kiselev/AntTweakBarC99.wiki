# Core Data Structures

**Purpose:** the objects the library is built from — what each one holds, how they reference each
other, and who allocates and frees them.

**Source covered:** `src/TwMgr.h`, `src/TwBar.h`, `src/TwGraph.h`, `src/TwFonts.h`.

Read [[Naming-Conventions-and-C99-Patterns]] first if the `m_`-prefixed fields, embedded base
structs or `tw_da_*` arrays are unfamiliar.

## The object graph

```mermaid
classDiagram
    class CTwMgr {
        ETwGraphAPI m_GraphAPI
        ITwGraph* m_Graph
        int m_WndID
        int m_WndWidth, m_WndHeight
        const CTexFont* m_CurrentFont
        CTwBarPtrArray m_Bars
        CIntArray m_Order
        CStructArray m_Structs
        CEnumArray m_Enums
        TwBar* m_HelpBar
        TwBar* m_PopupBar
        const char* m_LastError
    }
    class CTwBar {
        sds m_Name, m_Label, m_Help
        int m_PosX, m_PosY, m_Width, m_Height
        CTwVarGroup m_VarRoot
        color32 m_Col... (45 colours)
        int m_VarX0, m_VarX1, m_VarX2
        CHierTagArray m_HierTags
        TwStyle m_Style
        TwBarLayout m_Layout
        CRotoSlider m_Roto
        CEditInPlace m_EditInPlace
    }
    class CTwVar {
        ETwVarKind m_Kind
        sds m_Name, m_Label, m_Help
        bool m_Visible
        bool m_FullWidth
        bool m_AlignRight
    }
    class CTwVarAtom {
        CTwVar m_Base
        ETwType m_Type
        void* m_Ptr
        TwSetVarCallback m_SetCallback
        TwGetVarCallback m_GetCallback
        bool m_ReadOnly
        CTwVal m_Val
    }
    class CTwVarGroup {
        CTwVar m_Base
        CTwVarPtrArray m_Vars
        bool m_Open
        TwSummaryCallback m_SummaryCallback
        TwType m_StructType
    }
    class ITwGraph {
        Init() Shut()
        BeginDraw() EndDraw()
        DrawLine() DrawRect() DrawTriangles()
        BuildText() DrawText()
        SetScissor()
    }
    class CTexFont {
        unsigned char* m_TexBytes
        int m_TexWidth, m_TexHeight
        float m_CharU0/V0/U1/V1[256]
        int m_CharWidth[256]
        int m_CharHeight
    }
    class CHierTag {
        CTwVar* m_Var
        int m_Level
        bool m_Closing
        int m_SubLine
    }

    CTwMgr "1" *-- "many" CTwBar : m_Bars
    CTwMgr "1" --> "1" ITwGraph : m_Graph
    CTwMgr --> CTexFont : m_CurrentFont
    CTwBar "1" *-- "1" CTwVarGroup : m_VarRoot
    CTwBar "1" *-- "many" CHierTag : m_HierTags
    CTwVarGroup "1" o-- "many" CTwVar : m_Vars
    CTwVarAtom --|> CTwVar : embeds as m_Base
    CTwVarGroup --|> CTwVar : embeds as m_Base
    CHierTag --> CTwVar : m_Var
```

## `CTwMgr` — the manager

One per window; declared in `src/TwMgr.h`. It is the root of everything.

| Group | Fields | Notes |
|---|---|---|
| Backend | `m_GraphAPI`, `m_Device`, `m_Graph` | `m_Graph` is the `ITwGraph` vtable chosen by `TwInit()` |
| Window | `m_WndID`, `m_WndWidth`, `m_WndHeight` | Size is in framebuffer pixels, set by `TwWindowSize()` |
| Font | `m_CurrentFont`, `m_FontResizable` | Points at one of the shared `g_Default*Font` objects |
| Bars | `m_Bars` (`CTwBarPtrArray`), `m_Order` (`CIntArray`) | `m_Order` is the z-order: indices into `m_Bars`, back to front |
| Minimised bars | `m_MinOccupied`, `m_NbMinimizedBars`, `m_IconPos`, `m_IconAlign`, `m_IconMarginX/Y` | Icon placement for minimised bars |
| Mouse state | `m_LastMouseX/Y`, `m_LastMouseWheelPos`, `m_LastMousePressed*`, `m_RepeatMousePressed*`, `m_IsRepeatingMousePressed` | Includes the button autorepeat state replayed from `TwDraw()` |
| Type registries | `m_Structs` (`CStructArray`), `m_Enums` (`CEnumArray`), `m_StructProxies`, `m_MemberProxies`, `m_NbCustoms` | See [[Type-System-and-Variable-Storage]] |
| Built-in composite types | `m_TypeColor32`, `m_TypeColor3F`, `m_TypeColor4F`, `m_TypeQuat4F`, `m_TypeQuat4D`, `m_TypeDir3F`, `m_TypeDir3D` | Registered as "ext" structs at init, which is why colours and quaternions behave like structs |
| Help & info | `m_Help`, `m_HelpBar`, `m_HelpBarNotUpToDate`, `m_KeyPressedTextObj`, `m_InfoTextObj` | The help bar is itself an ordinary `TwBar` |
| Popup | `m_PopupBar` | Non-`NULL` while an enum popup list is open |
| Global look | `m_BarAlwaysOnTop`, `m_BarAlwaysOnBottom`, `m_UseOldColorScheme`, `m_Contained`, `m_ButtonAlign`, `m_OverlapContent`, `m_BarInitColorHue` | The `GLOBAL` parameters — see [[Bar-Parameters-Reference]] |
| String scratch | `m_CSStringBuffer`, `m_CDStdStringCopyBuffers`, `m_CopyCDStringToClient` | `m_CDStdStringCopyBuffers` is misleadingly named: it survives only for `TW_TYPE_CDSTRING` |
| Errors / teardown | `m_LastError`, `m_CurrentDbgFile`, `m_CurrentDbgLine`, `m_Terminating` | `m_LastError` points at a static string, never owned |

### The three globals

| Global | Declared | Meaning |
|---|---|---|
| `g_TwMgr` | `src/TwMgr.c` | The **current** manager. Every internal function reads it |
| `g_TwMasterMgr` | `src/TwMgr.c` | The manager created by `TwInit()`; owns the renderer and the default fonts |
| `g_Wnds` | `src/TwMgr.c` | `static CTwWndArray` mapping window id → manager, for multi-window applications |

`TwSetCurrentWindow(id)` finds or creates that window's manager and points `g_TwMgr` at it. A
single-window application never sees this machinery: everything runs against
`TW_MASTER_WINDOW_ID`.

## `CTwBar` — one tweak bar

Declared in `src/TwBar.h`. Large, because it carries identity, layout, a full colour scheme and all
interaction state.

| Group | Fields |
|---|---|
| Identity | `m_Name`, `m_Label`, `m_Help`, `m_Visible`, `m_IsHelpBar`, `m_MinNumber` |
| Geometry | `m_PosX`, `m_PosY`, `m_Width`, `m_Height`, `m_ValuesWidth`, `m_Sep`, `m_LineSep`, `m_FirstLine` |
| Behaviour flags | `m_Resizable`, `m_Movable`, `m_Iconifiable`, `m_Contained`, `m_UpdatePeriod` |
| Popup role | `m_IsPopupList`, `m_VarEnumLinkedToPopupList`, `m_BarLinkedToPopupList` |
| **Variables** | `m_VarRoot` — a `CTwVarGroup` **by value**, the root of the tree |
| Colours | 45 `color32 m_Col*` fields (`m_ColBg`, `m_ColValText`, `m_ColRoto`, `m_ColEditSelBg`, …) rebuilt by `CTwBar_UpdateColors()`, plus `m_Color`/`m_DarkText` which drive them |
| Computed layout | `m_TitleWidth`, `m_VarX0`, `m_VarX1`, `m_VarX2`, `m_VarY0..Y2`, `m_ScrollY*`, `m_NbHierLines`, `m_NbDisplayedLines`, `m_UpToDate` |
| Drag state | `m_MouseDrag`, `m_MouseDragVar`, `m_MouseDragTitle`, `m_MouseDragScroll`, `m_MouseDragResize**`, `m_MouseDragValWidth`, `m_MultilineScrollDragVar`, `m_MouseOriginX/Y` |
| Hover state | `m_HighlightedLine`, `m_HighlightIncrBtn`, `m_HighlightRotoBtn`, `m_HighlightTitle`, … |
| Minimised state | `m_IsMinimized`, `m_MinPosX`, `m_MinPosY`, `m_HighlightMaximize` |
| Row list | `m_HierTags` (`CHierTagArray`) — the flattened rows |
| Cached text | `m_TitleTextObj`, `m_LabelsTextObj`, `m_ValuesTextObj`, `m_ShortcutTextObj`, `m_HeadersTextObj` — opaque `ITwGraph` text objects |
| Widgets | `m_Roto` (`CRotoSlider`), `m_EditInPlace` (`CEditInPlace`), `m_CustomRecords` (`CustomMap`) |
| Resolved style | `m_Style` (`TwStyle`) — font-derived pixel metrics, resolved at creation and font change |
| Derived layout | `m_Layout` (`TwBarLayout`) — shared content bounds and row height, resolved each update |

`m_VarX0` / `m_VarX1` / `m_VarX2` are the column boundaries that drive all layout — see
[[Widgets-and-Layout]].

### `TwStyle` — resolved visual metrics

```c
typedef struct TwStyle { TwStyleGeometry geometry; } TwStyle;
```

`TwStyleGeometry` holds 18 `int` fields in screen pixels — group indentation, label origin, the four
content insets, title height, and the full RotoSlider metric set — each derived from the active
font. `TwStyle_Init()` (a `static inline` in `src/TwBar.h`) resolves them, and is called only from
`CTwBar_Create()` and `CTwMgr_SetFont()`, never per frame. There is deliberately no colour half; see
[[Style-and-Theming]] for the fields, defaults and reasoning.

### `TwBarLayout` — derived screen-space bounds

```c
typedef struct TwBarLayout {
    int content_x0, content_x1, content_y0, content_y1;   /* half-open, absolute */
    int row_height_px;
    int visible_row_count;
} TwBarLayout;
```

Computed at the end of `CTwBar_Update()` from the `m_Var*` fields plus `m_PosX`/`m_PosY`, and read
through `CTwBar_LayoutRowY()`, `CTwBar_LayoutRowAtY()` and the two multiline-block helpers. It
supplements rather than replaces the `m_Var*` fields, and three of its six members currently have no
readers — detail in [[Widgets-and-Layout]].

## `CTwVar`, `CTwVarAtom`, `CTwVarGroup` — the variable tree

`CTwVar` is the shared base; `CTwVarAtom` and `CTwVarGroup` each embed it as their **first** member
and are told apart by `m_Kind`:

```c
typedef enum ETwVarKind { TW_VARKIND_ATOM, TW_VARKIND_GROUP } ETwVarKind;
```

**`CTwVar` (the base)** — `m_Kind`, `m_Name`, `m_Label`, `m_Help` (all `sds`), `m_IsRoot`,
`m_DontClip`, `m_Visible`, `m_FullWidth`, `m_AlignRight`, `m_LeftMargin`, `m_TopMargin`,
`m_ColorPtr`, `m_BgColorPtr`.

> [!NOTE]
> `m_FullWidth` and `m_AlignRight` are the fields behind the `full_width`, `align_right` and
> `align_left` parameters. There is no `m_AlignLeft`: `align_left` is stored as `!m_AlignRight`, so
> the two are mutually exclusive by construction rather than by validation.

**`CTwVarAtom` (a leaf — one editable row)**

| Field | Meaning |
|---|---|
| `m_Base` | the `CTwVar` base, first member |
| `m_Type` | `ETwType` — built-in, or a registered enum/struct id |
| `m_Ptr` | direct pointer to the client's variable (`TwAddVarRW`/`TwAddVarRO`) |
| `m_SetCallback`, `m_GetCallback`, `m_ClientData` | callback access instead of a pointer (`TwAddVarCB`) |
| `m_ReadOnly`, `m_NoSlider` | interaction flags |
| `m_KeyIncr[2]`, `m_KeyDecr[2]` | keyboard shortcut: `{key, modifiers}` |
| `m_Val` | a `CTwVal` union holding type-specific state |

An atom with neither `m_Ptr` nor `m_SetCallback` is forced read-only — see
`CTwVarAtom_IsReadOnly()` in `src/TwBar.h`.

**`CTwVarGroup` (a container — a foldable group or a struct)** — `m_Base`, `m_Vars`
(`CTwVarPtrArray` of child `CTwVar*`, freely mixing atoms and nested groups), `m_Open`,
`m_SummaryCallback`, `m_SummaryClientData`, `m_StructValuePtr`, `m_StructType`.

Every bar owns exactly one root group, `CTwBar.m_VarRoot`, held by value with `m_IsRoot` set.

## `CTwVal` — the per-type payload union

One union carried by every atom; only the member matching `m_Type` is live.

| Member | Type | Used by |
|---|---|---|
| `m_Char`, `m_Int8`, `m_UInt8`, `m_Int16`, `m_UInt16`, `m_Int32`, `m_UInt32`, `m_Float32`, `m_Float64` | `CTwVal*` structs, each `{m_Min, m_Max, m_Step, m_Precision, m_Hexa}` | every numeric type |
| `m_Bool` | `CTwBoolVal` — `m_TrueString`, `m_FalseString` and their ownership flags | booleans |
| `m_Enum` | `CTwVarEnumVal` — a placeholder (entries live in the manager's `CEnum`) | enums |
| `m_Shortcut` | `CTwShortcutVal` — `m_Incr[2]`, `m_Decr[2]` | shortcut display rows |
| `m_HelpStruct` | `CTwHelpStructVal` | help bar |
| `m_Button` | `CTwButtonVal` — `m_Callback`, `m_Separator` | buttons and separators |
| `m_Custom` | `CTwCustomVal` — `m_MemberProxy` | custom struct members |
| `m_Multiline` | `CTwMultilineVal` — `m_NbLines`, `m_FirstTextLine`, `m_NbTextLines`, `m_WrapWidth`, scroll/hover state | multiline text (`lines=N`) and help text blocks |

## `CHierTag` — the flattened row list

Layout does not walk the tree while drawing. `CTwBar_BrowseHierarchy()` flattens the visible tree
into `CTwBar.m_HierTags`, one entry per displayed row:

```c
typedef struct CHierTag {
    CTwVar *m_Var;
    int     m_Level;    /* nesting depth → indentation */
    bool    m_Closing;  /* row closes a group */
    int     m_SubLine;  /* 0 normally; 0..K-1 for a multiline atom's K rows */
} CHierTag;
```

A multiline atom occupies several consecutive entries that all point at the same `m_Var`, telling
them apart by `m_SubLine`.

## Widget state structures

| Struct | Held by | Purpose |
|---|---|---|
| `CRotoSlider` | `CTwBar.m_Roto` | RotoSlider drag: `m_Var`, `m_PreciseValue`, `m_Value0`, `m_Angle0`, `m_AngleDT`, `m_Origin`/`m_Current`/`m_Previous` (`CPoint`), `m_Subdiv`. Cleared by `CRotoSlider_ClearInteraction()` when a drag ends. The widget's *dimensions* live in `m_Style`, not here; the older `CTwBar.m_RotoMinRadius` is now seeded from the style and never read |
| `CEditInPlace` | `CTwBar.m_EditInPlace` | Text editing: `m_Var`, `m_String` (`sds`), `m_CaretPos`, `m_SelectionStart`, `m_FirstChar`, `m_Clipboard` fallback buffer, `m_DesiredX` for Up/Down column memory. `CTwBar_EditInPlaceClearInteraction()` releases ownership after commit or cancel, keeping the buffers for reuse |
| `CCustomRecord` / `CustomMap` | `CTwBar.m_CustomRecords` | Per-frame bookkeeping for custom struct widgets, rebuilt each frame |
| `CPoint` | various | Trivial `{x, y}` with `CPoint_Make()` / `CPoint_Sub()` |

## Type-registry structures

Owned by the manager, covered in detail in [[Type-System-and-Variable-Storage]]:

| Struct | Purpose |
|---|---|
| `CStruct`, `CStructMember`, `CStructMemberArray` | A type registered with `TwDefineStruct()`; "ext" structs additionally carry conversion callbacks |
| `CEnum`, `CEnumEntry`, `CEnumEntryArray` | A type registered with `TwDefineEnum()`; entries stay **sorted ascending by value** |
| `CStructProxy`, `CMemberProxy` (+ their `*Node` list types) | Bind `TwAddVarCB`-style struct variables and custom widgets; allocated as individually malloc'd list nodes so their addresses never move |

## `CTexFont` — a bitmap font

```c
struct CTexFont {
    unsigned char *m_TexBytes;          /* glyph atlas */
    int   m_TexWidth, m_TexHeight;      /* powers of two */
    float m_CharU0[256], m_CharV0[256], m_CharU1[256], m_CharV1[256];  /* atlas UVs */
    int   m_CharWidth[256];             /* advance width in pixels */
    int   m_CharHeight;
    int   m_NbCharRead;
};
```

Four shared instances exist — `g_DefaultSmallFont`, `g_DefaultNormalFont`, `g_DefaultLargeFont`,
`g_DefaultFixed1Font` — built by `TwGenerateDefaultFonts()` during `TwInit()` and released by
`TwDeleteDefaultFonts()`. All text measurement in the layout code sums `m_CharWidth[c]` directly;
there is no separate metrics API. See [[Rendering-and-Text]].

## `ITwGraph` — the renderer interface

A 16-entry function-pointer vtable (`Init`, `Shut`, `BeginDraw`, `EndDraw`, `IsDrawing`, `Restore`,
`DrawLine`, `DrawRect`, `DrawTriangles`, `NewTextObj`, `DeleteTextObj`, `BuildText`, `DrawText`,
`ChangeViewport`, `RestoreViewport`, `SetScissor`), each taking `ITwGraph *_This`. The two
implementations are `TwGraphOpenGL` and the Core-profile equivalent. Text objects are opaque
`void *` handles created by the backend. Detail in [[Rendering-and-Text]].

## Ownership and lifetime

| Object | Created by | Destroyed by | Notes |
|---|---|---|---|
| `CTwMgr` | `CTwMgr_Create()` from `TwInit()` or `TwSetCurrentWindow()` | `CTwMgr_Destroy()` from `TwTerminate()` | One per window id, registered in `g_Wnds` |
| `ITwGraph` | `TwGraphOpenGL[Core]_Create()` via `TwCreateGraph()` | `Shut()` then `TwGraph_Destroy()` | Owned by the master manager; needs a live GL context at teardown |
| `CTexFont` (defaults) | `TwGenerateDefaultFonts()` | `TwDeleteDefaultFonts()` | Shared by every bar and manager |
| `CTwBar` | `CTwBar_Create()` from `TwNewBar()` | `CTwBar_Destroy()` from `TwDeleteBar()`/`TwDeleteAllBars()` | Appended to `m_Bars` and `m_Order` |
| `CTwVarAtom` / `CTwVarGroup` | `CTwVarAtom_New()` / `CTwVarGroup_New()` from `AddVar()` | `CTwVar_Delete()`, recursively via the owning group | The bar's `m_VarRoot` is by value, not allocated |
| `CStruct` / `CEnum` entries | `TwDefineStruct()` / `TwDefineEnum()` | manager teardown | Never individually removed; ids stay valid for the session |
| `CStructProxy` / `CMemberProxy` | appended as list nodes by `AddVar()` | freed all at once at manager teardown | Addresses must stay stable |
| Text objects (`void *`) | `ITwGraph::NewTextObj()` | `ITwGraph::DeleteTextObj()` | Rebuilt on resize and font change |
| `TwStyle` / `TwBarLayout` | resolved in place inside `CTwBar` | — | Plain value members; no allocation, nothing to free |
| `sds` fields | `sdsnew()`/`sdscpy()` at their owner's init | `sdsfree()` in the owner's `_Free` | Never `free()`d directly |

## Where to go next

- [[Type-System-and-Variable-Storage]] — how `TwType` ids, registries and attribute storage work
- [[Widgets-and-Layout]] — how `m_VarRoot` and `m_HierTags` become pixels
- [[Rendering-and-Text]] — `ITwGraph` and `CTexFont` in use
- [[Architecture]] — the lifecycles that create and destroy all of this

---

*Written against commit `2209055`. Function and type names are the stable anchor.*
