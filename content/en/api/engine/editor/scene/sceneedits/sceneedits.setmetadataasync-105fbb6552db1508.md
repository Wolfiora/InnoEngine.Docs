---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.105fbb6552db1508aa5df6a315f3fc859b459931cecb291bfbab729cbc3de578
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.SetMetadataAsync(System.Collections.Generic.IReadOnlyList{Inno.Editor.Scene.SceneMetadataAssignment},System.Threading.CancellationToken)
title: SceneEdits.SetMetadataAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 64ec6dfb15165543ff639d1102b7988f089af9f1699e450e976f0f8656f58752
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

Call on the Editor owner thread. Only names can be assigned on scenes. Play requires a paused worker.
