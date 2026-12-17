# BlueprintOracle — agent guide: converting a Blueprint to C++

This plugin turns a binary Blueprint into clean JSON/text you can read and reason
about. This document is the playbook for an AI agent (or a human) to go from a
`.uasset` Blueprint to an equivalent C++ class.

The golden rule: **the engine already did the hard part.** BlueprintOracle loads
each Blueprint with Unreal itself, so the graph it gives you is correct and
version-accurate. Do not try to parse `.uasset` bytes yourself — run the oracle and
read its output.

**On UE 5.9 or later, choose the tool first.** Epic's built-in MCP server is faster for reading and small edits in an
editor that is already open. This plugin is the better choice for batches, migrations, Blueprints with broken nodes (the
MCP server can't read those as text), bytecode, and for checking an edit independently. Gaps, timings and traps are in the README:
[BlueprintOracle or Epic's MCP server?](README.md#ue-59-blueprintoracle-or-epics-mcp-server).

---

## Step 0 — Build & run the oracle

It's an `UncookedOnly` editor module, so it compiles with your editor target.

```
UnrealEditor-Cmd.exe <YourProject>.uproject -run=BlueprintOracle \
    -dir=/Game/Path/To/Blueprints \
    -out="<some output dir>" \
    -unattended -nullrhi -nosplash -nopause -log
```

- `-dir=/MountPoint` — every Blueprint under a content path (recursive, registry-filtered).
- `-asset=/Game/Foo/BP_A,/Game/Bar/BP_B` — specific blueprints (package paths, comma-separated).
- Startup takes about 15 s with warm caches (~1–2 min cold); each Blueprint then takes well under 1 s. **Batch many per run.**

For each `<Asset>` you get four UTF-8 files. Use them in this priority:

| File | Use it for |
|------|-----------|
| `<Asset>.graph.json` | **Everything.** Class shape + full per-graph logic. This is what you read. |
| `<Asset>.disasm.txt` | Cross-check exact runtime behavior / operator semantics when a graph node is ambiguous. |
| `<Asset>.nodes.txt`  | Human eyeball of a single graph (T3D), for spot checks. |
| `<Asset>.layout.json`| Rarely needed; low-level linker tables. |

---

## Step 1 — Read the class shape from `graph.json`

```jsonc
{
  "asset": "BP_Foo",
  "parentClass": "/Script/Engine.Actor",          // C++ base to inherit from
  "generatedClass": "BP_Foo_C",
  "interfaces": ["/Script/Mod.SomeInterface"],     // -> public ISomeInterface
  "variables": [
    { "name": "Health", "category": "Stats",
      "type": { "category": "float", "container": "None" }, "defaultValue": "100.0" }
  ],
  "components": [
    { "variableName": "Mesh", "componentClass": "/Script/Engine.StaticMeshComponent",
      "parentAttachment": "", "properties": { "RelativeLocation": "(X=0,Y=0,Z=50)" } }
  ],
  "inheritedOverrides": [                          // parent-Blueprint components this one changes
    { "variableName": "Movement", "componentClass": "...", "properties": { "MaxSpeed": "900" } }
  ],
  "graphs": [ { "name": "...", "nodes": [ ... ] } ]
}
```

Map these directly:

- **`parentClass`** → the C++ `class AYourClass : public <ParentCpp>`. If the parent is
  itself a Blueprint (`.../X_C`), port that first or derive from its eventual C++ base.
- **`interfaces`** → add the `I...` interface(s) to the class and implement their members.
- **`variables[]`** → `UPROPERTY()` members. Translate `type`:
  - `category` is the pin category: `bool`, `int`, `int64`, `real`(+`subCategory` `float`/`double`),
    `byte`, `name`, `string`, `text`, `struct`, `object`/`class`/`softobject`(+`subCategoryObject` = the type),
    `enum`.
  - `container`: `None` → scalar, `Array` → `TArray<>`, `Set` → `TSet<>`, `Map` → `TMap<>`.
  - `subCategoryObject` is the fully-qualified type for struct/object/enum pins.
  - A `mcdelegate` variable → `DECLARE_DYNAMIC_MULTICAST_DELEGATE` + `UPROPERTY(BlueprintAssignable)`.
- **`components[]`** → `CreateDefaultSubobject<...>(TEXT("<variableName>"))` in the constructor;
  `parentAttachment` tells you what to `SetupAttachment` to (empty = root). `properties` holds the
  settings the template changes from its class defaults (Unreal's text form), which become the
  constructor's assignments.
- **`inheritedOverrides[]`** → components declared in a parent Blueprint whose settings this one
  changes; `properties` is the difference from the parent's template.

---

## Step 2 — Reconstruct each function/graph

Every graph in `graphs[]` is a node list. Each node:

```jsonc
{
  "guid": "….",               // unique id; pins reference nodes by this
  "class": "K2Node_CallFunction",
  "title": "Set Static Mesh",
  "memberName": "SetStaticMesh", // function/variable/event name, when applicable
  "posX": 0, "posY": 0, "comment": "",
  "pins": [
    { "id": "…", "name": "Mesh", "direction": "Input",
      "type": { "category": "object", "subCategoryObject": "/Script/Engine.StaticMesh" },
      "defaultValue": "", "defaultObject": "", "defaultText": "",
      "linkedTo": [ { "node": "<other node guid>", "pin": "<other pin id>" } ] }
  ]
}
```

**Connectivity model:** a wire is `linkedTo` — it names the *other* node's guid and
the *other* pin's id. Build two indexes once: `node_by_guid` and `pin_by_id`.

**Control flow (execution):** pins with `type.category == "exec"`.
1. Find the entry node: `class` in `K2Node_FunctionEntry` (functions), `K2Node_Event` /
   `K2Node_CustomEvent` (event graph). Its Output exec pin starts the chain.
2. Follow the Output exec pin's `linkedTo` to the next node's Input exec pin; emit that
   node as a statement; repeat from its Output exec pin.
3. Branches (`K2Node_IfThenElse`) have `Then`/`Else` exec outputs; `K2Node_ExecutionSequence`
   has `Then0..N` (run in order); loops feed an exec pin back upstream.

**Data flow (expressions):** non-exec pins. To get an Input pin's value:
- If it has `linkedTo`, recurse into the source Output pin's node and build an expression.
- Else use the literal: `defaultObject` (asset/object), else `defaultValue`, else `defaultText`.

**Common node classes → C++:**

| K2Node class | Meaning |
|---|---|
| `K2Node_CallFunction` / `CallParentFunction` | `memberName(args...)` (args = non-exec input pins). Parent call → `Super::memberName(...)`. |
| `K2Node_VariableGet` / `VariableSet` | read / `memberName = value;` |
| `K2Node_Event` / `CustomEvent` | an entry point; map to a `UFUNCTION` (override or `BlueprintImplementableEvent`/native event). |
| `K2Node_IfThenElse` | `if (Condition) {Then} else {Else}` |
| `K2Node_ExecutionSequence` | run `Then0`, `Then1`, … in order |
| `K2Node_DynamicCast` | `Cast<T>(obj)` + branch on success |
| `K2Node_Knot` | reroute — pass straight through (follow its single input) |
| `K2Node_MakeStruct` / `BreakStruct` | struct literal / member access (`s.Field`) |
| `K2Node_VariableGet` of a component | the component pointer |
| `K2Node_CallDelegate` | `Delegate.Broadcast(...)` |
| `K2Node_GetArrayItem` / `CallArrayFunction` | array indexing / `UKismetArrayLibrary` calls |
| `K2Node_Self` | `this` |
| `K2Node_Timeline`, `K2Node_*Delay`, latent calls | latent/async — needs timers/timelines/latent actions in C++, not a straight line. Flag these. |

The function's signature comes from the entry node's Output pins (parameters) and the
`K2Node_FunctionResult` node's Input pins (return values / out-params).

---

## Step 3 — Worked example

Take a `BP_Lamp` actor (parent `Actor`, a `PointLightComponent` named `LampLight`, a
`bool bIsPowered`, and a struct variable `LampSettings`). Its `SetPowered(bool NewState)`
function `graph.json` reduces (entry → exec chain, data pins resolved through Knots and a
BreakStruct) to:

```
bIsPowered = NewState;
LampLight->SetIntensity(LampSettings.Brightness);
LampLight->SetVisibility(NewState);
```

→ C++:

```cpp
void ABP_Lamp::SetPowered(bool NewState)
{
    bIsPowered = NewState;
    LampLight->SetIntensity(LampSettings.Brightness);
    LampLight->SetVisibility(NewState);
}
```

A small reference reconstructor that walks `graph.json` into pseudocode like the above
is straightforward (~150 lines): index pins by id, follow exec pins for statements and
data pins for expressions, special-casing the node table above. Build one once and reuse
it across every Blueprint.

---

## Step 4 — Verify

- **Compile** the generated C++ against your editor target; fix types/signatures.
- For any node whose meaning you're unsure of (operators, conversions, enum equality),
  open `<Asset>.disasm.txt` and read the bytecode for that function — it's the exact
  executed semantics.
- Behaviorally diff against the original Blueprint in-editor where feasible.

---

## Gotchas (read before trusting a name)

- **Core Redirects.** A `.uasset` stores the names it had when last saved. The engine
  applies `+ClassRedirects` / `+FunctionRedirects` / `+PropertyRedirects` from
  `Config/*.ini` at load time. The oracle output reflects the **post-load** (current)
  names, which is what you want — but if you also read raw bytes elsewhere, resolve
  through the project's redirects first.
- **Defaults aren't serialized.** A variable/pin only appears with a value if it differs
  from the class default; absent = default (0 / empty / false).
- **Pure vs impure nodes.** Pure nodes (no exec pins — most getters, math, casts-as-pure)
  are pulled in as expressions wherever their output is used, possibly multiple times.
- **Macros are expanded.** Blueprint macros (e.g. `ForEachLoop`, `IsValid`) appear as
  their expanded `K2Node_*` nodes (Knots, branches, sequences), not a single call.
- **Latent / timeline / event-driven flow** does not map to a straight function body —
  flag it for manual handling (timers, timelines, latent actions, delegates).
- **Multiple graphs share state** via member variables; reconstruct per-graph, then the
  class holds the variables.

---

## Write side — scripting the migration (editing blueprints)

Reading a BP gets you the C++. The other half of a migration is *changing the blueprints* that
call it — reattaching call sites to the new C++, remapping params, reparenting, deleting graphs
that C++ now owns. The oracle can do all of this programmatically (the verified API + the
`-selftest` proof are in the README). These are the load-bearing moves. Each runs in the editor
commandlet; **compile-gate and save after each asset** (see the end).

You normally don't hand-write this C++. The common moves are exposed as a **declarative,
compile-gated `-migrate` mode** (below); the raw API (Moves 1–4) is what each op does under the
hood, and what you reach for when an edit isn't yet covered by an op.

### Driving it: the `-migrate` spec

```
UnrealEditor-Cmd.exe <Project>.uproject -run=BlueprintOracle -migrate -spec="<path>.json" \
    -unattended -nullrhi -nosplash -nopause -log          # dry run (default): edits in memory,
                                                           # compiles, reports — saves nothing
# add -commit to write .uasset(s), but only for assets that compiled clean:
    ... -migrate -spec="<path>.json" -commit
```

The spec is a list of assets, each with an **ordered** list of ops. Each asset is loaded, its ops
applied in order, `RefreshAllNodes`'d, then **compile-gated** (`FCompilerResultsLog`): it is saved
only on 0 errors and only with `-commit` (read-only working-copy files are cleared first). Dry-run
reports every asset's error/warning count without touching disk — always dry-run first.

```jsonc
{
  "assets": [
    {
      "package": "/Game/Blueprints/BP_MyComponent",
      "ops": [
        { "op": "removeGraph", "name": "DoThingBP" },          // delete a BP graph C++ now owns
        { "op": "removeVar",   "name": "LocalCounter" },       // delete a member var (now inherited)
        { "op": "reparent",    "newParent": "/Script/MyModule.MyComponentBase" }
      ]
    }
  ]
}
```

| op | fields | does | = Move |
|----|--------|------|--------|
| `reparent` | `newParent` (class path) | set `ParentClass` + `RefreshAllNodes` | 3 |
| `removeGraph` | `name` | `RemoveGraph` (idempotent: warns + skips if absent) | 3 |
| `removeVar` | `name` | `RemoveMemberVariable` | 4 |
| `replaceVarRefs` | `from`, `to` | `ReplaceVariableReferences` (rename all use sites) | 4 |
| `redirectCall` | `fromMember`, `toMember`, `toClass`, `graph?`, `node?` | retarget every matching `CallFunction` (or only the one with GUID `node`) + `ReconstructNode` (auto-rewire by pin name) | 1 |
| `setCallPinDefault` | `member`, `pin`, `value`, `graph?` | reconstruct the call node, write a literal onto an input pin, **strip orphaned pins** | 2 (repair) |
| `spliceCall` | `graph`, `member`, `self`/`class`, `out?`, `into`, `inputs[]`, `pos?` | create a `CallFunction` and use its output (`out`, default `ReturnValue`) to **drive an existing input pin** (`into` = `{node:<guid>, pin}`, breaking that pin's current source), wiring the new call's `inputs[]` (`{pin, node:<guid>, fromPin}`) from existing node output pins. Existing nodes are addressed by GUID (as emitted in `graph.json`), pins by name. Gates/transforms one wire without rebuilding the whole graph. The new node goes at `pos` (`{x, y}`) if given, else just left of the `into` node. | 2 (general) |
| `addVar` | `name`, `category`, `struct?`/`class?`/`sub?`, `container?`, `exposeOnSpawn?` | `AddMemberVariable` with a pin type built from the spec (category = bool/int/byte/real(+sub)/name/string/text/struct/object/class; `container` = Array/Set). `exposeOnSpawn:true` marks it instance-editable + `CPF_ExposeOnSpawn` so it surfaces as a pin on `CreateWidget`/`SpawnActor`/`ConstructObject` callers — then `connectPins` can drive it (commit the asset first so the caller's class reconstructs the new pin). | 4 |
| `removeNode` | `graph`, `node` (guid) | remove a node from a graph (e.g. an orphaned `BreakStruct` after a `spliceCall` retarget). | — |
| `retargetVarRef` | `graph`, `node` (guid), `toVar`, `toClass?` | point a `VariableGet`/`VariableSet` at a different member (`toClass` external, else self) + `ReconstructNode` so its value pin takes the new type. E.g. swap a read of a legacy array member for an inherited canonical one. | 4 |
| `breakLinks` | `graph`, `node` (guid), `pin` | break every link of one pin; any pin left orphaned and unlinked (it or its former partners) is removed. Clears a stale wire from a changed signature (e.g. a delegate param that no longer exists) before `connectPins` wires the replacement. | — |
| `connectPins` | `graph`, `from` (`{node,pin}`), `to` (`{node,pin}`) | connect two existing pins (exec or data), breaking the `to` pin's current links first. E.g. rewire exec flow to bypass a removed loop. | — |
| `retypeParam` | `graph`, `param`, `category`, `struct?`/`class?`/`sub?`, `container?` | change a BP function's parameter type (FunctionEntry inputs / FunctionResult outputs editable pins) + `ReconstructNode`. **Changes the function signature** — the call sites' now-mismatched wires must be fixed (splice converters) in the same migration for a clean compile. | 4 |
| `buildBody` | `graph`, `nodes[]`, `links[]`, `append?` | author a function body **or the `EventGraph`** from a node+link spec (see §buildBody). Default **replaces** the body (keeps a function's entry/result; an EventGraph is emptied, ghost events included); `append:true` **adds to** the existing body. The general node-graph authoring op. | 2/4 |
| `addComponent` | `name`, `class`, `parent?`, `properties?` | add a component to the construction script (`name` = its variable). `parent` = a component variable to attach to (none = a root). `properties` set on the template (see §Property values). | — |
| `setComponentProperties` | `component`, `properties` | set properties on a component template the Blueprint adds. | — |
| `setDefaults` | `properties` | set class defaults (the CDO), e.g. `{"AutoReceiveInput": "Player0"}`; compiles first so the CDO is current. | — |
| `compile` | — | compile mid-spec, so components/variables added by earlier ops are members that later ops (`variableGet`, `componentEvent`) can reference. | — |

`graph?` (optional) restricts an op to one named graph; omit to apply across all graphs of the asset.

**Content fix (DataTables, not Blueprints):** `-settablefield -table=<path> -row=<name> -field=<authoredName> -value=<int> [-commit]` sets a byte/enum/int field on a DataTable row (top-level or one level of nested struct, matched by authored name) and saves the `.uasset`. Dry-run by default. For correcting content like an item's `EquippedSlot`.

### buildBody — author/extend a function body from a node spec

The general graph-authoring op. It rebuilds (or, with `append:true`, extends) a function graph from a
declarative `nodes[]` + `links[]` spec — so you can lay down a small subgraph (a call chain, a branch, a
converter) without hand-writing `FGraphNodeCreator` C++. Replace mode keeps only the FunctionEntry/Result
and strips the rest; append mode keeps the whole body and adds to it.

```jsonc
{ "op": "buildBody", "graph": "MyFunction",
  "append": false,                              // false (default) = replace body; true = add to it
  "nodes": [
    { "id": "call", "kind": "callFunction", "self": true, "member": "DoThing" },
    { "id": "br",   "kind": "branch" },
    { "id": "cast", "kind": "cast", "to": "/Game/BP_Foo.BP_Foo_C" },
    { "id": "name", "kind": "variableGet", "var": "ItemID" },
    { "id": "mk",   "kind": "makeStruct", "struct": "/Script/CoreUObject.LinearColor",
      "defaults": [ { "pin": "R", "value": "1.0" } ] }
  ],
  "links": [
    { "from": "$entry:then", "to": "call:execute" },
    { "from": "call:then",   "to": "$result:execute" },
    { "from": "name:ItemID", "to": "cast:Object" }
  ]
}
```

**Node `kind`s:**

| kind | fields | makes / output pin |
|---|---|---|
| `callFunction` | `member`, `self:true` *or* `class` (path) | a `CallFunction`. Self-member or external. |
| `breakStruct` / `makeStruct` | `struct` (path), `defaults?` | break/make a struct. UserDefinedStruct member pins are matched by **authored field-name prefix** (the `Field_<idx>_<guid>` suffix is stripped), so reference `IsEquipped`, not the mangled name. |
| `callDelegate` | `delegate` (name), `defaults?` | call a multicast delegate (`SetFromProperty`, self-context). |
| `cast` | `to` (class path) | a **pure** `DynamicCast`. Link the object in via `<id>:Object`, the result out via `<id>:result` (the awkward `As<Class>` pin name is aliased). For a C++ `AActor*`→BP-typed downcast. |
| `branch` | — | a `K2Node_IfThenElse`. Pins: `execute` (in), `Condition` (in bool), `then` / `else` (out). |
| `variableGet` / `variableSet` | `var` (name), `class?` | a member `VariableGet`/`VariableSet` (components are variables too); **the value pin is the variable name** (`<id>:ItemID`). With `class`, another object's member (target pin `self`). |
| `event` | `member`, `class?` | override an inherited event, e.g. `ReceiveBeginPlay`, `ReceiveTick`. Exec out: `then`. |
| `componentEvent` | `component`, `delegate` | a component's multicast delegate as an event (On … (Component)). Outputs: `then` + the delegate's params by name. Needs the component to be a member (`compile` after `addComponent`). |
| `customEvent` | `name` | a custom event: callable by name, e.g. from `K2_SetTimer`'s `FunctionName`. Out: `then`. |
| `inputKey` | `key` (an `EKeys` name: `N`, `SpaceBar`, `LeftMouseButton`, …) | a key event; outputs `Pressed`, `Released`, `Key`. The actor needs input (e.g. `setDefaults` `AutoReceiveInput`). |
| `inputAction` | `action` (an action mapping name) | an action mapping event (legacy input); outputs `Pressed`, `Released`, `Key`. Needed for keys that aren't Blueprint-bindable, such as the XR controller keys (`OculusTouch_*`, `ValveIndex_*`), which only work through mappings. |
| `inputAxis` | `axis` (an axis mapping name) | an axis mapping event, fired every frame; outputs `then`, `AxisValue`. |
| `node` | `class` (a graph node class path), `properties?` | any other node type, its properties set (as in §Property values) before its pins are made. E.g. an Enhanced Input event: `{"kind":"node","class":"/Script/InputBlueprintNodes.K2Node_EnhancedInputAction","properties":{"InputAction":"/Game/Input/IA_Jump.IA_Jump"}}`, outputs `Started`, `Ongoing`, `Triggered`, `Completed`, `Canceled`, `ActionValue`. |
| `switchString` | `cases[]` | Switch on String: `execute` + `Selection` in; one exec out per case, named as the case, plus `Default`. |
| `sequence` | `outputs?` (default 2) | execution sequence: `execute` in, `then_0`…`then_N-1` out. |
| `self` | — | a Self node (out pin `self`). |
| `comment` | `text`, `size` `[w, h]` | a comment box (not linkable). |

**Per-node `pos`:** `[x, y]` (or `{x, y}`) places the node; without it nodes are stacked down the graph.

**Per-node `defaults`:** `[{ "pin": "<name>", "value": "<literal>" }]` writes a pin's literal default (incl.
struct literals like `(R=1.0,G=0.8,B=0.3,A=1.0)` and enum names like `BLEND_Opaque`), via the schema's
`TrySetDefaultValue`. Text pins take the string as text; object/class pins take an asset or class path
(`/Engine/BasicShapes/Plane.Plane`, which must load).

**Link refs** (`"nodeRef:pinName"`): node refs are `$entry`, `$result`, a spec `id`, or — **in `append`
mode only** — an existing node's 32-char GUID (as emitted in `graph.json`), so you can wire an existing
tail node's `then` into the appended chain. Pin names use the authored-prefix fallback (so struct member
pins resolve by clean name). Reports `N node(s), M link(s) ok, K failed` — a non-zero `failed` means a
pin/ref didn't resolve.

**Use replace** to gut a 100-node graph down to a single C++ call (e.g. `SomeFunction` →
`SomeFunctionMirrorIndex` + a `cast`). **Use append** to add behavior to a working graph without
disturbing it (e.g. add an equipped-state indicator to a widget's `SetUI`: append `variableGet ItemID →
breakStruct → branch(IsEquipped) → SetColorAndOpacity(self)`, wiring the existing tail node's `then` in).

### Creating content (`"create"`)

An asset entry with `"create"` makes the asset instead of loading it. The spec is the source of truth:
re-running it regenerates the asset, and `-commit` overwrites the old file. Order the entries so referenced
assets come first; they're in memory for the later entries even in a dry run.

```jsonc
{ "assets": [
  { "package": "/MyPlugin/Examples/RT_Canvas",
    "create": { "type": "renderTarget", "properties": { "SizeX": 256, "SizeY": 256, "RenderTargetFormat": "RTF_RGBA8" } } },
  { "package": "/MyPlugin/Examples/BP_Demo",
    "create": { "type": "blueprint", "parent": "/Script/Engine.Actor" },
    "ops": [                                              // then the usual ops, against the new Blueprint
      { "op": "addComponent", "name": "Root", "class": "/Script/Engine.SceneComponent" },
      { "op": "addComponent", "name": "Label", "class": "/Script/Engine.TextRenderComponent", "parent": "Root",
        "properties": { "Text": "INVTEXT(\"Hello\")", "RelativeLocation": "(X=0,Y=0,Z=100)" } },
      { "op": "compile" },
      { "op": "buildBody", "graph": "EventGraph", "nodes": [ ... ], "links": [ ... ] } ] },
  { "package": "/MyPlugin/Examples/DemoMap",
    "create": { "type": "level",
      "worldSettings": { "DefaultGameMode": "/Script/Engine.GameModeBase" },
      "actors": [
        { "class": "/MyPlugin/Examples/BP_Demo.BP_Demo_C", "label": "Demo", "location": [0, 0, 0] },
        { "class": "/Script/Engine.CameraActor", "location": [-600, 0, 150], "rotation": [0, 0, 0],   // pitch, yaw, roll
          "properties": { "AutoActivateForPlayer": "Player0" } } ] } }
] }
```

| `type` | fields | makes |
|---|---|---|
| `blueprint` | `parent` (class path) | a Blueprint; the entry's `ops` then run against it and it's compile-gated as usual |
| `renderTarget` | `properties` | a `TextureRenderTarget2D` (default 256×256 RGBA8, black) |
| `level` | `worldSettings?`, `actors[]` | a map (`.umap`): each actor has `class`, `label?`, `location?`, `rotation?`, `scale?` and `properties?` (dotted paths reach components, e.g. `"LightComponent.Intensity"`) |
| `asset` | `class`, `properties?` | any other asset class, e.g. an Enhanced Input action (`/Script/EnhancedInput.InputAction`, `{"ValueType": "Axis1D"}`) or mapping context (`/Script/EnhancedInput.InputMappingContext`, `{"DefaultKeyMappings": "(Mappings=((Action=/Game/Input/IA_Jump.IA_Jump,Key=SpaceBar)))"}`). Order the entries so the actions come before the context. |

**Property values** (`properties` everywhere): Unreal's text form, the same as copy/paste in the details
panel: `(X=1,Y=2,Z=3)`, `INVTEXT("text")`, an enum name (`Movable`, `Player0`), an asset path, or an array
`("a","b")`. JSON numbers and booleans are converted. A dotted path follows object properties
(`CameraComponent.FieldOfView`).

A worked example that generates a Blueprint (9 components, a 42-node EventGraph), a render target and a map:
TensorFlow-Unreal's `Tools/Examples/mnist_example.json`. To verify generated content beyond the compile gate,
play it: re-extract with the read side, then run the map (PIE) in an automation test.

**Ordering matters.** Do removals *before* a reparent so same-named C++ functions on the new parent
don't collide with the BP graphs mid-apply; reparent last. Reads cleanest as: strip what C++ owns,
then reparent onto it.

**When an op doesn't exist yet** for your edit (e.g. splicing a converter node mid-wire — Move 2's
general case), drop to the raw API below and add an op for it. The ops are thin wrappers over
exactly these calls.

### Move 1 — Reattach a BP function call to a C++ function (auto-rewire)

The most common move: a graph calls a Blueprint function (or BP library) whose logic now lives in
C++. If the C++ function uses the **same parameter names and compatible pin types**, the wires
reconnect themselves — no manual rewiring:

```cpp
// Walk every graph of the blueprint; redirect matching call nodes.
if (auto* Call = Cast<UK2Node_CallFunction>(Node))
    if (Call->FunctionReference.GetMemberName() == TEXT("DoThingBP"))
    {
        Call->FunctionReference.SetExternalMember(TEXT("DoThing"), UMyComponentBase::StaticClass());
        Call->ReconstructNode();   // rebuilds pins from the new function; reconnects wires by name
    }
```

Implication for the *C++* side: **name the new C++ functions and parameters to mirror the BP ones**
during migration. That single discipline turns every call-site rewire into the one-liner above.
(Renames can come later via `+FunctionRedirects` once the dust settles.)

### Move 2 — Redirect across a changed signature / struct param (pin remap + converters)

When the signature differs — e.g. the BP function took a legacy struct `S_LegacyData` but the C++
one takes `FMyData` — `ReconstructNode` drops the mismatched pins. Remap explicitly, splicing a
**converter node** where a *type* changed:

```cpp
// After redirect+reconstruct, matching pins are reconnected; the changed param pin is empty.
// Insert a converter between the original source and the new param:
FGraphNodeCreator<UK2Node_CallFunction> C(*Graph);
UK2Node_CallFunction* Conv = C.CreateNode();
Conv->FunctionReference.SetExternalMember(TEXT("MakeData"), UMyCompatLibrary::StaticClass());
C.Finalize();
OldSourcePin->MakeLinkTo(Conv->FindPin(TEXT("LegacyField"), EGPD_Input));             // feed the converter
Conv->FindPin(TEXT("ReturnValue"), EGPD_Output)->MakeLinkTo(NewCall->FindPin(TEXT("Data"), EGPD_Input));
```

Converter choices, by what changed:
- **Enum param changed** (e.g. a legacy `E_Foo` pin → a C++ `EFoo` pin): splice a matching
  enum-bridge function from your compat library (a `BlueprintPure` `LegacyToNew(uint8)` helper).
- **Whole struct changed** (a BP UserDefinedStruct → a C++ struct): the BP shim *breaks* the legacy
  struct (BP UserDefinedStructs have no C++ header, so they can't be passed whole to C++) and feeds
  the fields into a C++ `Make*` builder in your compat library. The reverse (C++ struct → legacy) is
  a native BP BreakStruct (the C++ struct *is* a BlueprintType) plus the enum bridges.

### Move 3 — Reparent onto a C++ base + strip migrated graphs

Once C++ owns a function, delete its BP graph; once a BP should derive from a C++ base, reparent:

```cpp
Blueprint->ParentClass = UMyComponentBase::StaticClass();   // reparent the BP onto its new C++ base
FBlueprintEditorUtils::RefreshAllNodes(Blueprint);
FBlueprintEditorUtils::RemoveGraph(Blueprint, MigratedFunctionGraph);   // drop the now-C++ function
FKismetEditorUtilities::CompileBlueprint(Blueprint);
```

### Move 4 — Swap a member variable's type / storage

```cpp
FEdGraphPinType T;
T.PinCategory = UEdGraphSchema_K2::PC_Struct;
T.PinSubCategoryObject = FMyData::StaticStruct();
T.ContainerType = EPinContainerType::Array;
FBlueprintEditorUtils::RemoveMemberVariable(Blueprint, TEXT("LegacyArray"));  // S_LegacyData[]
FBlueprintEditorUtils::AddMemberVariable(Blueprint, TEXT("Items"), T);        // FMyData[]
FBlueprintEditorUtils::ReplaceVariableReferences(Blueprint, TEXT("LegacyArray"), TEXT("Items"));
```
(References whose pin *type* also changed still need Move-2 converters at their use sites.)

### Always — verify the edit (closed loop)

An edit is "done" only when all hold:
1. The asset's own compile is clean — `-migrate`'s compile gate enforces this; **never save a
   non-compiling blueprint.** (0 warnings too: a dropped wire usually surfaces as a warning, not an
   error.)
2. **Re-extract the callers, not just the edited asset.** The compile gate only compiles the asset
   you edited. When you reparent/strip functions, the breakage lands in *other* packages that call
   them — and those don't recompile until loaded. So after `-commit`, run the read path on the
   migrated asset **and its callers** (find them by grepping prior extractions for
   `"memberName": "<func>"`), then grep the log for `[Compiler] ... pruned` / `... no longer exists`.
   This is how the two real Phase-1 caller bugs were caught; the single-asset gate was green for both.
3. Diff the re-read `graph.json` against the intended result (e.g. confirm the changed call node kept
   its wires / its literal default).

Run on a branch and commit per asset (or per op batch) so any bad edit is trivially reverted. Use
only the non-UI APIs (avoid `Open*Menu` variants) so it stays headless.

### Gotchas the closed loop catches (and how to pre-empt them)

For Move-1 auto-rewire to reconnect a caller's wires, the C++ pin **names** must mirror the BP
function's — and so must its **shape**. Mismatches the compiler reports as caller warnings:

- **Pure vs impure must match the call site, not the entry.** A BP function *entry* node always has a
  `then` exec pin even when the function is `BlueprintPure`, so don't infer purity there. Read it from
  the **callers**: if their `CallFunction` nodes have no exec pins, the function is pure → mark the
  C++ `BlueprintPure`. Get this wrong and the reconstructed caller node gains unconnected exec pins
  and the compiler *prunes* it (its output reads as default — a silent logic change). (Real case:
  `ItemEquippedAtIndex`.)
- **Return value → named pin.** A C++ `return` becomes the pin `ReturnValue`; a BP function's result
  pin has the author's name (e.g. `TotalWeight`). To reconnect, give the C++ function a **named
  out-param ref** (`void F(..., double& TotalWeight)`) instead of a return.
- **Param names with spaces/parens can't be mirrored** (`"Items Lost (Percent)"` is not a C++
  identifier). That pin won't auto-reconnect and its literal default is stranded on an orphaned pin —
  recover it with `setCallPinDefault` (reads the orphan's value, writes the canonical pin, strips the
  orphan).
- **Tell your warnings from the project's.** Re-extraction recompiles transitive deps, so you'll see
  pre-existing, unrelated warnings too. Confirm a warning is yours by checking the function/asset it
  names is actually one you touched.
