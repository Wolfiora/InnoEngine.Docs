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
| [AuthoringCondition](authoringcondition/index.md) | Describes one declared sibling comparison without retaining a script type. |
| [AuthoringElement](authoringelement/index.md) | Carries the detached state and scalar value projection of a scene contribution. |
| [AuthoringElementKind](authoringelementkind/index.md) | Identifies a scene contribution without exposing the worker&#39;s type. |
| [AuthoringField](authoringfield/index.md) | Captures the static presentation and write restrictions of an isolated scene member. |
| [AuthoringInputCodec](authoringinputcodec/index.md) | Transfers an editor asset&#39;s identity, canonical path and raw property bytes on either worker channel. |
| [AuthoringManifest](authoringmanifest/index.md) | Freezes the contributions owned by one authenticated worker. |
| [AuthoringModule](authoringmodule/index.md) | Describes one isolated Editor configuration owner. |
| [AuthoringPropertyRequest](authoringpropertyrequest/index.md) | Requests a property read or an ordered replacement in the active script generation. |
| [AuthoringType](authoringtype/index.md) | Describes a project type without exposing its runtime metadata. |
| [IAuthoringModuleRuntime](iauthoringmoduleruntime/index.md) | Runs project editor modules inside the isolated authoring process for one compilation. Dispose stops the generation before other authoring owners are released. |
| [IScriptExecutionProject](iscriptexecutionproject/index.md) | Supplies the project root and immutable runtime content to an execution session. |
| [IScriptReloadCoordinator](iscriptreloadcoordinator/index.md) | Coordinates host-owned state with an atomic script assembly generation transition. |
| [ScriptAuthoringSession](scriptauthoringsession/index.md) | Owns the published authoring process, staged claims and retirement for one project. |
| [ScriptAuthoringWorker](scriptauthoringworker/index.md) | Owns the extension registry for one isolated authoring generation. |
| [ScriptExecutionCheckpoint](scriptexecutioncheckpoint/index.md) | Carries a detached scene capture and the supervisor&#39;s receipt for its simulation boundary. |
| [ScriptExecutionFailure](scriptexecutionfailure/index.md) | Identifies the boundary at which a world lost publication or exchange authority. |
| [ScriptExecutionPreview](scriptexecutionpreview/index.md) | Owns one preview in a published generation. Use on the Editor owner thread between frame exchanges. The preview shares the worker process with its siblings but has its own clock, input and scene identities. |
| [ScriptExecutionPublication](scriptexecutionpublication/index.md) | Describes the result of applying one compilation to an active Play world. |
| [ScriptExecutionPublicationResult](scriptexecutionpublicationresult/index.md) | Describes one owner-thread publication poll. Only a published identity may submit work. |
| [ScriptExecutionSession](scriptexecutionsession/index.md) | Owns one project world&#39;s published generation and at most one compilation being prepared. All operations start on the Editor owner thread between simulation frames. |
| [ScriptExecutionSupervisor](scriptexecutionsupervisor/index.md) | Owns one active execution process and one staging or retiring process for an Editor. Slots and their artifact leases remain owned until process exit is confirmed. |
| [ScriptExecutionWorker](scriptexecutionworker/index.md) | Connects the private execution role of the installed Editor to its launching process. |
| [ScriptReloadHost](scriptreloadhost/index.md) | Watches, compiles, and atomically activates one project&#39;s C# script assemblies. |
| [ScriptReloadOptions](scriptreloadoptions/index.md) | Configures automatic compilation requests and retired-generation verification. |
| [ScriptReloadProgress](scriptreloadprogress/index.md) | Atomically published progress owned by one reload request, containing no runtime or extension objects. |
| [ScriptTestDeployment](scripttestdeployment/index.md) | Projects the published compiler artifacts into the test worker&#39;s private protocol. |
| [ScriptTestLoader](scripttestloader/index.md) | Activates only the verified module closure supplied by the project test launcher. |
| [ScriptWorkerBudget](scriptworkerbudget/index.md) | Limits one Editor to one Authoring worker, one Execution worker and one shared replacement. Pass the same instance to both roles. A retiring process holds its place until confirmed exit. |
| [ScriptWorkerBudgetStatistics](scriptworkerbudgetstatistics/index.md) | Reports project worker admission and its breakdown by role. |
| [ScriptWorkerRoleStatistics](scriptworkerrolestatistics/index.md) | Reports worker admission for one role within a project. |

