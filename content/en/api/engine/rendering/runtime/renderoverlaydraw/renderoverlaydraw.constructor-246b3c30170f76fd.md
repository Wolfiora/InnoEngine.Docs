---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.246b3c30170f76fdb7f7453ccfed780d3578880486351a1d41ef2f8604b918d2
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.RenderOverlayDraw.#ctor(Inno.Rendering.PersistentBufferHandle,Inno.Rendering.PersistentBufferHandle,System.Int32,Inno.Rendering.PersistentTextureHandle,Inno.Rendering.RenderViewport)
title: RenderOverlayDraw.Constructor
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: 680f2279ac53da0fa346003f95bb2d189355b87fcb51bc59b7cc84d1d85988c2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `vertices`:** Clip-space positions, texture coordinates and straight sRGB vertex colors in `P:Inno.Rendering.Runtime.RenderOverlayDraw.vertexLayout`.

**Parameter `indices`:** Indices into the vertex buffer.

**Parameter `indexCount`:** Number of indices to draw.

**Parameter `texture`:** Straight-alpha texture sampled in linear space.

**Parameter `clip`:** Physical scissor rectangle relative to the destination.
