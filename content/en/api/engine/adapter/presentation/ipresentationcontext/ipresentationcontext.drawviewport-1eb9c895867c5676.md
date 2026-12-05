---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1eb9c895867c5676de2873280db8c562b8736c84a4b3f52bdd0262e307e37b30
symbol: engine:Inno.Adapter.Presentation:M:Inno.Adapter.Presentation.IPresentationContext.DrawViewport(System.String,Inno.Adapter.Presentation.PresentationTextureHandle,System.Numerics.Vector2)
title: IPresentationContext.DrawViewport
kind: api
owners:
- Inno.Adapter.Presentation
apiSurface: source-clr
sourceFingerprint: ef3afa06d18c96f75859c3a0508e360bfc28b469780fdcc54a345e1823e6fd53
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `id`:** Unique host-owned rendering identity; draw it at most once in a frame.

**Parameter `texture`:** Borrowed registered presentation texture.

**Parameter `size`:** Positive finite image size in logical pixels.

## Remarks

Owner-thread drawing only. The backend owns transient focus state; no runtime session is retained.
