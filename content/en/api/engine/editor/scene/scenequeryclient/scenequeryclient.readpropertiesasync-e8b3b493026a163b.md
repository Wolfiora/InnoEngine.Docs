---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e8b3b493026a163bee0b72a8a85160f949e8571150b7e819fa4f36eb3ec89fd4
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueryClient.ReadPropertiesAsync(Inno.Editor.Scene.SceneTarget,System.Int32,System.Int32)
title: SceneQueryClient.ReadPropertiesAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 8506007a916f6de871704d87dd2aa69cd6eb3fe51e7f1bce1f4177e22bfa7201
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
