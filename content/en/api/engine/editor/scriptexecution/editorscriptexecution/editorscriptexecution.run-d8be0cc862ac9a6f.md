---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d8be0cc862ac9a6ff7f689daad0c5a967f1cf761d69385d094c172274b61f75a
symbol: engine:Inno.Editor.ScriptExecution:M:Inno.Editor.ScriptExecution.EditorScriptExecution.Run(System.Guid,System.String,System.Func{Inno.Runtime.EngineHost},System.Func{Inno.Scripting.Execution.ScriptExecutionModule,System.String,Inno.Extensibility.Modules.IModuleSource},System.Func{System.ValueTuple{Inno.Rendering.IRenderDevice,Inno.Rendering.IRenderLayerCompositionProgramProvider}},System.Func{Inno.Scripting.Execution.ScriptExecutionIdentity,System.ValueTuple{System.Int32,System.Int32},Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Adapter.Presentation.ExecutionPresentationDevice},System.Func{Inno.Runtime.RuntimeSession,Inno.Audio.AudioProjectSettings,Inno.Audio.Runtime.AudioBackend},System.Func{Inno.UI.IUIBackend},System.Threading.CancellationToken)
title: EditorScriptExecution.Run
kind: api
owners:
- Inno.Editor.ScriptExecution
apiSurface: source-clr
sourceFingerprint: cec736999ac87425a95b0ecf37e1f9e309aa03db9e64772a7cc225063302c885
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

**Parameter `createPresentation`:** Creates the generation-owned interactive surface. The authenticated channel carries optional platform offers. Preparation and completion run on the worker thread.

**Parameter `createPlayAudio`:** Composes session audio in the Play, Preview and audition workers. Non-audio execution hosts may omit it.

**Parameter `createUI`:** Creates the UI backend owned by each isolated Play or Preview session.

**Parameter `cancellationToken`:** Cancels the private worker role.
