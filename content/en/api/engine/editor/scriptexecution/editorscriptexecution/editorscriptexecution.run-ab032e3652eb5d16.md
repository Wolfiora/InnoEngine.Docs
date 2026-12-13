---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ab032e3652eb5d16f1e677d4a46f50dd305541185e1e77efe7beaf4c44b9d7cb
symbol: engine:Inno.Editor.ScriptExecution:M:Inno.Editor.ScriptExecution.EditorScriptExecution.Run(System.Guid,System.String,System.Func{Inno.Runtime.EngineHost},System.Func{Inno.Scripting.Execution.ScriptExecutionModule,System.String,Inno.Extensibility.Modules.IModuleSource},System.Func{System.ValueTuple{Inno.Rendering.IRenderDevice,Inno.Rendering.IRenderLayerCompositionProgramProvider}},System.Threading.CancellationToken)
title: EditorScriptExecution.Run
kind: api
owners:
- Inno.Editor.ScriptExecution
apiSurface: source-clr
sourceFingerprint: 5d2f08ac6ae1649ea67c873bcfad31cab5434e6b23a3810fb20948acfece15bc
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `productBuildID`:** The shipped Editor entry's build identity.

**Parameter `projectDirectory`:** The project directory selected by the launching Editor.

**Parameter `createHost`:** Creates the worker-local engine host and catalog participants.

**Parameter `createModuleSource`:** Binds module declarations to artifacts in the verified directory.

**Parameter `createRendering`:** The explicit platform factory for a worker-owned offscreen device and its composition programs.

**Parameter `cancellationToken`:** Cancels the private worker role.
