---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.062982c8e1ab483e6592165488f947a9f9157996ec092fb2d7a436710a800957
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueryClient.GetSystemsAsync(Inno.Editor.Scene.SceneTarget,System.Int32,System.Int32)
title: SceneQueryClient.GetSystemsAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 3f329a12212c1d533b322d975c1d860fb9750a304796de15815c171c92b89050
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
