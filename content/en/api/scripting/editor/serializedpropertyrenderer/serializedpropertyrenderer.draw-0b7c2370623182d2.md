---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0b7c2370623182d22a8f949cb4a0b066e77d806889d3e564383638d277392e56
symbol: scripting:Inno.Editor.Inspection.ImGui:M:InnoEditor.Inspection.ImGui.SerializedPropertyRenderer.Draw(InnoEditor.Core.EditorContext,System.Object,System.String,InnoEngine.Serialization.SerializedProperty,InnoEditor.Inspection.IInspectionPropertyEditService,System.Boolean)
title: SerializedPropertyRenderer.Draw
kind: api
owners:
- Inno.Editor.Inspection.ImGui
apiSurface: editor-script
sourceFingerprint: 435e0acc51400662f9f8d33773f195f0f8dfc2d18ff5ab47f792e32ac1e58972
apiScope: Editor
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
