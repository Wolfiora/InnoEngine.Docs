---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6bd23d0c20dae83eb74a80c09d6ec2a5101d2a21af593ed5036573d3d7b4ed68
symbol: engine:Inno.Editor.Interactions:T:Inno.Editor.Interactions.EditorSelectionRange
title: EditorSelectionRange
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: e0f1ed4e586071c7cec300bcff1294c257cdea237a27e0d51f45a7ede89e7918
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

Capture selectionVersion from IEditorQueries.GetSelection. Targets identify the visible order; endpointIndex and anchorIndex refer to that order. Execution rejects a stale selection revision. The request and result retain no view, object instance or plugin callback.
