---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.60fde31991772bc45a8a2f5581daf20c152b99d7a2cccafaa212919600830c03
symbol: engine:Inno.Rendering.Runtime:T:Inno.Rendering.Runtime.RenderOverlay
title: RenderOverlay
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: ec41bea4f62021dd14a85345fab283177112433f9b26263d38e6e49889f0fd34
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The overlay is UI-neutral: a producer either submits a texture it owns through `M:Inno.Rendering.Runtime.IRenderResourceService.AcquireTexture(Inno.Rendering.Runtime.RenderPersistentResourceID,System.Int64,Inno.Rendering.RenderTextureDescriptor,System.Collections.Generic.IReadOnlyList{Inno.Rendering.Runtime.RenderTextureSubresourceData},System.String)`, which the runtime only borrows for the current graph, or draws into a transient graph layer through `T:Inno.Rendering.Runtime.RenderOverlayLayerContext`. Indexed draws blend directly onto the destination to avoid premultiplying an intermediate layer twice. The texture holds straight-alpha color sampled in linear space; use an sRGB format for sRGB-encoded bytes. The stage premultiplies the sample, multiplies it by `P:Inno.Rendering.Runtime.RenderOverlay.opacity`, and blends with `One, OneMinusSourceAlpha` into the output composition before any presentation transfer.
