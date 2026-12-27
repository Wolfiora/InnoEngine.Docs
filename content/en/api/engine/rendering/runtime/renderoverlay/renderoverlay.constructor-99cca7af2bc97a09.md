---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.99cca7af2bc97a09bee61efc7dbf84d9e115e59fa00b55651bb3e0f0149f0367
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.RenderOverlay.#ctor(System.String,Inno.Rendering.Runtime.RenderPersistentResourceID,System.Int64,Inno.Rendering.RenderViewport,System.Single)
title: RenderOverlay.Constructor
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: 6ec17fd2d96696b9df2bc502b454a61c60dc244ba2612e6e63f1bdb315b5f0a2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `outputID`:** Stable identity of the output view, such as an Editor viewport ID or the primary Player output.

**Parameter `textureID`:** Producer-owned raw texture acquired through the rendering resource service.

**Parameter `version`:** Content version; it must equal the texture revision and never decrease for the same source, output and texture.

**Parameter `destination`:** Top-left, output-local physical-pixel rectangle. Producers apply logical-to-pixel scale before submission.

**Parameter `opacity`:** Uniform alpha multiplier in the inclusive range zero to one.

## Exceptions

**Exception `T:System.ArgumentException`:** The output identity or texture identity is empty.

**Exception `T:System.ArgumentOutOfRangeException`:** The version is negative or opacity is not a finite value in the inclusive range zero to one.
