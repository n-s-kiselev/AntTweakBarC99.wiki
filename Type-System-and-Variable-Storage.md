# Type System and Variable Storage

**Purpose:** how `TwType` identifies a type, how enums and structs are registered, how a variable's
value is reached, and how a definition string turns into stored attributes.

**Source covered:** `include/AntTweakBar.h`, `src/TwMgr.h`, `src/TwMgr.c`, `src/TwBar.h`,
`src/TwBar.c`.

## The `TwType` identifier space

`TwType` is a plain integer enum, but only its low range holds the built-in types. Everything the
application registers at runtime is encoded as an integer in a reserved high range, so a single
`TwType` value can name a built-in type, a registered enum, a registered struct, a fixed-size string
or a custom type.

```mermaid
flowchart LR
    A["Built-ins<br/>0 … ~25<br/><i>TW_TYPE_BOOL32, TW_TYPE_FLOAT,<br/>TW_TYPE_COLOR3F, TW_TYPE_QUAT4F …</i>"]
    B["Internal types<br/>0xfff1 … 0xfff6<br/><i>TW_TYPE_SHORTCUT, TW_TYPE_BUTTON,<br/>TW_TYPE_HELP_ATOM/GRP/HEADER/STRUCT</i>"]
    C["Structs<br/>0x10000000 + index<br/><i>TW_TYPE_STRUCT_BASE</i>"]
    D["Enums<br/>0x20000000 + index<br/><i>TW_TYPE_ENUM_BASE</i>"]
    E["Fixed strings<br/>0x30000000 + size<br/><i>TW_TYPE_CSSTRING(n)</i>"]
    F["Custom types<br/>0x40000000 + index<br/><i>TW_TYPE_CUSTOM_BASE</i>"]
    A --- B --- C --- D --- E --- F
```

The bases are declared in `src/TwMgr.h`:

```c
static const TwType TW_TYPE_STRUCT_BASE   = (TwType)(0x10000000);
static const TwType TW_TYPE_ENUM_BASE     = (TwType)(0x20000000);
static const TwType TW_TYPE_CSSTRING_BASE = TW_TYPE_CSSTRING(0);   /* 0x30000000 */
static const TwType TW_TYPE_CUSTOM_BASE   = (TwType)(0x40000000);
#define TW_CSSTRING_SIZE(type)  ((int)((type)&0xfffffff))
```

Because ids are *base + index*, looking a type up is arithmetic, not a search:

```c
if( _Type>=TW_TYPE_STRUCT_BASE && _Type<TW_TYPE_STRUCT_BASE+(TwType)g_TwMgr->m_Structs.count )
    CStruct *s = &g_TwMgr->m_Structs.items[_Type-TW_TYPE_STRUCT_BASE];
```

> [!NOTE]
> Registered ids are never recycled and registration order decides them, so a `TwType` returned by
> `TwDefineEnum()` stays valid for the life of the process — but is not stable across runs if
> registration order changes.

### Internal types you will meet in the code

`TW_TYPE_SHORTCUT`, `TW_TYPE_BUTTON`, and the help bar's `TW_TYPE_HELP_GRP`, `TW_TYPE_HELP_ATOM`,
`TW_TYPE_HELP_HEADER`, `TW_TYPE_HELP_STRUCT` (`src/TwMgr.h`). They are ordinary atoms as far
as the tree is concerned; only drawing treats them specially.

`TW_TYPE_CDSTDSTRING` (0xfff7) and the `TW_TYPE_STDSTRING_VS200x` ABI-disambiguation values were
removed with `TW_TYPE_STDSTRING` during the C99 rewrite.

## Enums — `CEnum`

`TwDefineEnum()` appends to `g_TwMgr->m_Enums` and returns `TW_TYPE_ENUM_BASE + index`. If a name is
given and already registered, the existing slot is **reused and replaced** rather than duplicated,
so calling `TwDefineEnum("Mode", …)` twice updates the same type.

```c
typedef struct CEnumEntry { unsigned int Value; sds Label; } CEnumEntry;
typedef struct CEnum { sds m_Name; CEnumEntryArray m_Entries; } CEnum;
```

