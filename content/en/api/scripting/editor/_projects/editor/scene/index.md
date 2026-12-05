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
| [IEditorSceneWorkspace](../../../ieditorsceneworkspace/index.md) | Exposes the active Edit or Play scene presentation and the persistence operations available to it. |
| [SceneActionIDs](../../../sceneactionids/index.md) | Identifies scene authoring actions shared by presentation and automation. |
| [SceneAssetSnapshot](../../../sceneassetsnapshot/index.md) | Describes one cataloged asset that scene properties can reference, without loading or retaining it. |
| [SceneEdits](../../../sceneedits/index.md) | Applies scene-document mutations and records compact, reload-safe inverse data in editor history. |
| [SceneHierarchyEdit](../../../scenehierarchyedit/index.md) | Exposes world-owned hierarchy operations inside one atomic scene history mutation. |
| [SceneObjectKind](../../../sceneobjectkind/index.md) | Identifies the scene-owned role represented by a neutral query result. |
| [SceneObjectMove](../../../sceneobjectmove/index.md) | Describes where addressed objects move without retaining scene objects or presentation drop targets. |
| [SceneObjectSnapshot](../../../sceneobjectsnapshot/index.md) | Captures one scene member without retaining the object, its type or its plugin generation. |
| [ScenePropertyAssignment](../../../scenepropertyassignment/index.md) | Carries a proposed serialized property assignment without retaining its target or plugin types. |
| [ScenePropertyAssignments](../../../scenepropertyassignments/index.md) | Carries ordered property assignments applied by scene/set-properties as one History entry. |
| [ScenePropertySnapshot](../../../scenepropertysnapshot/index.md) | Captures a readable scene property as neutral metadata and a bounded structured value. |
| [SceneQueries](../../../scenequeries/index.md) | Reads the presented scene world through explicit identities and independently owned snapshots. |
| [SceneTransformAssignment](../../../scenetransformassignment/index.md) | Describes the transform channels to change without retaining scene objects or mutation callbacks. |
| [SceneTypeSnapshot](../../../scenetypesnapshot/index.md) | Describes a current concrete scene extension without retaining its CLR declaration. |

