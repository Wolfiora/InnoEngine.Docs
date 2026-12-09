---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.cacb9aa4f539a4be5947916ba63c224c177676700eb7e6f541980ce48446f058
symbol: scripting:Inno.Editor.Interactions:M:InnoEditor.Interactions.EditorPanel.Restore(InnoEditor.Interactions.EditorState)
title: EditorPanel.Restore
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: editor-script
sourceFingerprint: 8eb94892576cc3f91221f6a2a6fbf1af9895780f4b3f74903eb57fd8c5f3f331
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `state`:** The read-only state parameter for this panel. Missing or incompatible values return the fallback supplied to ```M:InnoEditor.Interactions.EditorState.Get``1(System.String,``0)```.

## Remarks

This method is called only when `M:InnoEditor.Interactions.EditorPanel.Capture(InnoEditor.Interactions.EditorState)` is overridden. It runs once after the panel is attached and before the panel is allowed to capture replacement state.