> [!IMPORTANT]
> `m_Entries` is kept **sorted ascending by `Value`** at all times. This replaced a `std::map`, whose
> ordering the enum popup list relies on when it builds its buttons — losing the sort silently
> reorders what the user sees rather than crashing. Always go through `CEnum_Clear()`,
> `CEnum_InsertOrReplace()` and `CEnum_Find()` instead of touching `.items` directly.

`TwDefineEnumFromString()` is a convenience wrapper that splits a comma-separated label list and
assigns values 0, 1, 2, … in order.

Registering an enum also deletes any open popup bar first, since the popup may be showing entries
that are about to change.

## Structs — `CStruct`

`TwDefineStruct()` appends to `g_TwMgr->m_Structs` and returns `TW_TYPE_STRUCT_BASE + index`.

```c
typedef struct CStructMember {
    sds m_Name, m_Label; TwType m_Type; size_t m_Offset; sds m_DefString; size_t m_Size; sds m_Help;
} CStructMember;

typedef struct CStruct {
    sds m_Name; CStructMemberArray m_Members; size_t m_Size;
    TwSummaryCallback m_SummaryCallback; void *m_SummaryClientData; sds m_Help;
    bool m_IsExt; size_t m_ClientStructSize;
    TwStructExtInitCallback  m_StructExtInitCallback;
    TwCopyVarFromExtCallback m_CopyVarFromExtCallback;
    TwCopyVarToExtCallback   m_CopyVarToExtCallback;
    void *m_ExtClientData;
} CStruct;
```

A struct variable is not a leaf: `AddVar()` expands it into a `CTwVarGroup` containing one child
atom per member, each pointing at `base + m_Offset`. Folding the group shows the summary string
produced by `m_SummaryCallback`.

### "Ext" structs — how colours and quaternions work

The `m_IsExt` half of `CStruct` exists for types whose *edited* representation differs from the
client's storage. `TwDefineStructExt()` registers a struct with three extra callbacks
(`m_StructExtInitCallback`, `m_CopyVarFromExtCallback`, `m_CopyVarToExtCallback`) that convert
between the client's value and an internal "ext" object.

This is how the built-in composite types are implemented: the manager registers them at init and
stores their ids in `m_TypeColor32`, `m_TypeColor3F`, `m_TypeColor4F`, `m_TypeQuat4F`,
`m_TypeQuat4D`, `m_TypeDir3F`, `m_TypeDir3D`. So `TW_TYPE_COLOR3F` is, internally, a registered
struct whose ext object carries the extra editing state (HLS/RGB mode, alpha, colour order) that the
client's three floats cannot hold.

## Proxies — binding callback-backed structs

Two more structures bridge `TwAddVarCB` with struct types and custom widgets:

| Struct | Holds |
|---|---|
| `CStructProxy` | `m_Type`, `m_StructData`, `m_StructExtData`, the struct-level set/get callbacks and client data, plus the custom-widget callbacks (`m_CustomDrawCallback`, `m_CustomMouseMotionCallback`, `m_CustomMouseButtonCallback`, `m_CustomMouseLeaveCallback`) |
| `CMemberProxy` | `m_StructProxy`, `m_MemberIndex`, and back-pointers `m_Var`, `m_VarParent`, `m_Bar` |

Both are allocated as individually malloc'd singly-linked-list nodes (`CStructProxyNode`,
`CMemberProxyNode`) hanging off `CTwMgr.m_StructProxies` / `m_MemberProxies`. The reason is
**address stability**: proxy addresses are captured long-term as callback client data and inside the
persistent variable tree, so a growable array that might `realloc` would be unsafe. Nodes are only
appended, never individually removed, and are freed together at manager teardown.

## How an atom reaches its value

A `CTwVarAtom` stores the value access strategy, not the value:

| Added with | Fields used | Behaviour |
|---|---|---|
| `TwAddVarRW()` | `m_Ptr` | Read and write the client's memory directly |
| `TwAddVarRO()` | `m_Ptr`, `m_ReadOnly = true` | Read directly; the UI refuses edits |
| `TwAddVarCB()` | `m_SetCallback`, `m_GetCallback`, `m_ClientData` | Call the application on every read and write |
| `TwAddButton()` | `m_Val.m_Button.m_Callback` | Fire a callback on click; there is no value |

