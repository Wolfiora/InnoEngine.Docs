---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a71193fb63015e111362eece6737fb90cf5ddc0b8b29d909540842d3dd46b63d
symbol: engine:Inno.Editor.Inspection.ImGui:M:Inno.Editor.Inspection.ImGui.InspectionDrawerRegistry.TryResolve(Inno.Editor.Core.EditorContext,System.Object,Inno.Editor.Inspection.ImGui.SerializedPropertyRenderer,Inno.Editor.Inspection.ImGui.IInspectionDrawer@,Inno.Editor.Inspection.ImGui.InspectionDrawContext@)
title: InspectionDrawerRegistry.TryResolve
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: source-clr
sourceFingerprint: cfd9490f9861328410505f82dfd36189187a34b0a1054674f1361edfcf1ad8cb
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `editorContext`:** The shared editor context exposed to the selected drawer.

**Parameter `target`:** The selected object whose runtime type determines the drawer.

**Parameter `renderer`:** The serialized property renderer exposed to the selected drawer.

**Parameter `drawer`:** The resolved drawer when the method succeeds.

**Parameter `context`:** The target-specific drawing context when the method succeeds.

## Returns

`true` when a matching drawer was resolved.

## Exceptions

**Exception `T:System.ArgumentNullException`:** Thrown when `editorContext`, `target`, or `renderer` is `null`.
