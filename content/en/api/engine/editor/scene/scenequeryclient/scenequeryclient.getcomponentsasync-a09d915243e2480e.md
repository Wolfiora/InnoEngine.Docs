---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.a09d915243e2480e9984134ea09e96857712164b3b5cb2d2d5af1ec25cfb8058
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueryClient.GetComponentsAsync(Inno.Editor.Scene.SceneTarget,System.Int32,System.Int32)
title: SceneQueryClient.GetComponentsAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: fdb0005adee38519aa445ef26814634768a903200175e62e4946f8e2918963f2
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
