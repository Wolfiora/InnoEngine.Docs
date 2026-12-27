---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.5d966a3efec1a3e4e5ab53b3741636e9aa639204b762e785f6580fb2270093f9
symbol: engine:Inno.Scene:M:Inno.Scene.SceneWorld.MoveGameObjects(System.Collections.Generic.IReadOnlyList{Inno.Core.Identity.RuntimeIdentity},Inno.Core.Identity.RuntimeIdentity,System.Nullable{Inno.Core.Identity.RuntimeIdentity},System.Int32)
title: SceneWorld.MoveGameObjects
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: c9210ac154af3cfb29f79881af133051113d281923f9329dab013658c1c5de37
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `targets`:** Runtime identities of the selected GameObjects in this world.

**Parameter `destination`:** The runtime identity of the loaded destination scene in this world.

**Parameter `parent`:** The runtime identity of the new parent, or null for a move to scene roots.

**Parameter `insertionIndex`:** The insertion index after excluding the moved roots. An index past the end appends them.

## Returns

Detached placements of the moved roots, or an empty list when their placement did not change.

## Exceptions

**Exception `T:System.ArgumentOutOfRangeException`:** The insertion index is negative.

**Exception `T:System.InvalidOperationException`:** A scene or target is not available in this world, or the move would form a cycle.

**Exception `T:System.AggregateException`:** A mutation and its compensation both failed.
