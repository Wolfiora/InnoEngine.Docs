---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f444331f031e2436d9f7034a250dbe029e6479f4c8f4f32d7e1a3525497cc510
symbol: engine:Inno.Scene:M:Inno.Scene.ScenePropertySerialization.DecodeValue(Inno.Scene.EngineObject,System.ReadOnlySpan{System.Byte},System.Type,Inno.Core.Serialization.SerializationRegistry,Inno.Assets.IAssetReferenceResolver)
title: ScenePropertySerialization.DecodeValue
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: fe776bdbb55c80430b7c4c16b1096947b1587a82e3dcaea20a435ae7db07e8bd
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `owner`:** Live scene object whose scene resolves referenced objects.

**Parameter `data`:** Value bytes produced by `M:Inno.Scene.ScenePropertySerialization.EncodeValue(Inno.Scene.EngineObject,System.Object,System.Type,Inno.Core.Serialization.SerializationRegistry,Inno.Assets.IAssetReferenceResolver)`; ownership remains with the caller.

**Parameter `valueType`:** Exact current declared property type; encoded data cannot select an unrelated CLR type.

**Parameter `serialization`:** Registry whose converter generation is pinned until decoding finishes.

**Parameter `assets`:** Owning asset resolver used by scene persistence.

## Returns

A decoded value that may borrow current scene or asset objects. Do not retain it beyond the owning generation.

## Remarks

Invoke on the owner thread. Invalid data or references throw before any property assignment; callers own application and rollback.
