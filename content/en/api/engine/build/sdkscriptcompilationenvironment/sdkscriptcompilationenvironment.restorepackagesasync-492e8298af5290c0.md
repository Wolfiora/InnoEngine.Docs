---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.492e8298af5290c08799e2afcaee4a4b0a7ec9c55818bd520b7f14c88cc59eee
symbol: engine:Inno.Build:M:Inno.Build.SdkScriptCompilationEnvironment.RestorePackagesAsync(System.Collections.Generic.IReadOnlyList{Inno.Scripting.Compiler.ScriptPackageReference},System.String,System.Boolean,System.Threading.CancellationToken)
title: SdkScriptCompilationEnvironment.RestorePackagesAsync
kind: api
owners:
- Inno.Build
apiSurface: source-clr
sourceFingerprint: 14cf5debb77a4e2a71e5f2af1809ea1174e1bf6bfea77faa76b97320e236d522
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
