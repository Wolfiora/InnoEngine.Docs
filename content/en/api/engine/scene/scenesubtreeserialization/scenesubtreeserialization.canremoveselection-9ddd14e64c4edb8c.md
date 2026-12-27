---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.9ddd14e64c4edb8cc28295a3855d55cedc0257c2c6c4ccdd8c961c87c07fc07c
symbol: engine:Inno.Scene:M:Inno.Scene.SceneSubtreeSerialization.CanRemoveSelection(System.Collections.Generic.IReadOnlyList{Inno.Scene.GameObject},Inno.Core.Serialization.SerializationRegistry,Inno.Assets.IAssetReferenceResolver)
title: SceneSubtreeSerialization.CanRemoveSelection
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 5f0caf1be02f684c43c2b4b298df27db750f4abdcb365d44a4a9c060ee52424d
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `roots`:** A nonempty list of distinct, nonoverlapping roots in one loaded scene.

**Parameter `serialization`:** The registry that owns the current scene converters.

**Parameter `assets`:** The resolver for assets referenced by the scene.

## Returns

False if retained references or opaque state prevent proving that the removal is reversible.

## Exceptions

**Exception `T:System.ArgumentException`:** The roots are empty, invalid, overlap, or belong to different scenes.

## Remarks

Runs on the scene owner thread. Nonserialized references held by scripts are outside this check.
