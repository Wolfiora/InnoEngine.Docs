---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.130cab46134e420881e10d4fa54fb5274b6dd0fdb238ec1063e3cbb3e6c1c54b
symbol: engine:Inno.Rendering.Runtime:T:Inno.Rendering.Runtime.RenderOverlayLayerContext
title: RenderOverlayLayerContext
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: 5689fc14ada0f14895e4b7eb66094c8d51e98b4e7e51f6cc263317998cf6420e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Remarks

The layer is uninitialized; the source must write it, normally by clearing it to transparent before drawing. It holds straight-alpha color like a texture overlay. Every handle is valid only during the callback and the graph it records. Passes must declare their real resource access. If recording throws or the graph rejects the additions, only this overlay is rolled back.
