---
uid: api.directory.engine.scripting.reload
title: "Reload"
kind: landing
owners: []
---

# Reload

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [IScriptExecutionProject](iscriptexecutionproject/index.md) | Supplies the project root and immutable runtime content to an execution session. |
| [IScriptReloadCoordinator](iscriptreloadcoordinator/index.md) | Coordinates host-owned state with an atomic script assembly generation transition. |
| [ScriptExecutionCheckpoint](scriptexecutioncheckpoint/index.md) | Carries a detached scene capture and the supervisor&#39;s receipt for its simulation boundary. |
| [ScriptExecutionPreview](scriptexecutionpreview/index.md) | Owns one preview in a published generation. Use on the Editor owner thread between frame exchanges. The preview shares the worker process with its siblings but has its own clock, input and scene identities. |
| [ScriptExecutionSession](scriptexecutionsession/index.md) | Owns one project world&#39;s published generation and at most one compilation being prepared. All operations start on the Editor owner thread between simulation frames. |
| [ScriptExecutionSupervisor](scriptexecutionsupervisor/index.md) | Owns one active execution process and one staging or retiring process for an Editor. Slots and their artifact leases remain owned until process exit is confirmed. |
| [ScriptExecutionWorker](scriptexecutionworker/index.md) | Connects the private execution role of the installed Editor to its launching process. |
| [ScriptReloadHost](scriptreloadhost/index.md) | Watches, compiles, and atomically activates one project&#39;s C# script assemblies. |
| [ScriptReloadOptions](scriptreloadoptions/index.md) | Configures automatic compilation requests and retired-generation verification. |
| [ScriptReloadProgress](scriptreloadprogress/index.md) | Atomically published progress owned by one reload request, containing no runtime or extension objects. |

