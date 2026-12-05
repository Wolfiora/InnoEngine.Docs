---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.54221d20d3e946726afcbc86a75ff28e3fa149538e3b0cf1b08d511a31df7e96
symbol: engine:Inno.Editor.Rendering:M:Inno.Editor.Rendering.IEditorRenderingHost.ReadAsync(Inno.Editor.Rendering.EditorViewportOutput,System.Threading.CancellationToken)
title: IEditorRenderingHost.ReadAsync
kind: api
owners:
- Inno.Editor.Rendering
apiSurface: source-clr
sourceFingerprint: 2169b5a4b5c8587233e4ba622621fd1964798136ce43eec0fcccc5f5e95f031b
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
