---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.bef71bed32c611be30f181040ab943c10dbf6c2e80bf5094af9204bee9267949
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.Renderer.SubmitComposition(System.String,Inno.Rendering.RenderTarget,Inno.Rendering.RenderViewport,Inno.Rendering.RenderTextureFormat,System.Collections.Generic.IReadOnlyList{Inno.Rendering.Runtime.RenderRequest},System.Int32,System.String)
title: Renderer.SubmitComposition
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: d27521579bcec1989a66cb84adeb0956ebc14be26b87f39f4c8d86e037e040f3
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `name`:** Stable frame-local composition identity.

**Parameter `target`:** Final host-owned output target.

**Parameter `viewport`:** Output viewport in physical pixels.

**Parameter `format`:** Shared sampled color format required by every layer.

**Parameter `layers`:** Ordered requests, one per rendering model.

**Parameter `priority`:** Ascending scheduling priority relative to ordinary requests.

**Parameter `outputID`:** Optional stable output view identity; registered `T:Inno.Rendering.Runtime.IRenderOverlaySource` submissions for this identity are composed after every model layer and before presentation.

## Exceptions

**Exception `T:System.ArgumentException`:** The layer set, format or output identity is invalid.

**Exception `T:System.InvalidOperationException`:** The bounded frame queue is full or retirement has started.
