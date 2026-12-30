---
uid: api.directory.engine.editor.scene
title: "Scene"
kind: landing
owners: []
---

# Scene

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [AnimationPlaybackParameterEdit](animationplaybackparameteredit/index.md) | A detached input change to the playback read when the gesture was submitted. |
| [AuthoringCommandSnapshot](authoringcommandsnapshot/index.md) | Describes a command at a specific scene and worker revision. |
| [AuthoringInvocation](authoringinvocation/index.md) | Carries one versioned command selected from the authoring query. |
| [EditorProjectLauncher](editorprojectlauncher/index.md) | Connects project commands to the application&#39;s window and process lifetime. |
| [EditorSceneWorkspaceHost](editorsceneworkspacehost/index.md) | Owns an editor scene workspace created outside the attribute-discovered editor application. |
| [IEditorGameScenePresentation](ieditorgamescenepresentation/index.md) | Supplies the scene set that represents the game to Editor viewport consumers without exposing runtime-session ownership. |
| [IEditorPreviewWorlds](ieditorpreviewworlds/index.md) | Publishes local preview worlds to the shared scene queries. |
| [IEditorScenePlayMode](ieditorsceneplaymode/index.md) | Supplies the authoring scene set and presents detached Play projections. |
| [IEditorSceneWorkspace](ieditorsceneworkspace/index.md) | Exposes the active Edit or Play scene presentation and the persistence operations available to it. |
| [SceneActionIDs](sceneactionids/index.md) | Identifies scene authoring actions shared by presentation and automation. |
| [SceneAssetEntry](sceneassetentry/index.md) | One project asset with an optional live action target. |
| [SceneAssetSnapshot](sceneassetsnapshot/index.md) | Describes one cataloged asset that scene properties can reference, without loading or retaining it. |
| [SceneAuthoringClient](sceneauthoringclient/index.md) | Owns the isolated generation&#39;s Scene clients. Each admitted Editor tick may carry one request. No worker blocks waiting for a response and no work is replayed on a replacement generation. |
| [SceneEditAction&lt;TArgument&gt;](sceneeditaction/index.md) | Routes an exact scene target through the shared action result and availability contracts. |
| [SceneEditAvailability](sceneeditavailability/index.md) | Describes whether a captured scene edit can currently be submitted. |
| [SceneEditBatch](sceneeditbatch/index.md) | Groups a typed edit and its preconditions against an exact scene target. |
| [SceneEditClient](sceneeditclient/index.md) | Submits typed changes to the Editor&#39;s action and history owners from a project or plugin module. Await each outcome before using its targets. Never wait synchronously inside a worker callback. |
| [SceneEditReceipt](sceneeditreceipt/index.md) | Final outcome from the Editor action owner. |
| [SceneEditResult](sceneeditresult/index.md) | An independently owned scene edit outcome. Completion does not imply that a new projection was received. |
| [SceneEdits](sceneedits/index.md) | Applies scene-document mutations and records compact, reload-safe inverse data in editor history. |
| [SceneEdits.PropertyEditor](propertyeditor/index.md) | Owns the sampled fields and gesture for one isolated inspector. Process inputs serially on the Editor thread. |
| [SceneEditStatus](sceneeditstatus/index.md) | Reports the outcome from the addressed scene world, independently of Editor Action routing. |
| [SceneField](scenefield/index.md) | An independently sampled property. Read its declared type with Get and refresh after a successful write. |
| [SceneFieldChange](scenefieldchange/index.md) | A change prepared from one sampled field for an atomic multi-property edit. |
| [SceneFieldEdit](scenefieldedit/index.md) | A single isolated property gesture. Await samples in order and finish with CommitAsync or CancelAsync. |
| [SceneHierarchyChange](scenehierarchychange/index.md) | A verified hierarchy update between consecutive Editor publications. |
| [SceneMetadataAssignment](scenemetadataassignment/index.md) | Assigns any combination of built-in metadata fields on one exact scene or object. |
| [SceneMoveSource](scenemovesource/index.md) | Captures the source hierarchy of one ordered move target when the gesture begins. |
| [SceneNode](scenenode/index.md) | Detached scene, object, component or system in presentation order. |
| [SceneObjectDraft](sceneobjectdraft/index.md) | Identifies a new object inside its creation batch. The draft has no runtime identity. |
| [SceneObjectKind](sceneobjectkind/index.md) | Identifies the scene-owned role represented by a neutral query result. |
| [SceneObjectMove](sceneobjectmove/index.md) | Describes where addressed objects move without retaining scene objects or presentation drop targets. |
| [SceneObjectSnapshot](sceneobjectsnapshot/index.md) | Captures one scene member without retaining the object, its type or its plugin generation. |
| [SceneOverlayProjection](sceneoverlayprojection/index.md) | Projects contributor geometry and resolves selectable icons in logical viewport coordinates. |
| [ScenePickResult](scenepickresult/index.md) | A detached Scene hit with optional local translation axes from the displayed image. |
| [ScenePlacement](sceneplacement/index.md) | Describes a placement relative to the exact addressed scene or GameObject. |
| [ScenePropertyAssignment](scenepropertyassignment/index.md) | Carries a proposed serialized property assignment without retaining its target or plugin types. |
| [ScenePropertyAssignments](scenepropertyassignments/index.md) | Carries ordered property assignments applied by scene/set-properties as one History entry. |
| [ScenePropertyEdit](scenepropertyedit/index.md) | Binds updates to one captured field and one undo boundary. Use on the Editor owner thread. |
| [ScenePropertyObservation](scenepropertyobservation/index.md) | Tracks published Edit conditions and the Play targets whose properties one Editor consumer displays. |
| [ScenePropertyProjectionState](scenepropertyprojectionstate/index.md) | Describes the state of locally published Play property data for an exact target. |
| [ScenePropertySelection](scenepropertyselection/index.md) | Binds a common field to its exact selection. Each projected owner retains its own comparison value. |
| [ScenePropertySnapshot](scenepropertysnapshot/index.md) | Captures a readable scene property as neutral metadata and a bounded structured value. |
| [SceneQueries](scenequeries/index.md) | Reads the presented scene world through explicit identities and independently owned snapshots. |
| [SceneQueryClient](scenequeryclient/index.md) | Queries the presented world from an isolated Editor module. Resolve through context.modules on start. Await results without blocking a callback. The next Editor frames carry the request and reply. |
| [SceneSelectionMatch](sceneselectionmatch/index.md) | Identifies one unambiguous component on the selected object. Reacquire after a selection or generation change. |
| [SceneTarget](scenetarget/index.md) | Identifies one live object in the issuing Editor session. Requery after a world or script replacement. |
| [SceneTransformAssignment](scenetransformassignment/index.md) | Describes the transform channels to change without retaining scene objects or mutation callbacks. |
| [SceneTypeSnapshot](scenetypesnapshot/index.md) | Describes a current concrete scene extension without retaining its CLR declaration. |
| [SceneViewport](sceneviewport/index.md) | Coordinates scene-specific cameras, contributor tools and interaction ownership independently of the window system. |

