---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-inspection
symbol: project:Inno.Editor.Inspection
title: Inno.Editor.Inspection
kind: project
owners:
- Inno.Editor.Inspection
sourceFingerprint: e0b912a67e8ad262493dad48428da839e2710b6915c4df5b429f54bc509acf17
contracts: []
outdatedFor: c9cb25e15bb08f4004b34abe8b815a5c7b6066bb15c595b23a16915b47434de5

# Authoring metadata. Edit these fields and the explanation below.
source: FLwolfy
description:
- Inspection metadata, property state and feature-owned edits for authoring tools.
outdated: false
exampleMode: host
exampleProjects:
- Inno.Editor.Inspection
---
# Inno.Editor.Inspection

## Edit a property through its owner

`InspectionMetadata` and `InspectionPropertyState` describe the property presented to the caller. `IInspectionPropertyEditService` belongs to the authoring feature. Its `CreateDraft` operation copies the root value, and `ChangeProperty` submits the proposal with the history label and optional gesture key. A caller can inspect the returned result before refreshing its view.

```csharp
using Inno.Editor.Inspection;

static bool Rename(IInspectionPropertyEditService edits, object owner, string property, string value)
{
    return edits.ChangeProperty(owner, property, value, "Rename", null, null);
}
```

[Add an Inspector drawer](../../extending/inspectors.md) describes custom Inspector bodies, property drawers and the lifetime of their registrations.

## Script examples

- [Explicit editor-script surface](../../extending/examples/inno-editor-inspection-editor-script.md)

## Source boundary

[Source project](https://github.com/Wolfiora/InnoEngine/blob/a3cd152241ca0cd16293cfac5151378169d697cf/src/editor/framework/Inno.Editor.Inspection/Inno.Editor.Inspection.csproj). Declarations, script selection and runtime behavior require separate matching evidence.

## API reference

[Types and exact member contracts](../../api/engine/editor/inspection/index.md) preserve captured declarations and source XML.

## Logical script references

The compiler-selected script declarations are separate from this project's host CLR surface. Read the script calling guide and the associated module contracts before using a projected member.

- [Editor script API](../../api/scripting/index.md)
