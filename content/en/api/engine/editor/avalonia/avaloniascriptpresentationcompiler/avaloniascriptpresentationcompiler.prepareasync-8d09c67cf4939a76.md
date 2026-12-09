---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8d09c67cf4939a76bb0bf708e3382244698176bf692544ecbc0160a743997d71
symbol: engine:Inno.Editor.Avalonia:M:Inno.Editor.Avalonia.AvaloniaScriptPresentationCompiler.PrepareAsync(System.String,System.Collections.Generic.IReadOnlyDictionary{System.String,System.String},System.Threading.CancellationToken)
title: AvaloniaScriptPresentationCompiler.PrepareAsync
kind: api
owners:
- Inno.Editor.Avalonia
apiSurface: source-clr
sourceFingerprint: 0c529859a7ae7db3f3ff09c54b202457d4e9b57b9d8023c73767732333a0a671
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `stagingDirectory`:** The temporary directory owned by this assembly compilation.

**Parameter `sources`:** Immutable source snapshots keyed by paths relative to the assembly definition.

**Parameter `cancellationToken`:** Cancels preparation before the resource is embedded.

## Returns

The prepared resource, or null if there is no resource to embed.
