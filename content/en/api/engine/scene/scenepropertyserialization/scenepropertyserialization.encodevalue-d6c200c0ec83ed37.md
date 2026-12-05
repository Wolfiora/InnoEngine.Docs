---
# Generated metadata. Maintained by API synchronization tooling.
uid: api.d6c200c0ec83ed3760a4a13b244b0000506f4035016141734b18d569cfe223a5
symbol: engine:Inno.Scene:M:Inno.Scene.ScenePropertySerialization.EncodeValue(Inno.Scene.EngineObject,System.Object,System.Type,Inno.Core.Serialization.SerializationRegistry,Inno.Assets.IAssetReferenceResolver)
title: ScenePropertySerialization.EncodeValue
kind: api
owners:
- Inno.Scene
apiSurface: source-clr
sourceFingerprint: 9de87728005bd5947df7456839942fe2e7aa6d5e27628a0c2f50e0041719ec62
contracts: []

# Authoring metadata. Edit these fields and the explanation below.
source: xml
description: null
outdated: false
---

## Parameters

**Parameter `owner`:** Live scene object whose scene defines allowed object references.

**Parameter `value`:** Borrowed value compatible with the declared property type.

**Parameter `valueType`:** Exact declared property type supplied by current serialization metadata.

**Parameter `serialization`:** Registry whose converter generation is pinned until encoding finishes.

**Parameter `assets`:** The owning asset resolver, also used by ordinary scene persistence.

## Returns

Caller-owned neutral bytes. No object, type or converter lease is retained by the result.

## Remarks

Invoke on the scene owner thread. Stale, cross-scene and unsupported references fail through the ordinary scene converters.
