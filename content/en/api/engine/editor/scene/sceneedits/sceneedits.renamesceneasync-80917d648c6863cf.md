---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.80917d648c6863cf7954bd2052b81055221656674038faea128623767c873b8b
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.RenameSceneAsync(Inno.Editor.Scene.SceneObjectSnapshot,System.String,System.Threading.CancellationToken)
title: SceneEdits.RenameSceneAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 579eee8de6db94b335360c2e468615310f37165ce3da8d13cd6b248c431a688a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** A scene snapshot from the addressed world.

**Parameter `name`:** The non-blank new display name.

**Parameter `cancellationToken`:** Cancels before admission; an admitted worker request is drained.

## Returns

The authoritative outcome, including a conflict if the name changed.

## Remarks

Submit on the Editor owner thread. Play requires a paused worker.
