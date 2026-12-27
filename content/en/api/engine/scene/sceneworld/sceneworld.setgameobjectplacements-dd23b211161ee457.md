---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.dd23b211161ee45784b1b870d3f92e5d86f83f909441809873d2c31b526c8705
symbol: engine:Inno.Scene:M:Inno.Scene.SceneWorld.SetGameObjectPlacements(System.Collections.Generic.IReadOnlyList{Inno.Scene.SceneObjectPlacement})
title: SceneWorld.SetGameObjectPlacements
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 6850cf0e08f18edca1a080d9b693d8dce618e86c5df08044ba7f3cb71d1c3e9e
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `placements`:** The replacement placements of distinct, disjoint hierarchy roots.

## Exceptions

**Exception `T:System.ArgumentNullException`:** `placements` is null.

**Exception `T:System.InvalidOperationException`:** A target, parent, or final position is invalid.

**Exception `T:System.AggregateException`:** The mutation and its compensation both failed.
