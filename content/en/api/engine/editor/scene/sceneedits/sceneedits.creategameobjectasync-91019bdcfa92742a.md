---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.91019bdcfa92742ae9601b797f50cfd881620f2b8bbd19a257ef506ca40a084f
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.CreateGameObjectAsync(Inno.Editor.Scene.SceneObjectSnapshot,System.Threading.CancellationToken)
title: SceneEdits.CreateGameObjectAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 1807b94e34cb989897829a698615c13c7c8c363a0471f14681b1d285c27cfd84
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `destination`:** The scene or parent snapshot, including its captured hierarchy revision.

**Parameter `cancellationToken`:** Cancels before the owner admits the edit.

## Returns

The result with the exact reference of the new object on success.

## Remarks

Submit on the Editor owner thread. Play requires a paused worker.
