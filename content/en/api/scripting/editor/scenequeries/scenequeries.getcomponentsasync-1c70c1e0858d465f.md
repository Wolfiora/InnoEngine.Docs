---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.1c70c1e0858d465f540e119ec1fdb552a2c393de69eff59e5cdb210f463cbc87
symbol: scripting:Inno.Editor.Scene:M:InnoEditor.Scene.SceneQueries.GetComponentsAsync(InnoEditor.Scene.SceneTarget,System.Int32,System.Int32)
title: SceneQueries.GetComponentsAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: 7043055cbdac4e7031233daefe46990c3d1c59624466b9ee4d90270620b18bff
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `owner`:** Exact address from a current query.

**Parameter `offset`:** Number of entries to skip.

**Parameter `count`:** Page size from one to one thousand.

## Returns

A detached page. A stale target or rejected query faults the task.
