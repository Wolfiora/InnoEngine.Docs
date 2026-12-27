---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.340b19624cf07ab946a99477e376d114f3e273297205a36120156145ae696b59
symbol: engine:Inno.Scene:M:Inno.Scene.ScenePropertySerialization.ReplaceDetachedProperty(Inno.Scene.EngineObject,System.ReadOnlySpan{System.Byte},System.String,System.Type,System.Object,Inno.Core.Serialization.SerializationRegistry,Inno.Assets.IAssetReferenceResolver)
title: ScenePropertySerialization.ReplaceDetachedProperty
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 11d68d7a1d674b9d75e8ad9d9e5a6f104c894a48719fd857487dd98f84c944bb
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `owner`:** Live scene element defining the reference scope.

**Parameter `state`:** Current serialized state.

**Parameter `name`:** Exact member key from the current declaration.

**Parameter `type`:** Declared member type.

**Parameter `value`:** Replacement value, resolved in the owning scene.

**Parameter `serialization`:** Registry owning scene reference converters.

**Parameter `assets`:** Resolver for assets visible in the current scene.

## Returns

Updated independent snapshots, including a newly declared member if absent.