`CTwVarAtom_IsReadOnly()` encodes an important rule: an atom that is **neither** a button **nor**
has a set-callback **nor** a pointer is forced read-only regardless of its flag — you cannot make an
unbacked variable writable.

Conversion between the stored representation and what the UI needs goes through four functions in
`src/TwBar.c`:

| Function | Purpose |
|---|---|
| `CTwVarAtom_ValueToString()` | Render for display and for value-column width fitting |
| `CTwVarAtom_ValueToDouble()` | Uniform numeric view for sliders and the RotoSlider |
| `CTwVarAtom_ValueFromDouble()` | Write back a numeric edit, honouring min/max/step |
| `CTwVarAtom_MinMaxStepToDouble()` | Read the per-type limits out of the `CTwVal` union |

The per-type limits live in the union member matching `m_Type` (`m_Int32`, `m_Float32`, …), each
`{m_Min, m_Max, m_Step, m_Precision, m_Hexa}` — see [[Core-Data-Structures]].

## Definition strings: from text to stored attributes

`TwDefine()` is the single entry point for every attribute change. `TwAddVar*`'s `def` argument is
not a separate mechanism: `AddVar()` builds the variable, then synthesises a definition string and
calls `TwDefine()` with it.

```mermaid
flowchart TD
    A["TwDefine(\" `Bar`/`Count` min=1 max=100 \")<br/><i>TwMgr.c</i>"]
    B["ParseToken()<br/><i>tokenise name and key=value pairs</i>"]
    C["GetBarVarFromString()<br/><i>resolve bar, var, parent group, index</i>"]
    D["BarVarHasAttrib()<br/><i>attribute name → numeric id</i>"]
    E["BarVarSetAttrib()<br/><i>dispatch on what was resolved</i>"]
    F["CTwMgr_SetAttrib()<br/><i>GLOBAL attributes</i>"]
    G["CTwBar_SetAttrib()<br/><i>bar attributes</i>"]
    H["CTwVar_SetAttrib()<br/><i>variable attributes</i>"]
    I["CTwVarAtom_SetAttrib()"]
    J["CTwVarGroup_SetAttrib()"]
    K["CTwVar_SetCommonAttrib()<br/><i>shared fallback</i>"]

    A --> B --> C --> D --> E
    E -->|"no bar"| F
    E -->|"bar, no var"| G
    E -->|"bar + var"| H
    H -->|"m_Kind == ATOM"| I
    H -->|"m_Kind == GROUP"| J
    I -->|"not an atom attribute"| K
    J -->|"not a group attribute"| K
```

Name→id lookup and id→action are deliberately split: `…HasAttrib()` maps a string to a numeric id
(and reports whether the attribute expects a value), and `…SetAttrib()`/`…GetAttrib()` switch on
that id. Adding a parameter means touching both.

The three shared fallbacks — properties common to atoms *and* groups — are
`CTwVar_HasCommonAttrib()`, `CTwVar_SetCommonAttrib()` and `CTwVar_GetCommonAttrib()`. Each concrete
dispatcher calls the matching one when it does not recognise the id itself.

> [!NOTE]
> These were named `CTwVar_*AttribBase()` until a 2026 naming pass. The lookup variant also lost a
> parameter in the process: `CTwVar_HasCommonAttrib(const char *_Attrib, bool *_HasValue)` no longer
> takes a `CTwVar *`, because a pure name→id mapping never needed the variable.

### The attribute id enums

Four enums, all in `src/TwBar.c`, each continuing where the shared one ends:

