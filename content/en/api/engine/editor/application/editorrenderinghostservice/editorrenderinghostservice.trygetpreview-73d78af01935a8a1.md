---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.73d78af01935a8a1f11948dd2efd3f8ec33f70c2a789d94369fd52b745f681b4
symbol: engine:Inno.Editor.Application:M:Inno.Editor.Application.EditorRenderingHostService.TryGetPreview(Inno.Editor.Rendering.EditorViewportOutput,Inno.Editor.Rendering.EditorPreviewHandle@)
title: EditorRenderingHostService.TryGetPreview
kind: api
owners:
- Inno.Editor.Application
apiSurface: source-clr
sourceFingerprint: c77703406629315c371cfc60b6c8e15eeae71222bcdb1db6699d7376649e36e7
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
