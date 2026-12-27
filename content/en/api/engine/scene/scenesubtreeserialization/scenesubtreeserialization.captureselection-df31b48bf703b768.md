---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.df31b48bf703b768f8e4ca3b49a7dfca992c5df18b9e6748c792776c649220b5
symbol: engine:Inno.Scene:M:Inno.Scene.SceneSubtreeSerialization.CaptureSelection(System.Collections.Generic.IReadOnlyList{Inno.Scene.GameObject},Inno.Core.Serialization.SerializationRegistry,Inno.Assets.IAssetReferenceResolver,System.Boolean)
title: SceneSubtreeSerialization.CaptureSelection
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 98202034c0403f2e66727aed9ce19ef735dc48ebfd6f65289d1470da636b7d7a
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `roots`:** A nonempty, ordered list of distinct, nonoverlapping roots in one loaded scene.

**Parameter `serialization`:** The registry that owns the current scene converters.

**Parameter `assets`:** The resolver used to encode referenced assets.

**Parameter `freshIdentities`:** Assigns new persistent identities to every captured object and component.

## Returns

Detached data containing the subtrees in root order with external same-scene references preserved.

## Exceptions

**Exception `T:System.ArgumentException`:** The roots are empty, invalid, overlap, or belong to different scenes.
