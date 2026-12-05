---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.965897c9cab65d4b6d363e15525300997bc9788262f36236dfd014386808d0bb
symbol: engine:Inno.Editor.Inspection.ImGui:M:Inno.Editor.Inspection.ImGui.InspectionDrawerRegistry.TryResolveExact(Inno.Editor.Core.EditorContext,System.Object,Inno.Editor.Inspection.ImGui.SerializedPropertyRenderer,Inno.Editor.Inspection.ImGui.IInspectionDrawer@,Inno.Editor.Inspection.ImGui.InspectionDrawContext@)
title: InspectionDrawerRegistry.TryResolveExact
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: source-clr
sourceFingerprint: a1f68a37d5ad40c50ba5d8710204f088132eb869e632d116a0cc0b6b348917db
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `editorContext`:** The shared editor context exposed to the selected drawer.

**Parameter `target`:** The selected object whose exact runtime type determines the drawer.

**Parameter `renderer`:** The serialized property renderer exposed to the selected drawer.

**Parameter `drawer`:** The exact drawer when the method succeeds.

**Parameter `context`:** The target-specific drawing context when the method succeeds.

## Returns

`true` when an exact registration exists; inherited and fallback drawers are ignored.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `editorContext`, `target`, or `renderer` is `null`.
