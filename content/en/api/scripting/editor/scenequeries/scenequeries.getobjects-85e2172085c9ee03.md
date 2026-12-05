---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.85e2172085c9ee03b16136648c1c2ba77b91beb916633965a3e02998a262d6ef
symbol: scripting:Inno.Editor.Scene:M:InnoEditor.Scene.SceneQueries.GetObjects(InnoEditor.Interactions.EditorObjectReference,System.Int32,System.Int32)
title: SceneQueries.GetObjects
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: 7f0376c8aee3bece31ec3503ae7ee86d6a5a3f2a2f404ec0284a1d1bec4ae982
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `scene`:** Exact reference to a currently presented scene.

**Parameter `offset`:** Non-negative number of objects to skip.

**Parameter `count`:** Maximum page size, from one through one thousand.

## Returns

An owned page whose parent references describe hierarchy without recursive expansion.
