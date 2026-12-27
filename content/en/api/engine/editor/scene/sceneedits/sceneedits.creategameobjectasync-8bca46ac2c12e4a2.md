---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.8bca46ac2c12e4a2c793451212a63a9a348983821c068ec74729705c6b13c2fd
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.CreateGameObjectAsync(Inno.Editor.Scene.SceneObjectSnapshot,System.String,Inno.Core.Mathematics.Vector3,System.Threading.CancellationToken)
title: SceneEdits.CreateGameObjectAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: a38c9531faafbb9b105cc8cbb3bad49aadebd6a713598878de0461aaa42ec0ac
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `destination`:** The exact scene or parent snapshot and its captured hierarchy revision.

**Parameter `name`:** The nonblank initial display name.

**Parameter `localPosition`:** The finite position relative to the destination parent.

**Parameter `cancellationToken`:** Cancels before the owner admits the edit.

## Returns

The authoritative outcome with the exact new object reference on success.

## Remarks

Submit on the Editor owner thread. Play requires a paused worker.
