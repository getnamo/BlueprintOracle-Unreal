# BlueprintOracle-Unreal

An Unreal Engine editor commandlet that dumps **ground-truth Blueprint data to JSON/text** for static
analysis, documentation, and **agent-assisted Blueprint-to-C++ conversion and direct Blueprint Editing and Creation** from simple json op descriptions.

Blueprints are binary visual graphs, which are awkward to diff, review, or feed to an LLM. BlueprintOracle
loads each Blueprint with the engine itself (so deserialization is always correct and version-accurate) and
exports a clean, text-friendly representation of its full logic.

[Discord Server](https://discord.gg/qfJUyxaW4s)

## What it emits

Per Blueprint, into your chosen output directory (all UTF-8):

| File | Contents |
|------|----------|
| `<Asset>.graph.json` | **Primary.** Every graph's nodes + pins + full `LinkedTo` connectivity, plus parent class, implemented interfaces, typed variables, and components. The structured logic source. |
| `<Asset>.layout.json` | Linker export/import tables with byte offsets (for low-level tooling / cross-referencing the raw `.uasset`). |
| `<Asset>.nodes.txt` | `FEdGraphUtilities::ExportNodesToText` per graph — the clipboard T3D representation. |
| `<Asset>.disasm.txt` | `FKismetBytecodeDisassembler` output per compiled `UFunction` — the executed bytecode. |

## Usage

It's an `UncookedOnly` editor module, so it builds with your editor target and runs headless:

```
UnrealEditor-Cmd.exe <YourProject>.uproject -run=BlueprintOracle ^
    -dir=/Game/Blueprints ^
    -out="C:/path/to/output" ^
    -unattended -nullrhi -nosplash -nopause -log
```

Arguments:

- `-dir=/MountPoint` — enumerate every Blueprint under a content path via the asset registry (skips
  textures/meshes/data assets automatically). Recursive.
- `-asset=/Path/A,/Path/B` — process specific Blueprint package paths.
- `-out=<dir>` — output directory (defaults to `<Project>/Saved/BlueprintOracle`).

At least one of `-dir` / `-asset` is required.

Performance: editor startup dominates (about 15 s with warm caches, ~1–2 min cold); each Blueprint then extracts in
well under 1 s, so batch as many as possible into a single invocation. UE 5.9 also has an MCP server that reads
Blueprints in an open editor: see [which to use when](#ue-59-blueprintoracle-or-epics-mcp-server).

It also dumps **UserDefinedStruct** and **UserDefinedEnum** assets (`<Asset>.struct.json` /
`<Asset>.enum.json`) — field names + C++ types for structs, and authored name + display name +
value for enum entries (which resolves Blueprint's opaque `NewEnumeratorN` names).

## Converting a Blueprint to C++

See **[AGENTS.md](AGENTS.md)** for the step-by-step playbook (for an AI agent or a
human): how to run the oracle, read `graph.json`, map nodes/pins/variables/components to
C++, and the gotchas (Core Redirects, unserialized defaults, macros, latent flow).

## Editing blueprints programmatically (write side)

The oracle runs in full editor context, so it can also **edit** blueprints the way the editor
does — driven from a commandlet instead of by hand. This makes bulk refactors and BP→C++
migrations scriptable and verifiable: edit, compile, then re-run the read path and diff the
`graph.json` against the intended result.

Run the built-in proof end-to-end (creates a disposable in-memory blueprint, exercises the
APIs, and reads it back — touches no live assets):

```
UnrealEditor-Cmd.exe <Project>.uproject -run=BlueprintOracle -selftest -unattended -nullrhi -nosplash -nopause -log
```

It reports `[PASS]/[FAIL]` for each step and returns non-zero on any failure.

### Declarative migrations (`-migrate`)

The practical interface for editing is a **compile-gated, declarative migration spec** — a JSON list of
assets, each with an ordered list of ops. Each asset is loaded, its ops applied, `RefreshAllNodes`'d, then
compiled; it is saved only on **0 errors** and only with `-commit`. Dry-run (the default) reports the
compile result without touching disk.

```
UnrealEditor-Cmd.exe <Project>.uproject -run=BlueprintOracle -migrate -spec="<path>.json" \
    -unattended -nullrhi -nosplash -nopause -log        # dry run: edit in memory, compile, report
    ... -migrate -spec="<path>.json" -commit             # write .uasset(s), only if they compiled clean
```

```jsonc
{ "assets": [ { "package": "/Game/Blueprints/BP_MyComponent", "ops": [
    { "op": "removeGraph", "name": "DoThingBP" },
    { "op": "reparent", "newParent": "/Script/MyModule.MyComponentBase" }
] } ] }
```

**Ops:**
- **Editing:** `reparent`, `removeGraph`, `removeVar`, `replaceVarRefs`, `redirectCall`, `setCallPinDefault`, `addVar`, `removeNode`, `retargetVarRef`, `connectPins`, `breakLinks`, `retypeParam`, `spliceCall` (drive a pin from a new call).
- **Components and defaults:** `addComponent`, `setComponentProperties`, `setDefaults` (class defaults), and `compile` (mid-spec).
- **`buildBody`:** authors or extends a function body *or the EventGraph* from a node+link spec, with a replace or `append` mode.
  - Kinds: `callFunction`, `breakStruct`, `makeStruct`, `callDelegate`, `cast`, `branch`, `variableGet` / `variableSet`, `event`, `componentEvent`, `customEvent`, `inputKey`, `inputAction`, `inputAxis`, `switchString`, `sequence`, `self`, `comment`, and `node` (any other node class, set up from its properties).
  - Each node can set its `pos`; pin defaults can be text and assets.

**Creating content:** an asset entry with `"create"` makes it instead of loading it, so a spec can generate whole example content (see TensorFlow-Unreal's `Tools/Examples`):
- a Blueprint (then its ops run);
- a render target;
- a level with placed, configured actors;
- any other asset class set up from its properties, such as Enhanced Input actions and mapping contexts.

A separate `-settablefield` mode edits a DataTable row's field. **The full op reference, spec format, and the read→edit→verify workflow are in [`AGENTS.md`](AGENTS.md).**

### Verified editing API (UE 5.8)

| Operation | API |
|---|---|
| Create a blueprint | `FKismetEditorUtilities::CreateBlueprint` |
| Reparent to a new base class | set `Blueprint->ParentClass`, then `FBlueprintEditorUtils::RefreshAllNodes` + `CompileBlueprint` |
| Add / remove a member variable | `FBlueprintEditorUtils::AddMemberVariable` / `RemoveMemberVariable` |
| Bulk re-point variable references | `FBlueprintEditorUtils::ReplaceVariableReferences` |
| Add / remove an interface | `FBlueprintEditorUtils::ImplementNewInterface` / `RemoveInterface` |
| Delete a function graph / a node | `FBlueprintEditorUtils::RemoveGraph` / `RemoveNode` |
| Spawn a node | `FGraphNodeCreator<NodeType>` (or `FEdGraphUtilities::ImportNodesFromText`, the inverse of the read path's `ExportNodesToText`) |
| Connect / disconnect pins | `UEdGraphPin::MakeLinkTo` / `BreakLinkTo`, or `UEdGraphSchema::TryCreateConnection` (validated) |
| **Redirect a call to a different function (auto-rewire)** | `Node->FunctionReference.SetExternalMember(NewFunc, NewClass)` + `Node->ReconstructNode()` |
| Compile | `FKismetEditorUtilities::CompileBlueprint` |
| Save | `FEditorFileUtils::SavePackages` |

### Auto-rewire

`ReconstructNode()` rebuilds a node's pins from its (new) function and **reconnects existing
wires to pins of the same name**. So redirecting a `K2Node_CallFunction` from a Blueprint
function to a C++ function reconnects the pins automatically *when the C++ signature uses the
same parameter names* — no manual rewiring. The self-test proves this by redirecting a live,
wired call from `Abs` to `Sqrt` and confirming the input wire survives.

### Guardrails

- Run on a branch; commit per asset/op batch (edits mutate real `.uasset`s).
- **Compile-gate every asset** — never `SavePackages` a blueprint that failed `CompileBlueprint`.
- Use only the non-UI APIs above (avoid the `Open*Menu` variants) so it runs headless.

## UE 5.9: BlueprintOracle or Epic's MCP server?

Unreal Engine 5.9 ships an MCP server (the experimental `ModelContextProtocol` plugin with the `BlueprintToolsets`
toolsets) that reads and edits Blueprints as text in a running editor. (5.8 has the plugin too, off by default and without
the text toolset; 5.7 has neither.) The two overlap, so here is when to use which.

**In short:** on 5.9, use the MCP server for interactive work in an open editor. Use BlueprintOracle for batches,
migrations, Blueprints with broken nodes, engines before 5.9, and as an independent check of an edit.

### Where BlueprintOracle fills a gap

| Gap in the MCP server (5.9.0) | BlueprintOracle |
|---|---|
| **Blueprints with broken nodes can't be read as text.** `BlueprintDslToolset.Read` refuses the whole asset with `unresolved-node-type`: 2 of 32 Blueprints here, one calling functions the engine has removed, one with an event of a deleted component. This is the normal state halfway through an engine upgrade or a C++ migration. | Dumps them, broken nodes and their pins included. |
| **No bytecode.** None of its toolsets disassemble compiled functions. | `<Asset>.disasm.txt` |
| **The text isn't the whole Blueprint.** It has the graphs. Components, member variables and class defaults take more calls to other toolsets. | All in one `graph.json`, with node GUIDs and positions. |
| **Saving isn't tied to compiling.** `AssetToolset.SaveAsset` has no compile check; calling `CompileBlueprint` first is up to you. | `-migrate` only saves an asset that compiled with 0 errors. |
| **No dry run over many assets.** Edits stay in memory until saved, and `ReloadAsset` drops them, one asset at a time. | `-migrate` is a dry run unless you add `-commit`, over the whole spec. |
| **Nothing to review or rerun.** Edits are a series of live calls. | The spec is a JSON file to commit, diff and run again. |
| **Writing to a graph people arranged by hand.** `BlueprintDslToolset.Write` lays out the whole target graph again and dropped its 3 comment boxes without a warning. (`Edit` is fine, see below.) | `buildBody` with `append` changed none of the 508 existing nodes. |
| **The text tools are 5.9 only**, and need an editor to stay running. | Works on earlier versions, as a commandlet that exits with a result code. |

### Where the MCP server is better

- **An editor that is already open.** It sees and changes the live, unsaved state. BlueprintOracle only sees what is saved
  to disk: save first, and close the editor before `-commit`.
- **Reading logic.** Its text is 40 to 50 times smaller than `graph.json` and reads like code, which matters when a model
  has to take it in.
- **Small edits**, in about a second.
- **Checking the result.** It can play in editor, press Enhanced Input actions and keys, and capture images.
  BlueprintOracle has none of that.
- **Anim Blueprints and other assets.** It has toolsets for AnimGraphs and state machines, Control Rig, Niagara, PCG, UMG,
  materials and more.

### Timings

UE 5.9.0 on one Windows desktop with warm caches. The test Blueprint is a character with 26 graphs and about 490 nodes.
Expect other numbers elsewhere; the proportions are the point.

| | BlueprintOracle | MCP server |
|---|---|---|
| Ready to work | about 15 s of startup in every run | 30 s from launching an editor, nothing if one is open (about 5 min for the first launch on a new engine version, compiling shaders) |
| Read the test Blueprint | 16 s, of which 1 s is the work | 2 s the first time |
| Read a folder of 32 Blueprints | 19 s, all 32 | 7 s for 28. Two more were refused for broken nodes, and two calls bounced because the editor was still busy starting |
| Size of the test Blueprint | 1.1 MB `graph.json` | 26 KB of text, graphs only |
| Add a component and an event, compile, save | 17 s, of which 1 s is the work (6 nodes) | about 2 s (18 nodes) |

So one edit in an open editor is much faster over MCP. Without an editor running, BlueprintOracle finishes before the MCP
server would be ready, and each further asset costs it well under a second.

### Using the MCP server safely

- Start it with `-ModelContextProtocolStartServer -ModelContextProtocolPort=8000` or *Editor Preferences > Model Context
  Protocol > Auto Start Server*. It listens on `http://localhost:8000/mcp`. Its toolsets include unsandboxed Python and
  shell commands, so don't expose the port.
- Change existing graphs with `Edit`: it kept every node in place and only rebuilt the comment box around the change. For new
  logic, add a page with `AddEventGraph` and `Write` with that page as the `scope`.
- Compare all nodes (`FindNodes` + `GetNodeInfos`) before and after a `Write`. Nothing is on disk until `SaveAsset`.
- `SaveAsset` does nothing, silently, if the asset isn't marked as changed. Some Python calls don't mark it
  (`InputMappingContext.map_key`); save those with `EditorAssetLibrary.save_asset(path, only_if_is_dirty=False)`.
- "Not run: the Unreal Editor is running a slow task" means try again, not that the call failed.
- A good last step after MCP edits: dump the saved asset with BlueprintOracle and check it against what you meant to change.

## Install

Latest Requires **UE 5.8+**, but earlier versions work on e.g. UE5.5. Drop into your project's `Plugins/` folder (or add as a submodule) and enable it for the Editor target.
It depends only on engine modules (`UnrealEd`, `Kismet`, `BlueprintGraph`, `ScriptDisassembler`,
`AssetRegistry`, `Json`).

## License

MIT — see [LICENSE](LICENSE).
