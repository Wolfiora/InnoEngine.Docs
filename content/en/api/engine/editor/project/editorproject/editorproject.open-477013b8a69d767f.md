---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.477013b8a69d767f9a21f0a447e4b66b34a772ce5c69c8d2b54ab1583576525f
symbol: engine:Inno.Editor.Project:M:Inno.Editor.Project.EditorProject.Open(System.String,Inno.Runtime.EngineHost,System.String,Inno.Scripting.Compiler.IScriptPresentationCompiler,System.Threading.CancellationToken)
title: EditorProject.Open
kind: api
owners:
- Inno.Editor.Project
apiSurface: source-clr
sourceFingerprint: cbcb10b9823bff2e393499ccb9ab726e0f7f3a99fd6d6f9c499d5bdfc1ddd234
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `projectDirectory`:** The project root containing Assets, Plugins and Library.

**Parameter `engineHost`:** The borrowed metadata-configured engine, which must outlive this project.

**Parameter `dotnetHost`:** The explicit SDK executable used by formal script compilation.

**Parameter `presentationCompiler`:** The optional host compiler for marked Editor presentation assemblies.

**Parameter `cancellationToken`:** Cancels before acquiring project ownership.

## Returns

The project owner responsible for retiring the acquired services.

## See also

`M:Inno.Editor.Project.EditorProject.Open(System.String,Inno.Runtime.EngineHost,System.String,System.Threading.CancellationToken)`
