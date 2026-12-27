---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.7f66fce18b42c1824ac289e927dcc6b94a3676261d0dbb7e45c0d4020b749636
symbol: scripting:Inno.Editor.Scene:M:InnoEditor.Scene.SceneQueries.GetObjectsAsync(InnoEditor.Scene.SceneTarget,System.Int32,System.Int32)
title: SceneQueries.GetObjectsAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: editor-script
sourceFingerprint: 1ecdcb9553fd2d4c38ef7178f2cf38bd5b4520ef94ad3fe63708dcc1a9a2c99c
apiScope: Editor
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `scene`:** Exact address from a current query.

**Parameter `offset`:** Number of entries to skip.

**Parameter `count`:** Page size from one to one thousand.

## Returns

A detached page. A stale target or rejected query faults the task.
