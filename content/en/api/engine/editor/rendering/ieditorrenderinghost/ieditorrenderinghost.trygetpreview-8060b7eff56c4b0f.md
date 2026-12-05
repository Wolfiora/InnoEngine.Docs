---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8060b7eff56c4b0f907b0b614faf5182967a38c006ed563d027c854ee11d86ed
symbol: engine:Inno.Editor.Rendering:M:Inno.Editor.Rendering.IEditorRenderingHost.TryGetPreview(Inno.Editor.Rendering.EditorViewportOutput,Inno.Editor.Rendering.EditorPreviewHandle@)
title: IEditorRenderingHost.TryGetPreview
kind: api
owners:
- Inno.Editor.Rendering
apiSurface: source-clr
sourceFingerprint: d4850fd0faf7ec310b5d7f78f113665d5f824d8571c2ad65f53be57c6e593eda
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `output`:** The current output returned by Submit; stale, warming or foreign outputs are rejected.

**Parameter `handle`:** Handle drawable through IEditorPreviewService until resize, retirement or device replacement.

## Returns

True when the output still identifies this host's current resident texture.
