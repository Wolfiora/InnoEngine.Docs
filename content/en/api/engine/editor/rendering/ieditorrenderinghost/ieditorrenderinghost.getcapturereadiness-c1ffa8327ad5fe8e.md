---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.c1ffa8327ad5fe8e3191a8dcc49e646f040f24a91dfdd06d44dac4b2209ef880
symbol: engine:Inno.Editor.Rendering:M:Inno.Editor.Rendering.IEditorRenderingHost.GetCaptureReadiness(Inno.Editor.Rendering.EditorViewportOutput,System.UInt64@)
title: IEditorRenderingHost.GetCaptureReadiness
kind: api
owners:
- Inno.Editor.Rendering
apiSurface: source-clr
sourceFingerprint: 117b9343141d94424363be307c1bcd8d0135c1b839ff760c7556a203dc30b9f7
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
