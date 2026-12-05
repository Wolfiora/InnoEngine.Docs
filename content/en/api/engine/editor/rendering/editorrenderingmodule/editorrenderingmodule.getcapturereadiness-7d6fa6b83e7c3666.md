---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7d6fa6b83e7c36663b28159d254a77a4b77ce14e298ee0f1379831f43d5a7ae2
symbol: engine:Inno.Editor.Rendering:M:Inno.Editor.Rendering.EditorRenderingModule.GetCaptureReadiness(Inno.Editor.Rendering.EditorViewportOutput,System.UInt64@)
title: EditorRenderingModule.GetCaptureReadiness
kind: api
owners:
- Inno.Editor.Rendering
apiSurface: source-clr
sourceFingerprint: 2a9513bcbc16b3f475447db820452443a13be83eb58f47a3d35d99a5eec2f9c9
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `output`:** Current output snapshot returned by `M:Inno.Editor.Rendering.IEditorRenderingHost.Submit(Inno.Editor.Rendering.EditorViewportComposition)`, including a warming viewport.

**Parameter `frameIndex`:** Receives the recorded frame identity when an outcome is available.

## Returns

The recorded outcome, or `null` before the first frame or for a stale output.
