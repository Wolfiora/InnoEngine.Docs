---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.52aee32b67e8fc5f19153f42dc6af3f32082d539265c5b09f9db5e9589c0b4c3
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.RenderOverlay.#ctor(System.String,System.Int64,Inno.Rendering.RenderViewport,System.Action{Inno.Rendering.Runtime.RenderOverlayLayerContext},System.Single)
title: RenderOverlay.Constructor
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: 74f43d72dc569d691f390979c0459f755ab4d51887edd4579636a35a225e0ca1
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `outputID`:** Stable identity of the output view, such as an Editor viewport ID or the primary Player output.

**Parameter `version`:** Content version; it must never decrease for the same source and output.

**Parameter `destination`:** Top-left, output-local physical-pixel rectangle; it also defines the layer extent.

**Parameter `recordLayer`:** Frame-scoped callback that records passes writing `P:Inno.Rendering.Runtime.RenderOverlayLayerContext.layer`. The runtime releases it after the frame.

**Parameter `opacity`:** Uniform alpha multiplier in the inclusive range zero to one.

## Exceptions

**Exception `T:System.ArgumentException`:** The output identity is empty.

**Exception `T:System.ArgumentNullException`:** The layer callback is missing.

**Exception `T:System.ArgumentOutOfRangeException`:** The version is negative or opacity is not a finite value in the inclusive range zero to one.
