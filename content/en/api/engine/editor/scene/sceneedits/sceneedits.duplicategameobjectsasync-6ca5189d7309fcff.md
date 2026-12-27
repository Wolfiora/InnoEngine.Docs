---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.6ca5189d7309fcfffc3af2714628f59333e10f71525dff920435af55689aaba8
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.DuplicateGameObjectsAsync(System.Collections.Generic.IReadOnlyList{Inno.Editor.Scene.SceneObjectSnapshot},System.Threading.CancellationToken)
title: SceneEdits.DuplicateGameObjectsAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 28d338a82bc41ed0e1228765952a3152ad09cddc5f1b21e997eab2e012eed40e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `targets`:** Distinct object snapshots from one world. In paused Play, the roots must be nonoverlapping and in one scene.

**Parameter `cancellationToken`:** Cancels before the owner admits the edit.

## Returns

The outcome with the exact duplicate root references in source order on success.

## Remarks

Submit on the Editor owner thread. In paused Play, references between the copied subtrees resolve to the copied objects.
