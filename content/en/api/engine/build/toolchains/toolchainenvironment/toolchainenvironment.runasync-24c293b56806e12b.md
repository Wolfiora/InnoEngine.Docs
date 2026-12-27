---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.24c293b56806e12b02fdd14d2367da2530ae714ed585d2006b86c5ba741b4bc8
symbol: engine:Inno.Build.Toolchains:M:Inno.Build.Toolchains.ToolchainEnvironment.RunAsync(System.String,System.String,System.String,System.Threading.CancellationToken)
title: ToolchainEnvironment.RunAsync
kind: api
owners:
- Inno.Build.Toolchains
apiSurface: source-clr
sourceFingerprint: 828ff28aba58a7c241294586618dd9a636dd11c745da82a8ab8b5f36cd379343
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `fileName`:** The executable resolved by the host operating system.

**Parameter `arguments`:** Arguments quoted for the selected executable's command-line parser.

**Parameter `workingDirectory`:** The directory owned by the operation.

**Parameter `cancellationToken`:** Cancels the complete process tree and waits for output to finish draining.

## Returns

Completion after successful exit; failures and cancellation propagate.

## Exceptions

**Exception `T:System.InvalidOperationException`:** The process fails to start or exits unsuccessfully.

**Exception `T:System.OperationCanceledException`:** The operation was canceled.

**Exception `T:System.IO.IOException`:** Redirected output cannot be read or forwarded; the process tree is terminated before failure returns.
