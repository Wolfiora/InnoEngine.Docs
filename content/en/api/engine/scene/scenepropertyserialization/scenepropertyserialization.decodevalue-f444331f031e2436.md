---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.f444331f031e2436d9f7034a250dbe029e6479f4c8f4f32d7e1a3525497cc510
symbol: engine:Inno.Scene:M:Inno.Scene.ScenePropertySerialization.DecodeValue(Inno.Scene.EngineObject,System.ReadOnlySpan{System.Byte},System.Type,Inno.Core.Serialization.SerializationRegistry,Inno.Assets.IAssetReferenceResolver)
title: ScenePropertySerialization.DecodeValue
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: e0dba33f41c70cc712f90db1479da2ea7a184e0e07290fab47e6c21a65cea65b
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
