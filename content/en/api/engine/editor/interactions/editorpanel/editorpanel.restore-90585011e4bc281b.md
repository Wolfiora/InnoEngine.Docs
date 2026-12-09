---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.90585011e4bc281bb8c055cddeef956762dd4aa47592ba5114adccd10208e8ae
symbol: engine:Inno.Editor.Interactions:M:Inno.Editor.Interactions.EditorPanel.Restore(Inno.Editor.Interactions.EditorState)
title: EditorPanel.Restore
kind: api
owners:
- Inno.Editor.Interactions
apiSurface: source-clr
sourceFingerprint: e2499b2ceb4291a052dc2a459fb61dfe6d1ed8f5a6b7d6a25ed88e6eb62f7745
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `state`:** The read-only state parameter for this panel. Missing or incompatible values return the fallback supplied to ```M:Inno.Editor.Interactions.EditorState.Get``1(System.String,``0)```.

## Remarks

This method is called only when `M:Inno.Editor.Interactions.EditorPanel.Capture(Inno.Editor.Interactions.EditorState)` is overridden. It runs once after the panel is attached and before the panel is allowed to capture replacement state.
