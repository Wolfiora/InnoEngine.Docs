---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8f67682c8418ebeaf9a1facf517d6c715388657c3887d523f3d244435da76108
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorPropertyDrawer.BuildContent(Inno.Editor.Interactions.EditorPanelContent,Inno.Editor.Interactions.EditorInspectorTarget,System.String,System.Action{System.String})
title: EditorPropertyDrawer.BuildContent
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: 337e0e546f9efabb2cc4e568638b1366c4bc9d2245f7a272afe524a05903b7fa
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
