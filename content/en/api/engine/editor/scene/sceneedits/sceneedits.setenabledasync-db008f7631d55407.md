---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.db008f7631d5540729517325a740fa454b442a26a568ccdd53d6c9d3a2d7933d
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.SetEnabledAsync(Inno.Editor.Scene.SceneObjectSnapshot,System.Boolean,System.Threading.CancellationToken)
title: SceneEdits.SetEnabledAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 779a36ade296ce6003436dc8a25e0e2fb7d6e51736ad64b9e9ab03012d62f4da
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `target`:** The scene member snapshot with its previously observed flag.

**Parameter `enabled`:** Whether the member should be explicitly active or enabled.

**Parameter `cancellationToken`:** Cancels before admission; an admitted worker edit is drained.

## Returns

The addressed owner's outcome.

## Remarks

Submit on the Editor owner thread. Play applies the change between simulation steps.
