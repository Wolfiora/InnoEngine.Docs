---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d3a3cde49db4186673c418600dbdb4ed3b1687232913119597f965bf23d8bf54
symbol: engine:Inno.Editor.Scene:M:Inno.Editor.Scene.SceneEdits.DeleteGameObjectsAsync(System.Collections.Generic.IReadOnlyList{Inno.Editor.Scene.SceneObjectSnapshot},System.Threading.CancellationToken)
title: SceneEdits.DeleteGameObjectsAsync
kind: api
owners:
- Inno.Editor.Scene
apiSurface: source-clr
sourceFingerprint: 27bfffaf2ab8a21b02696265feae85b89645611b1680b37c4462be8f2c18d32f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `targets`:** Distinct object snapshots; every owner is validated before the first mutation.

**Parameter `cancellationToken`:** Cancels before the owner admits the edit.

## Returns

The deletion outcome. An unavailable or stale target prevents every deletion.

## Remarks

Submit on the Editor owner thread. A Play selection must contain nonoverlapping roots in one scene. In Edit Mode, descendants covered by a selected ancestor are omitted.
