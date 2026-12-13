---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.b706a5e1e0547be2a98cef0115d621da5f86fc5a82ac1198a95801c245b2ecba
symbol: engine:Inno.Scripting.Compiler:M:Inno.Scripting.Compiler.ScriptCompiler.GenerateProjectFiles(Inno.Scripting.Compiler.ScriptCompilationResult,System.Threading.CancellationToken)
title: ScriptCompiler.GenerateProjectFiles
kind: api
owners:
- Inno.Scripting.Compiler
apiSurface: source-clr
sourceFingerprint: 22b641c3b89dacab21133f3e37f5273838df6c4934df18cc039940f44a60235f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `compilation`:** The successful authoring compilation to project. Null captures project inputs for a standalone projection.

**Parameter `cancellationToken`:** Cancels waiting for the IDE publication lease. Once admitted, the writer completes publication.

## Exceptions

**Exception `T:System.OperationCanceledException`:** The caller canceled before acquiring the projection lease.

**Exception `T:System.ArgumentException`:** The supplied result does not contain a successful authoring compilation.

**Exception `T:System.InvalidOperationException`:** Thrown when the authoring asset pipeline is not initialized.
