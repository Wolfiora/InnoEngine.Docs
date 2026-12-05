---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5e6fc53b755373536f29cf4c2f13e52cc5f1a42731939a7e3046cb3fbd30a461
symbol: engine:Inno.Editor.Application:M:Inno.Editor.Application.EditorRenderingHostService.ReadAsync(Inno.Editor.Rendering.EditorViewportOutput,System.Threading.CancellationToken)
title: EditorRenderingHostService.ReadAsync
kind: api
owners:
- Inno.Editor.Application
apiSurface: source-clr
sourceFingerprint: ee4ce63dc2665008c69b491d4ce8eebcbc642a604b4d554c78cc20d60a079092
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `output`:** The current ready output returned by Submit.

**Parameter `cancellationToken`:** Cancellation for the caller's wait.

## Returns

The immutable mip-zero pixels and the identity of the copied render frame.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The output is stale, released or has no completed texture.

**Exception `T:System.NotSupportedException`:** The active backend cannot read textures back.
