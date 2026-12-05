---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.83c40ec77acaf3372cb4c26de326836c9a186eec504c834e1328d78561500eba
symbol: engine:Inno.Editor.Application:M:Inno.Editor.Application.EditorRenderingHostService.GetCaptureReadiness(Inno.Editor.Rendering.EditorViewportOutput,System.UInt64@)
title: EditorRenderingHostService.GetCaptureReadiness
kind: api
owners:
- Inno.Editor.Application
apiSurface: source-clr
sourceFingerprint: db313f4e2361d91a3b5511f5989262a9dbb47aad6bddaf04b7416b8525f19518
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
