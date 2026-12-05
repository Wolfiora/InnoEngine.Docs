---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2d38934777342e2d56b95e2b8fac423180f616f6a5cca8bf30f672406d4375d7
symbol: scripting:Inno.Editor.Inspection.ImGui:M:InnoEditor.Inspection.ImGui.SerializedPropertyRenderer.DrawDraftProperty(InnoEditor.Core.EditorContext,System.Object,System.Object,System.String,InnoEngine.Serialization.SerializedProperty,InnoEditor.Inspection.IInspectionPropertyEditService,System.Boolean)
title: SerializedPropertyRenderer.DrawDraftProperty
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: editor-script
sourceFingerprint: 3497a54d385859bf04b9d46fff055b0942dab10db762ba0ead79314ccab8507c
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `editorContext`:** Current Editor frame.

**Parameter `stateOwner`:** Stable host-owned presentation state, containing no collectible objects.

**Parameter `valueOwner`:** Invocation-local detached value declaring the property and attributes.

**Parameter `ownerPath`:** Stable document or settings path.

**Parameter `property`:** Detached native serialized property.

**Parameter `edits`:** Draft mutation and shared History boundary.

**Parameter `readOnly`:** Whether source ownership prohibits edits.
