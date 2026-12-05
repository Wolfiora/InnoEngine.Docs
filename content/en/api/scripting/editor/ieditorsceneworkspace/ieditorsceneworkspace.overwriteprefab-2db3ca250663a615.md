---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.2db3ca250663a615f8f88a7abc13c9eef8d359effbe233e750a14ddcd8cd436e
symbol: scripting:Inno.Editor.Scene:M:InnoEditor.Scene.IEditorSceneWorkspace.OverwritePrefab(InnoEngine.Scene.GameObject,System.String)
title: IEditorSceneWorkspace.OverwritePrefab
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: 567b8d5de49e69e20a7d075e26b8058d58c7af8ed2a0819b7eebaeeffbba71b1
apiScope: Editor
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
