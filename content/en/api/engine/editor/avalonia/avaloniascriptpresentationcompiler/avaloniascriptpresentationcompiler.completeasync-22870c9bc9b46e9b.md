---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.22870c9bc9b46e9bf25b5cd74ebbc6370b600375e337962b8dcb5709ad4bf633
symbol: engine:Inno.Editor.Avalonia:M:Inno.Editor.Avalonia.AvaloniaScriptPresentationCompiler.CompleteAsync(System.String,System.Collections.Generic.IReadOnlyList{System.String},System.Threading.CancellationToken)
title: AvaloniaScriptPresentationCompiler.CompleteAsync
kind: api
owners:
- Inno.Editor.Avalonia
apiSurface: source-clr
sourceFingerprint: 1d6df561d486bc22a855662afe360ab06ab3bdf6933db5c230bbe5213715e1bc
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `assemblyPath`:** The staging assembly to update while preserving its managed identity.

**Parameter `referencePaths`:** The file-backed implementation references used by the emitted assembly.

**Parameter `cancellationToken`:** Cancels compilation before publication.

## Returns

The compilation operation. Throw on failure to discard the candidate assembly.
