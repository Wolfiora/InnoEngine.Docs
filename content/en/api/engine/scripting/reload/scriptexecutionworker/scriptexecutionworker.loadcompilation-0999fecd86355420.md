---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0999fecd863554207dd976ac116cbd7e860aa608017241ba6177253067083b7b
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptExecutionWorker.LoadCompilation(Inno.Scripting.Execution.ScriptExecutionChannel,System.String,Inno.Extensibility.Modules.ModuleHost,System.Func{Inno.Scripting.Execution.ScriptExecutionModule,System.String,Inno.Extensibility.Modules.IModuleSource},System.Threading.CancellationToken)
title: ScriptExecutionWorker.LoadCompilation
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 3f1e127c0b8433e9647fb496b4ab170a01631690be2909c49e74d026a7603925
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `channel`:** The channel authenticated by `M:Inno.Scripting.Reload.ScriptExecutionWorker.Run(System.Guid,System.Action{Inno.Scripting.Execution.ScriptExecutionIdentity,Inno.Scripting.Execution.ScriptExecutionChannel,Inno.Scripting.Execution.ScriptExecutionChannel,System.Threading.CancellationToken},System.Threading.CancellationToken)`.

**Parameter `projectDirectory`:** The launch-selected project directory.

**Parameter `modules`:** The worker-owned module host, already configured with local catalog participants.

**Parameter `createModuleSource`:** Creates a module source restricted to the supplied verified artifact directory.

**Parameter `cancellationToken`:** Cancels verification and loading of the compiled generation.

## Returns

The verified runtime content pack path and SHA-256 identity, or null for a generation without deployed assets.
