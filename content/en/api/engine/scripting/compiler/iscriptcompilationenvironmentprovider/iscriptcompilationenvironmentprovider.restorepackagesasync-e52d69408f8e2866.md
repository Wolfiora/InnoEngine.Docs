---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e52d69408f8e28660ca9783816cd0096db46f66acc90a601d98d7f8ad8905232
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.IScriptCompilationEnvironmentProvider.RestorePackagesAsync(System.Collections.Generic.IReadOnlyList{Inno.Scripting.Compiler.ScriptPackageReference},System.String,System.Boolean,System.Threading.CancellationToken)
title: IScriptCompilationEnvironmentProvider.RestorePackagesAsync
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: 16e2a28b2bd3631657425e90b32077b0bc47e83f3fc715458cda35c45d1aa1d0
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `references`:** The exact package requirements for one script assembly and its upstream assemblies.

**Parameter `runtimeIdentifier`:** The runtime identifier selected for the active Editor or Player.

**Parameter `refresh`:** Runs a fresh SDK restore for a deployment, including the SDK's restore diagnostics and audit policy.

**Parameter `cancellationToken`:** Cancels restore and evaluation.

## Returns

The frozen images of the managed assets selected by the SDK.

## Exceptions

**Exception `T:System.NotSupportedException`:** The provider does not supply SDK package restore.
