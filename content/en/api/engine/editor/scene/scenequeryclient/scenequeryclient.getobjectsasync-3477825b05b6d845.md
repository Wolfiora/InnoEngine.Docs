---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.3477825b05b6d84551d551b01b45f14f2e14f2bc3f93fde0279432fe2767a5bd
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueryClient.GetObjectsAsync(Inno.Editor.Scene.SceneTarget,System.Int32,System.Int32)
title: SceneQueryClient.GetObjectsAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: fa4b309cf1085fdf53e74805e684f197c8b9885e8f2c84f36da9d73c5e37c826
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
