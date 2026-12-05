---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0685b84ff7af1b0aa0080b2ffa9945b1be4735333a93546cea767e7782b17001
symbol: engine:Inno.Editor.Inspection.ImGui:M:Inno.Editor.Inspection.ImGui.SerializedPropertyRenderer.Draw(Inno.Editor.Core.EditorContext,System.Object,System.String,Inno.Core.Serialization.SerializedProperty,Inno.Editor.Inspection.IInspectionPropertyEditService,System.Boolean)
title: SerializedPropertyRenderer.Draw
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: source-clr
sourceFingerprint: 20326e1bae17b10b1ee57bbff796f4fcf001cfe88f5b34df64140103cf5790a3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `editorContext`:** Shared editor context.

**Parameter `owner`:** The live domain object that owns the root property.

**Parameter `ownerPath`:** Stable owner path.

**Parameter `property`:** Borrowed serialized property; its live setter is never invoked by presentation.

**Parameter `edits`:** Optional feature proposal owner; null uses this renderer's default owner.

**Parameter `readOnly`:** Whether the caller's selection or document forbids editing.
