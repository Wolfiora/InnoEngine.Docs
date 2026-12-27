---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.70427d85fe92434553178b881d967535dac8248268a879610c1c844e191ebb48
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.ScriptCompiler.GenerateProjectFilesAsync(Inno.Scripting.Compiler.ScriptCompilationResult,System.Threading.CancellationToken)
title: ScriptCompiler.GenerateProjectFilesAsync
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: dd5dae6f6ec8fa96a32e343244171016c830484e8b3961cb350fa9b850afa236
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `compilation`:** A successful authoring result from this compiler, or null to capture inputs on the calling thread.

**Parameter `cancellationToken`:** Cancels capture, admission or the active Compiler exchange.

## Returns

Completion after publication or the observed compilation failure.

## Exceptions

**Exception `T:System.ArgumentException`:** The result belongs to another project or lacks a successful authoring generation.

**Exception `T:System.InvalidOperationException`:** The authoring pipeline is unavailable or the worker cannot admit this operation.

**Exception `T:System.OperationCanceledException`:** The caller canceled publication or the Compiler exchange timed out.
