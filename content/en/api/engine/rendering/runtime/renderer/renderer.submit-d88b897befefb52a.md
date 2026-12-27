---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d88b897befefb52ae2a318b8b13f453e5dfe634c1edc4a85acccaf9708078d96
symbol: engine:Inno.Rendering.Runtime:M:Inno.Rendering.Runtime.Renderer.Submit(Inno.Rendering.Runtime.RenderRequest)
title: Renderer.Submit
kind: api
owners:
- Inno.Rendering.Runtime
apiSurface: source-clr
sourceFingerprint: 77037cc8c1184ba71cebab970686bdec2fcb59d12ae9eb1c20006633cc7f8202
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `request`:** The validated immutable request that defines this operation.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The bounded frame queue has reached capacity, retirement has started, or generation cleanup has faulted the owner. The request was not accepted.

**Exception `T:System.ObjectDisposedException`:** The rendering owner has retired.
