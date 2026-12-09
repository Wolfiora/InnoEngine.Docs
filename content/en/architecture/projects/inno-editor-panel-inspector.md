---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-panel-inspector
symbol: project:Inno.Editor.Panel.Inspector
title: Inno.Editor.Panel.Inspector
kind: project
owners:
- Inno.Editor.Panel.Inspector
sourceFingerprint: 39bdb6eac225071358db3b316265709b9a83293f49880e6481158c309c91f1ea
contracts: []
outdatedFor: 4310741a54edffad46ed623ce13ac4930ce6e569c3e1a6cc6320a54db51aaf40

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Target inspection, generation-safe locking, scene element operations and typed reference drops.
outdated: false
exampleMode: host
exampleProjects:
- Inno.Editor.Panel.Inspector
---
# Inno.Editor.Panel.Inspector

Target inspection, generation-safe locking, scene element operations and typed reference drops.

## Inspect through shared feature contracts

[Inspector tasks](../../manual/editor/inspector.md) explain target locking, Transform spaces, component/system cards, tags/layers and reference assignment. [Drawer extensions](../../extending/inspectors.md) use the reusable Inspection contracts and their ImGui presentation; this panel contributes its window, header, scene actions and drop targets.

## Retain identity rather than an old instance

Locking retains a resolvable persistent identity for scene targets and weak references for other collectible targets. It does not change Selection. Failure to resolve unlocks. Play selection resolves runtime copies, whose edits use temporary History and cannot persist.

All data mutation routes through SceneEdits, including enabled state, order, Reset/Remove and root-property changes. Transform world editing records actual local deltas and fails visibly for noninvertible parents. Asset drops use typed compatibility checks and persistent item IDs; short source-qualified display names do not replace full path provenance.

Header/property/card layout shares one vertical scroll owner and constrained width. Generic drawers and registries are not duplicated here; shared settings/icon services provide consistent appearance.

## Host examples

These use the actual host contracts and borrowed live dependencies. They do not initialize a product or establish lifecycle/device acceptance.

```csharp
using System;
using Inno.Assets;
using Inno.Editor.Inspection.ImGui;

[InspectionDrawer(typeof(TextAsset), priority: 100)]
public sealed class TextAssetDrawer : InspectionDrawer<TextAsset>
{
    public override string icon => "T";

    protected override (string name, Action<string>? setter) BindName(
        InspectionDrawContext context,
        TextAsset target
    ) => (target.name, null);

    protected override void Draw(
        InspectionDrawContext context,
        TextAsset target
    ) {
        context.DrawProperties();
    }
}
```

## Source boundary

[Source project](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/src/editor/panels/Inno.Editor.Panel.Inspector/Inno.Editor.Panel.Inspector.csproj). Declarations, script selection and runtime behavior require separate matching evidence.

## API reference

[Types and exact member contracts](../../api/engine/editor/panel/inspector/index.md) retain the engine-owned declarations and captured XML.

## Logical script references

The compiler-selected script declarations are separate from this project's host CLR surface. Read the script calling guide and the associated module contracts before using a projected member.

- [Editor script API](../../api/scripting/index.md)