| Enum | Ids | Applies to |
|---|---|---|
| `EVarAttribs` (`:958`) | `V_LABEL`, `V_HELP`, `V_GROUP`, `V_SHOW`, `V_HIDE`, `V_READONLY`, `V_READWRITE`, `V_ORDER`, `V_VISIBLE`, `V_FULL_WIDTH`, `V_ALIGN_RIGHT`, `V_ALIGN_LEFT`, `V_ENDTAG` | every variable |
| `EVarAtomAttribs` (`:1249`) | `VA_KEY_INCR`, `VA_KEY_DECR`, `VA_MIN`, `VA_MAX`, `VA_STEP`, `VA_PRECISION`, `VA_HEXA`, `VA_DECIMAL`, `VA_TRUE`, `VA_FALSE`, `VA_ENUM`, `VA_VALUE`, `VA_LINES` | leaf variables |
| `EVarGroupAttribs` (`:2301`) | `VG_OPEN`, `VG_CLOSE`, `VG_OPENED`, `VG_TYPEID`, `VG_VALPTR`, `VG_ALPHA`, `VG_NOALPHA`, `VG_COLORALPHA`, `VG_HLS`, `VG_RGB`, `VG_COLORMODE`, `VG_COLORORDER`, `VG_ARROW`, `VG_ARROWCOLOR`, `VG_AXISX`, `VG_AXISY`, `VG_AXISZ`, `VG_SHOWVAL` | groups, colours, quaternions |
| `EBarAttribs` (`:3066`) | bar-level ids | bars |

Note `VA_KEY_INCR` accepts both `keyincr` and `key`; `VA_VALUE` accepts `val` and `value`; several
`VG_*` ids exist only for backward compatibility (`open`/`close` superseded by `opened`, `alpha`/
`noalpha` by `coloralpha`, `hls`/`rgb` by `colormode`). The user-facing vocabulary is catalogued in
[[Variable-Parameters-Reference]] and [[Bar-Parameters-Reference]].

### Boolean attributes and the inversion trick

All boolean attributes share one helper in `src/TwBar.c`:

```c
static int SetBoolAttrib(bool *_Field, const char *_Value, TwBar *_Bar, bool _Invert);
```

It parses `true`/`false`/`1`/`0`, optionally negates, writes the field, and marks the bar
out-of-date only if the value actually changed. The `_Invert` parameter exists so that two opposite
attribute names can share one stored field:

```c
case V_FULL_WIDTH:  return SetBoolAttrib(&_Var->m_FullWidth,  _Value, _Bar, false);
case V_ALIGN_RIGHT: return SetBoolAttrib(&_Var->m_AlignRight, _Value, _Bar, false);
case V_ALIGN_LEFT:  return SetBoolAttrib(&_Var->m_AlignRight, _Value, _Bar, true);
```

`align_left` and `align_right` are therefore mutually exclusive *by construction* — there is only
one field — and `align_left=false` means exactly `align_right=true`.

## Adding a variable end to end

`TwAddVarRW()`, `TwAddVarRO()`, `TwAddVarCB()`, `TwAddButton()` and `TwAddSeparator()` all converge
on `AddVar()` in `src/TwMgr.c`, which:

1. rejects the call if the library is not initialised or the name is already taken;
2. decides the shape from `_Type` — a plain atom, or, for a struct/ext type, a `CTwVarGroup` with one
   child atom per member (creating a `CStructProxy`/`CMemberProxy` when the access is callback-based);
3. applies per-type defaults via `CTwVarAtom_SetDefaults()` (min/max/step/precision for numerics,
   true/false labels for booleans, …);
4. appends the new node to the bar's `m_VarRoot.m_Vars`;
5. if a `def` string was supplied, synthesises `` `BarName`/`VarName` <def> `` and calls `TwDefine()`;
6. marks the bar out of date so the next `TwDraw()` recomputes layout.

Step 5 is why a `def` passed to `TwAddVarRW()` and a later `TwDefine()` behave identically, and why
an invalid parameter in `def` reports the same parse error.

## Where to go next

- [[Variable-Parameters-Reference]] — the user-facing parameter vocabulary
- [[Widgets-and-Layout]] — what the stored attributes do to the layout
- [[Extending-AntTweakBar]] — adding a parameter or a type, step by step
- [[Core-Data-Structures]] — the structs referenced throughout this page

---

*Written against commit `2209055`. Function and type names are the stable anchor.*
