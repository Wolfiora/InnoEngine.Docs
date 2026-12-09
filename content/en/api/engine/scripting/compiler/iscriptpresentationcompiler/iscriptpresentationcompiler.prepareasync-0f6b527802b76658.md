---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0f6b527802b766588f5a99c8474345dda34c661c78de180e592f1afcf269d7ca
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.IScriptPresentationCompiler.PrepareAsync(System.String,System.Collections.Generic.IReadOnlyDictionary{System.String,System.String},System.Threading.CancellationToken)
title: IScriptPresentationCompiler.PrepareAsync
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: 8ee755ab056fa8f3f1ce5f7b31919c52e54a2d75863cc110948d6826f94604e4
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
