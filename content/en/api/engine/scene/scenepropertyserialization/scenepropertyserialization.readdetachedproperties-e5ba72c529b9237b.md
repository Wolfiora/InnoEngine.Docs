---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.e5ba72c529b9237b31d5021431c8707ab18d755ba0c3ad5b26de72822f838eec
symbol: engine:Inno.Scene:M:Inno.Scene.ScenePropertySerialization.ReadDetachedProperties(Inno.Scene.EngineObject,System.ReadOnlySpan{System.Byte},System.Collections.Generic.IReadOnlyDictionary{System.String,System.Type},Inno.Core.Serialization.SerializationRegistry,Inno.Assets.IAssetReferenceResolver)
title: ScenePropertySerialization.ReadDetachedProperties
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: cd01ad5419895560798d10ae84fd21458690af1bccce4036d7aa59a35811d78f
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `owner`:** Live component or system owning the state.

**Parameter `state`:** Independently encoded member snapshots.

**Parameter `types`:** Supported declarations from the active generation.

**Parameter `serialization`:** Registry owning scene reference converters.

**Parameter `assets`:** Resolver for assets visible in the current scene.

## Returns

Values borrowing references from the current scene.
