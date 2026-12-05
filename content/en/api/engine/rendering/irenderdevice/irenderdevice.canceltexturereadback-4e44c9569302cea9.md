---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.4e44c9569302cea9496336305fcb39de381565748a7c11b5a428458f9483c17c
symbol: engine:Inno.Rendering:M:Inno.Rendering.IRenderDevice.CancelTextureReadback(Inno.Rendering.RenderTextureReadbackHandle)
title: IRenderDevice.CancelTextureReadback
kind: api
owners:
- Inno.Rendering
apiSurface: source-clr
sourceFingerprint: 477008380cf7526ed7af7335403aa94ed4f94c2829ea9f86967c396293a6c4ec
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `readback`:** Readback handle returned by `M:Inno.Rendering.IRenderDevice.BeginTextureReadback(Inno.Rendering.PersistentTextureHandle,System.Int32)`.

## Returns

True when the device has retired the native operation; false when cancellation was accepted but retirement is pending.
