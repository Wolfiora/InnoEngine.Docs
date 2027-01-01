---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e6a4b9887769df00c33f4908b307703751a3285f29fb5e37d10e195def46b94e
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.RenameGameObjectAsync(Inno.Editor.Scene.SceneObjectSnapshot,System.String,System.Threading.CancellationToken)
title: SceneEdits.RenameGameObjectAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: a7982f230c1fda83ae5ffe99468f89b7a87ecb6218f016b4299b93047d2691b7
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** An object snapshot from the addressed world.

**Parameter `name`:** The non-blank new display name.

**Parameter `cancellationToken`:** Cancels before admission; an admitted worker request is drained.

## Returns

The authoritative outcome, including a conflict if the name changed.

## Remarks

Submit on the Editor owner thread. Play applies the change between simulation steps.
