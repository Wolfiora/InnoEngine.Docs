---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e240c2cea9dd3283afc06aa843a81a78c6dd20055e87962c809f92ccc344fa3a
symbol: engine:Inno.Editor.Project:M:Inno.Editor.Project.EditorProject.Open(System.String,Inno.Runtime.EngineHost,System.String,Inno.Scripting.Compiler.IScriptPresentationCompiler,Inno.Scripting.Reload.ScriptWorkerBudget,System.Func{Inno.Assets.Pipeline.AssetPipeline,Inno.Runtime.EngineHost,Inno.Build.IGameContentCompiler},System.Threading.CancellationToken)
title: EditorProject.Open
kind: api
owners:
- Inno.Editor.Project
apiSurface: source-clr
sourceFingerprint: 328863e960dff317d755e08f0e49f1360011999ec23676931ae48379b0c58285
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

**Parameter `workerBudget`:** The shared budget for the Editor's Authoring and Execution roles.

**Parameter `createPlayContentCompiler`:** The host's optional target compiler factory for worker content staging.

**Parameter `cancellationToken`:** Cancels before acquiring project ownership.

## Returns

The project owner responsible for retiring the acquired services.
