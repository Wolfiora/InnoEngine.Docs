---
# Generated metadata. Maintained by project synchronization tooling.
uid: project.inno-editor-inspection
symbol: project:Inno.Editor.Inspection
title: Inno.Editor.Inspection
kind: project
owners:
- Inno.Editor.Inspection
sourceFingerprint: 4fb82f0ad23319cf3a933e320e50870a73664999b531ab9a0de8b8e4033a94af
contracts: []
outdatedFor: e4578508f2568150aa337b4edb3ece96078a9a207d21aa9b618a17224f31408f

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
