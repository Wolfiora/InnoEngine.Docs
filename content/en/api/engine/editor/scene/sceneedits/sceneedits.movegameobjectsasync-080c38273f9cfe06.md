---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.080c38273f9cfe06e4725c1e22336bd9a091da9cf92404be2d14992e88643681
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.MoveGameObjectsAsync(System.Collections.Generic.IReadOnlyList{Inno.Editor.Scene.SceneObjectSnapshot},Inno.Editor.Scene.SceneObjectSnapshot,Inno.Editor.Scene.ScenePlacement,System.Nullable{System.Int32},System.Threading.CancellationToken)
title: SceneEdits.MoveGameObjectsAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 90824d1d3b65d60719b1a9266dd6ba022c77648b6061162fa6f07414bd5033e7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `targets`:** The selected object snapshots from the same world as the destination.

**Parameter `destination`:** The captured scene or object relative to which objects will be moved.

**Parameter `placement`:** Whether to place the objects inside, before, or after the destination.

**Parameter `index`:** For inside placement, the index after removing the moving roots. Null appends.

**Parameter `cancellationToken`:** Cancels before admission; an admitted worker request is drained.

## Returns

The addressed world's outcome. Retired snapshots are not rebound.

## Remarks

Submit on the Editor owner thread. Play applies the change between simulation steps.
