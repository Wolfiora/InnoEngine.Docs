---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.105fbb6552db1508aa5df6a315f3fc859b459931cecb291bfbab729cbc3de578
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.SetMetadataAsync(System.Collections.Generic.IReadOnlyList{Inno.Editor.Scene.SceneMetadataAssignment},System.Threading.CancellationToken)
title: SceneEdits.SetMetadataAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: f0e04a020957e2d7a3007c70358c0e02c4015cd1775a2cd42e91d45f37472ee8
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `assignments`:** One assignment per distinct scene or object.

**Parameter `cancellationToken`:** Cancels before admission; the owner finishes an admitted edit.

## Returns

The authoritative outcome. An applied batch records one History entry.

## Remarks

Call on the Editor owner thread. Only names can be assigned on scenes. Play applies the change between simulation steps.
