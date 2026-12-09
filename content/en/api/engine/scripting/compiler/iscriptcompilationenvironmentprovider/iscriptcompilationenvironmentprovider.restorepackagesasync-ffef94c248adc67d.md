---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ffef94c248adc67d3b1496bd8f93154828dbff9f807d414107a864370c71bd11
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.IScriptCompilationEnvironmentProvider.RestorePackagesAsync(System.Collections.Generic.IReadOnlyList{Inno.Scripting.Compiler.ScriptPackageReference},System.String,System.Threading.CancellationToken)
title: IScriptCompilationEnvironmentProvider.RestorePackagesAsync
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: 516b3d7e48e1f75720c3db45d14d21c2c1fc9b5e98959040f6054520e2cd7825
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
