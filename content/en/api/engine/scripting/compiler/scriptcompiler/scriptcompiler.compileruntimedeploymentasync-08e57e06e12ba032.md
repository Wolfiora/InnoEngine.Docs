---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.08e57e06e12ba03209c1f4c27685f325edf262a085ad10bc355322b06f98bd42
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.ScriptCompiler.CompileRuntimeDeploymentAsync(Inno.Scripting.Compiler.ScriptRuntimeDeploymentInputs,System.IProgress{Inno.Scripting.Compiler.ScriptCompilationProgress},System.Threading.CancellationToken)
title: ScriptCompiler.CompileRuntimeDeploymentAsync
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: 7a3da9235435f096820c4c40fc64bfbddfe48afcc6f5cf772d728713b506d738
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `deploymentInputs`:** The verified Player Support Pack references and generators whose contracts will execute the emitted scripts.

**Parameter `progress`:** Optional observer for monotonic compiler progress.

**Parameter `cancellationToken`:** The token that cancels compilation before an artifact generation is committed.

## Returns

The immutable diagnostics and runtime-only artifacts produced by the compilation attempt. Missing or mismatched selected Player inputs return failure before project source compilation.

## Exceptions

**Exception `T:System.OperationCanceledException`:** Thrown when `cancellationToken` is canceled.

**Exception `T:System.ArgumentNullException`:** Thrown when `deploymentInputs` is null.

**Exception `T:System.IO.IOException`:** Artifact publication fails, or cleanup fails after a complete cache tree commits.

**Exception `T:System.UnauthorizedAccessException`:** The filesystem continues denying artifact access after the bounded Core IO wait.

**Exception `T:System.AggregateException`:** Cache replacement and restoration both fail; the exception identifies the preserved previous tree.

## Remarks

Complete cache trees use Core IO atomic publication and replacement. Cancellation before commit preserves the previous tree; cancellation does not undo a committed cache. Cleanup failure after commit preserves the installed tree and remaining backup without activating a generation.
