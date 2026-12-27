---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bb927828d9b359b731727dec7b8da0b7863edf10811cd54499e8bad7368c290c
symbol: engine:Inno.Engine.Default:M:Inno.Engine.Default.GameHud.CollectOverlays(Inno.Rendering.Runtime.RenderOverlayContext,System.Collections.Generic.ICollection{Inno.Rendering.Runtime.RenderOverlay})
title: GameHud.CollectOverlays
kind: api
owners:
- Inno.Engine.Default
apiSurface: source-clr
sourceFingerprint: 3fce7897f2bc00aab189fc406e872228f268dcf9d65b45a7d8909ce4a1e65e4f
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
