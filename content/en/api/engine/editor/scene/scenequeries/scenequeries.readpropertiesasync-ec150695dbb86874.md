---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.ec150695dbb86874c93dca5f1fda60fbac635fceec00e85085f03048f5f639f3
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneQueries.ReadPropertiesAsync(Inno.Editor.Interactions.EditorObjectReference,System.Int32,System.Int32,System.Threading.CancellationToken)
title: SceneQueries.ReadPropertiesAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 6ec52bb72f5c5565091b57d3b78899ea484ba9cc7227bd1c810fe27d35530ed2
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `reference`:** Exact property owner in the current world.

**Parameter `offset`:** Number of readable properties to skip.

**Parameter `count`:** Maximum number of rows, from one to one thousand.

**Parameter `cancellationToken`:** Cancels this read without disturbing other observers.

## Returns

An owned page. Unavailable targets fail the read instead of returning an empty page.
