---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c0192ffc041d339cb16b3dab5d66d61d790079b11638712d1c222ca75a90f0f3
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorPropertyDrawer.BuildContent(InnoEditor.Interactions.EditorPanelContent,InnoEditor.Interactions.EditorInspectorTarget,System.String,System.Action{System.String})
title: EditorPropertyDrawer.BuildContent
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 5de597f6a18865d53ea75d2be423c68d47124423f84db3542f28ce7f2cbc406f
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `content`:** The controls displayed in the Inspector field.

**Parameter `target`:** The editable scene selection, data asset draft or module configuration.

**Parameter `valueJson`:** The current serialized property value.

**Parameter `setValue`:** Queues a replacement JSON value from a control callback while this content is active. Validation and history are handled by the owner of the property.

## Returns

True to use the custom controls, or false to use the standard field.
