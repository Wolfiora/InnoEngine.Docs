---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e2c983e1b6da7654929f3f1ef2eeef96f6f07d7b65f260c3734bf6bd1a74fd59
symbol: engine:Inno.Editor.Rendering:M:Inno.Editor.Rendering.EditorRenderingModule.TryGetPreview(Inno.Editor.Rendering.EditorViewportOutput,Inno.Editor.Rendering.EditorPreviewHandle@)
title: EditorRenderingModule.TryGetPreview
kind: api
owners:
- Inno.Editor.Rendering
apiSurface: source-clr
sourceFingerprint: a2831f178390654ef355fea5623cd81610196b8092576279baa6daeb4dbc2e17
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `output`:** The current output returned by TrySubmit.

**Parameter `handle`:** A borrowed preview handle, invalidated by resize, release or device replacement.

## Returns

True when the host can expose the current resident output through IEditorPreviewService.
