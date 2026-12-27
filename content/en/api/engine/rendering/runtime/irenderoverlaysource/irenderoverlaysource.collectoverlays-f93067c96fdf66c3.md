---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f93067c96fdf66c3f0d312223172819d80ade05757a75bc20c4530dd5ef4d23c
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.IRenderOverlaySource.CollectOverlays(Inno.Rendering.Runtime.RenderOverlayContext,System.Collections.Generic.ICollection{Inno.Rendering.Runtime.RenderOverlay})
title: IRenderOverlaySource.CollectOverlays
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: 424323eb6ea08522f83aab697ef38ec95a659bbcec5763901aade4412ecec293
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The output identity, physical extent and frame being recorded.

**Parameter `overlays`:** Receives submissions. A source may acquire or update its own textures before adding them.

## Remarks

Called on the render thread at a resource-mutation safety point while the frame graph is built. If the call throws, none of its submissions for this output are admitted in this frame.
