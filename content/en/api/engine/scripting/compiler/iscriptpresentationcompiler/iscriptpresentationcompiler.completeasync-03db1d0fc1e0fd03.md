---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.03db1d0fc1e0fd038dce84f89a7cff8f90207439e0262c7638311eb01329cabb
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.IScriptPresentationCompiler.CompleteAsync(System.String,System.Collections.Generic.IReadOnlyList{System.String},System.Threading.CancellationToken)
title: IScriptPresentationCompiler.CompleteAsync
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: fa09056f4b486d3e265537acff8cb8b3ac280a702be9017416d09f84dce2356d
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
