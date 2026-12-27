---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9815fbae5a7f29ebb4da21932ed0e39a8e98563fc6ebdecc989996448d9c7d5a
symbol: engine:Inno.Scene:M:Inno.Scene.SceneSubtreeSerialization.RestoreSelection(Inno.Scene.GameScene,System.ReadOnlySpan{System.Byte},Inno.Core.Serialization.SerializationRegistry,Inno.Assets.IAssetReferenceResolver,System.Collections.Generic.IReadOnlyList{System.ValueTuple{Inno.Scene.Components.Transform,System.Int32}})
title: SceneSubtreeSerialization.RestoreSelection
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: ee1e76bb22c3f4885053684c2c67a5df63ca399fa15fcee3739a212e4fd97dfb
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `scene`:** The loaded destination scene.

**Parameter `data`:** The detached bytes captured from the source scene.

**Parameter `serialization`:** The registry that owns the current scene converters.

**Parameter `assets`:** The resolver used to restore referenced assets.

**Parameter `placements`:** The final parent and sibling index for each root, in capture order.

## Returns

The restored roots in capture order.

## Exceptions

**Exception `T:System.ArgumentException`:** A destination parent belongs to another scene.

**Exception `T:System.IO.InvalidDataException`:** The captured data and destinations do not describe the same number of roots.

**Exception `T:System.InvalidOperationException`:** The destination is not a live loaded scene.
