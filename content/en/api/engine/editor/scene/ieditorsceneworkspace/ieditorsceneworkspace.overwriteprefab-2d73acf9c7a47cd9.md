---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2d73acf9c7a47cd929d78773b170418d7740466224efba16a40fc5e5c834deba
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.IEditorSceneWorkspace.OverwritePrefab(Inno.Scene.GameObject,System.String)
title: IEditorSceneWorkspace.OverwritePrefab
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 9a59cd913edccdd95059dabfa9a32a010bb28a25f1906335547ffa90e203b584
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `gameObject`:** The new prefab root.

**Parameter `prefabPath`:** The source-relative path of the existing prefab.

## Returns

The normalized source-relative path that was written.

## Exceptions

**Exception `T:System.InvalidOperationException`:** Thrown while Play Mode runtime copies are active, when the path is not an existing writable prefab or when the asset cannot be persisted.
