---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-panel-hierarchy
symbol: project:Inno.Editor.Panel.Hierarchy
title: Inno.Editor.Panel.Hierarchy
kind: project
owners:
- Inno.Editor.Panel.Hierarchy
sourceFingerprint: 39bdb6eac225071358db3b316265709b9a83293f49880e6481158c309c91f1ea
contracts: []
outdatedFor: d270c78cb05abd1b958d6dec5170ea56c0f5ab7b385be0d1c7a32375a0a2faff

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Scene/object hierarchy presentation, typed drop geometry and domain-owned reversible actions.
outdated: false
exampleMode: host
exampleProjects:
- Inno.Editor.Panel.Hierarchy
---
# Inno.Editor.Panel.Hierarchy

Scene/object hierarchy presentation, typed drop geometry and domain-owned reversible actions.

## Use the current scene workspace

[Hierarchy tasks](../../manual/editor/hierarchy.md) explain additive scene navigation, renaming, reordering, cross-scene moves, persistence and Play behavior. The panel delegates reversible changes to SceneEdits and does not implement its own snapshots or undo.

The selected public drop targets are borrowed for the current synchronous request. Do not retain them across a frame, generation or History payload. Actions use the existing interaction area and actual target type; active-scene navigation is not a content History entry.

## Presentation ownership

Internal HierarchyStyle owns row spacing, rename/drop geometry and inactive color. Visible row caches contain runtime identity/depth and follow hierarchy revision/expansion, not strong references to obsolete scene objects. Shared tree controls provide current-frame geometry, one scroll coordinate system and foreground overlays. Settings supplies the same scene/object icon values used by assets and Inspector; no second resolver or icon constants are introduced.

## Host examples

These use the actual host contracts and borrowed live dependencies. They do not initialize a product or establish lifecycle/device acceptance.

```csharp
using Inno.Editor.Interactions;
using Inno.Editor.Scene;
using Inno.Scene;

[EditorAction("sample/scene/activate", "panel/scene.hierarchy")]
[EditorMenu("sample/scene/activate", "panel/scene.hierarchy", "Set Active Scene", order: 500)]
public sealed class ActivateSceneAction : EditorAction<GameScene>
{
    private readonly IEditorSceneWorkspace m_workspace;

    public ActivateSceneAction(IEditorSceneWorkspace workspace)
        => m_workspace = workspace;

    protected override EditorActionResult Execute(EditorActionContext<GameScene> context)
    {
        m_workspace.SetActiveScene(context.target);
        return EditorActionResult.Success();
    }
}
```

## Source boundary

[Source project](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/src/editor/panels/Inno.Editor.Panel.Hierarchy/Inno.Editor.Panel.Hierarchy.csproj). Declarations, script selection and runtime behavior require separate matching evidence.

## API reference

[Types and exact member contracts](../../api/engine/editor/panel/hierarchy/index.md) retain the engine-owned declarations and captured XML.

## Logical script references

The compiler-selected script declarations are separate from this project's host CLR surface. Read the script calling guide and the associated module contracts before using a projected member.

- [Editor script API](../../api/scripting/index.md)
