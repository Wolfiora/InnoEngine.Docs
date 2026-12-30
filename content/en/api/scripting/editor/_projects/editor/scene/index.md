---
uid: api.directory.scripting.editor._projects.editor.scene
title: "Scene"
kind: landing
owners: []
---

# Scene

Find types in this project category. Each type links to its exact declarations and member contracts.

## Types

| Type | Purpose |
| --- | --- |
| [SceneActionIDs](../../../sceneactionids/index.md) | Identifies scene authoring actions shared by presentation and automation. |
| [SceneAssetEntry](../../../sceneassetentry/index.md) | One project asset with an optional live action target. |
| [SceneAssetSnapshot](../../../sceneassetsnapshot/index.md) | Describes one cataloged asset that scene properties can reference, without loading or retaining it. |
| [SceneEditAvailability](../../../sceneeditavailability/index.md) | Describes whether a captured scene edit can currently be submitted. |
| [SceneEditBatch](../../../sceneeditbatch/index.md) | Groups a typed edit and its preconditions against an exact scene target. |
| [SceneEditReceipt](../../../sceneeditreceipt/index.md) | Final outcome from the Editor action owner. |
| [SceneEditResult](../../../sceneeditresult/index.md) | An independently owned scene edit outcome. Completion does not imply that a new projection was received. |
| [SceneEdits](../../../sceneedits/index.md) | Submits typed changes to the Editor&#39;s action and history owners from a project or plugin module. Await each outcome before using its targets. Never wait synchronously inside a worker callback. |
| [SceneEditStatus](../../../sceneeditstatus/index.md) | Reports the outcome from the addressed scene world, independently of Editor Action routing. |
| [SceneField](../../../scenefield/index.md) | An independently sampled property. Read its declared type with Get and refresh after a successful write. |
| [SceneFieldChange](../../../scenefieldchange/index.md) | A change prepared from one sampled field for an atomic multi-property edit. |
| [SceneMoveSource](../../../scenemovesource/index.md) | Captures the source hierarchy of one ordered move target when the gesture begins. |
| [SceneNode](../../../scenenode/index.md) | Detached scene, object, component or system in presentation order. |
| [SceneObjectDraft](../../../sceneobjectdraft/index.md) | Identifies a new object inside its creation batch. The draft has no runtime identity. |
| [SceneObjectKind](../../../sceneobjectkind/index.md) | Identifies the scene-owned role represented by a neutral query result. |
| [SceneObjectMove](../../../sceneobjectmove/index.md) | Describes where addressed objects move without retaining scene objects or presentation drop targets. |
| [SceneObjectSnapshot](../../../sceneobjectsnapshot/index.md) | Captures one scene member without retaining the object, its type or its plugin generation. |
| [ScenePlacement](../../../sceneplacement/index.md) | Describes a placement relative to the exact addressed scene or GameObject. |
| [ScenePropertyAssignment](../../../scenepropertyassignment/index.md) | Carries a proposed serialized property assignment without retaining its target or plugin types. |
| [ScenePropertyAssignments](../../../scenepropertyassignments/index.md) | Carries ordered property assignments applied by scene/set-properties as one History entry. |
| [ScenePropertyEdit](../../../scenepropertyedit/index.md) | A single isolated property gesture. Await samples in order and finish with CommitAsync or CancelAsync. |
| [ScenePropertySnapshot](../../../scenepropertysnapshot/index.md) | Captures a readable scene property as neutral metadata and a bounded structured value. |
| [SceneQueries](../../../scenequeries/index.md) | Queries the presented world from an isolated Editor module. Resolve through context.modules on start. Await results without blocking a callback. The next Editor frames carry the request and reply. |
| [SceneSelectionMatch](../../../sceneselectionmatch/index.md) | Identifies one unambiguous component on the selected object. Reacquire after a selection or generation change. |
| [SceneTarget](../../../scenetarget/index.md) | Identifies one live object in the issuing Editor session. Requery after a world or script replacement. |
| [SceneTransformAssignment](../../../scenetransformassignment/index.md) | Describes the transform channels to change without retaining scene objects or mutation callbacks. |
| [SceneTypeSnapshot](../../../scenetypesnapshot/index.md) | Describes a current concrete scene extension without retaining its CLR declaration. |

