---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.0b2e511b9e1af4304fecc29974559ad795116a7b2ecb41e577607f018215eaf3
symbol: engine:Inno.Scripting.Reload:M:Inno.Scripting.Reload.ScriptAuthoringWorker.Run(System.String,Inno.Extensibility.Modules.ModuleHost,Inno.Extensibility.Types.TypeCatalog,Inno.Core.Serialization.SerializationRegistry,System.Func{Inno.Scripting.Execution.ScriptExecutionModule,System.String,Inno.Extensibility.Modules.IModuleSource},Inno.Scripting.Reload.IAuthoringModuleRuntime,System.Threading.CancellationToken)
title: ScriptAuthoringWorker.Run
kind: api
owners:
- Inno.Scripting.Reload
apiSurface: source-clr
sourceFingerprint: 3a2497f14ad34f5c9de1df6567d6a9a73074828170f0e40792c9ead69fb0e7e7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `directory`:** Launch-selected project root.

**Parameter `modules`:** The worker's private module host.

**Parameter `types`:** The worker's private type catalog.

**Parameter `serialization`:** The worker's serialization metadata.

**Parameter `createSource`:** Creates a platform source for a verified module.

**Parameter `editorModules`:** Isolated editor module lifecycle for the active authoring generation.

**Parameter `cancellationToken`:** The entry cancellation token.
