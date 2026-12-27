---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.723e6f1105c534252d730292ad872fa19bfb449fa97c577114057f897925ddde
symbol: engine:Inno.Rendering.Assets:M:Inno.Rendering.Assets.RenderShaderArtifactCodec.Decode(System.ReadOnlySpan{System.Byte},System.String,Inno.Rendering.Assets.RenderShaderVariant)
title: RenderShaderArtifactCodec.Decode
kind: api
owners:
- Inno.Rendering.Assets
apiSurface: source-clr
sourceFingerprint: fd92d798971ca21a43e690c1b1b5a2a9928044c82d85a4dcd1a3dfe8a5d63473
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `bytes`:** The complete binary deployment payload.

**Parameter `expectedShaderName`:** The shader name declared by the requesting runtime asset.

**Parameter `expectedVariant`:** The exact static keyword selection requested by the material.

## Returns

A fully validated, source-free artifact ready for GPU resource creation.

## Exceptions

**Exception `T:System.IO.InvalidDataException`:** Thrown when the payload is corrupt, exceeds safety limits, or does not match the request.
