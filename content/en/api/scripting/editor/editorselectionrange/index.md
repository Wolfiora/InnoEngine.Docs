---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.16334117d8d2452f9ced7928319088ce5cf9ed8aedbab6bc3384270c84d93e74
symbol: scripting:Inno.Editor.Interactions:T:InnoEditor.Interactions.EditorSelectionRange
title: EditorSelectionRange
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 17509bf986655ecb7401bf51b819d1707be235c0950c44a52573758707e701da
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Capture selectionVersion from IEditorQueries.GetSelection. Targets identify the visible order; endpointIndex and anchorIndex refer to that order. Execution rejects a stale selection revision. The request and result retain no view, object instance or plugin callback.
