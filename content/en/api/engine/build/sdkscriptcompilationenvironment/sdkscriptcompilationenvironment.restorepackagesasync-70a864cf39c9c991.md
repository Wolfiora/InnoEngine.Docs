---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.70a864cf39c9c991fca75110aeeccc7d01f433a88401a6664c57a0083158f1e5
symbol: engine:Inno.Build:M:Inno.Build.SdkScriptCompilationEnvironment.RestorePackagesAsync(System.Collections.Generic.IReadOnlyList{Inno.Scripting.Compiler.ScriptPackageReference},System.String,System.Threading.CancellationToken)
title: SdkScriptCompilationEnvironment.RestorePackagesAsync
kind: api
owners:
- Inno.Build
apiSurface: source-clr
sourceFingerprint: 3736d6906cd1fd69559823b5f5631fbfe32e87fd47a20da7e2a4255c2bff7f25
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `references`:** The exact package requirements for one script assembly and its upstream assemblies.

**Parameter `runtimeIdentifier`:** The runtime identifier selected for the active Editor or Player.

**Parameter `cancellationToken`:** Cancels restore and evaluation.

## Returns

The restored SDK asset paths.

## Exceptions

**Exception `T:System.NotSupportedException`:** The provider does not supply SDK package restore.
