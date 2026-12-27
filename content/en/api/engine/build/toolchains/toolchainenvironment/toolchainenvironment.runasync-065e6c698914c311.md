---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.065e6c698914c3118135fbf868f3af2fc610a91712862e67d298556edc552d6f
symbol: engine:Inno.Build.Toolchains:M:Inno.Build.Toolchains.ToolchainEnvironment.RunAsync(Inno.Build.Toolchains.NativeBuildContext,System.String,System.String,System.String,System.Threading.CancellationToken)
title: ToolchainEnvironment.RunAsync
kind: api
owners:
- Inno.Build.Toolchains
apiSurface: source-clr
sourceFingerprint: f7dac51688cbf5f2f19df916116204256b1dc90cbb58015342005827043a8d32
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `context`:** The context resolved before artifact fingerprinting.

**Parameter `fileName`:** A selected command or an absolute executable declared in the component inputs.

**Parameter `arguments`:** Arguments quoted for the selected executable's command-line parser.

**Parameter `workingDirectory`:** The operation's source snapshot or intermediate directory.

**Parameter `cancellationToken`:** Cancels and retires the complete process tree.

## Returns

Completion after the command exits successfully and its streams drain.

## Exceptions

**Exception `T:System.InvalidOperationException`:** Tools are unresolved or execution fails.

**Exception `T:System.OperationCanceledException`:** The operation was canceled.
