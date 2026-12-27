---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.43b87ab8cdb230df8fae62d8179c0d620d61cc2bed9f68d23572118e5d3b39dc
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.InstantiatePrefabAsync(System.Guid,Inno.Editor.Scene.SceneObjectSnapshot,System.Threading.CancellationToken)
title: SceneEdits.InstantiatePrefabAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: e996367f97b41276a3c13578cb3598e18d6441df7697685038ce0271f4a6b727
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `prefabID`:** The persistent identity of the prefab in the asset catalog.

**Parameter `destination`:** The authoring scene or parent snapshot returned by SceneQueries.

**Parameter `cancellationToken`:** Cancels before the owner admits the edit.

## Returns

The result with the exact new root reference after the subtree is recorded in History.
